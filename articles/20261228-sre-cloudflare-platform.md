---
title: "CloudflareをAWSと同じように会社の基盤として管理するために調べたこと"
emoji: "☁️"
type: "tech"
topics: ["cloudflare", "aws", "sre", "platformengineering"]
published: false
publication_name: "genda_jp"
---

# はじめに

株式会社GENDAでSRE/インフラエンジニアをしている布田です。

SRE/インフラチームではグループ会社のAWSをまとめて管理しています。最近はCloudflareを使いたいという話も出てきたので、「AWSと同じように管理しながら、各社に使ってもらえる基盤として用意するには、何を考えればいいんだっけ？」というところから調べてみました。想定しているのは、主にCDNやWAF、R2です。

AWSに慣れていると、「これはCloudflareだとどうなるの？」という疑問が次々に出てきました。この記事では、そのとき浮かんだ疑問をそのまま見出しにしています。見出しごとに答えを書いているので、気になるところだけ読んでもらっても大丈夫です。同じところで引っかかった方の参考になればうれしいです。

まだ会社の基盤として運用しているわけではなく、公式ドキュメントを読んで整理した段階です。内容は2026年12月時点のものなので、使うときは最新のドキュメントもあわせて確認してください。

# 全体像とアカウントの分け方

## AWSのサービスは、Cloudflareだと何にあたる？

似た名前や役割のものはありますが、OUと一括請求はなく、SCPやGuardDutyにあたるものも見当たりませんでした。「見当たらない」は公式ドキュメントを読んだ範囲では見つからなかったという意味です。

| AWS | Cloudflare |
|---|---|
| Organizations | [Cloudflare Organizations](https://developers.cloudflare.com/fundamentals/organizations/)（作成にはEnterpriseが必要） |
| OU | なし。アカウントはすべて同じ階層に並ぶ（パートナー向けを除く） |
| SCP | 見当たらない |
| 一括請求 | なし。支払い方法はアカウントごと（Enterpriseは契約による） |
| IAM Identity Center | [ダッシュボードのSSO](https://developers.cloudflare.com/fundamentals/manage-members/dashboard-sso/)（ログインのみ。すべてのプランで使える） |
| CloudTrail | [監査ログ](https://developers.cloudflare.com/fundamentals/account/account-security/audit-logs/)（アカウントごと。18か月保存） |
| Security Hub（CSPM） | [Security Insights](https://developers.cloudflare.com/security/security-insights/)（アカウントごと） |
| GuardDuty | 見当たらない |

## Cloudflareはどんな単位で分けられる？

アカウントと、その中のゾーン（ドメイン）の2段階です。Enterpriseなら、アカウントの上にOrganizationを置けます。

```
AWS
Organization（請求もここでまとまる）
└ OU（SCPで操作を制限できる）
  └ アカウント
    └ リソース

Cloudflare
Organization（なくても使える）
└ アカウント（メンバー、権限、請求の単位）
  ├ ゾーン（ドメイン。プラン、DNS、WAFなどの単位）
  └ R2、Workersなど
```

## ゾーンって何？

Cloudflareに登録したドメイン1つ分の管理単位です。たとえば`example.com`を登録すると、`example.com`というゾーンができます。

AWSで近いのはRoute 53のホストゾーンですが、ホストゾーンで管理するのはDNSだけです。Cloudflareのゾーンには、DNSのほかにキャッシュやWAFの設定も入り、プランもゾーンごとに選びます。[公式ドキュメント](https://developers.cloudflare.com/fundamentals/concepts/accounts-and-zones/)でも、DNSのゾーンに似ているけれど機能が多いものとして説明されています。

1つのアカウントに複数のゾーンを入れられます。キャッシュルールのようなゾーンの設定は、同じアカウントにあるほかのゾーンには影響しません。

## ドメイン単位で考えればよい？

ドメインだけでは足りず、先にアカウントの分け方を決める必要があります。プランをドメインごとに選ぶので、最初はドメイン単位で考えればよいと思っていました。でも、R2やWorkersはアカウントに紐づきますし、支払い方法や監査ログもアカウントごとです。

今のところ、アカウントはグループの会社ごとに分けて、さらに本番と非本番でも分けようと考えています。1つのアカウントにまとめると、本番を操作できる人を絞る設定が複雑になるからです。Workersは2026年9月から[Worker単位で権限を渡せる](https://developers.cloudflare.com/changelog/post/2026-09-15-granular-worker-permissions/)ようになりましたが、R2の管理者のように[アカウント全体が対象のロール](https://developers.cloudflare.com/fundamentals/manage-members/roles/)もまだ多くあります。Cloudflareの[Terraformのベストプラクティス](https://developers.cloudflare.com/terraform/advanced-topics/best-practices/)でも、環境ごとにアカウントとドメインを分けることが勧められています。

## 本番とSTGが同じドメインでも、アカウントを分けられる？

本番が`example.com`、STGが`stg.example.com`のような構成だと、Enterprise以外では分けられません。ほかのプランだと、サブドメインを[独立したゾーンとして扱えない](https://developers.cloudflare.com/dns/zone-setups/subdomain-setup/)からです。Enterpriseなら、[親のドメインと別のアカウントに置く](https://developers.cloudflare.com/dns/zone-setups/subdomain-setup/setup/parent-on-full/)こともできます。

Enterpriseを使わない場合は、`example-stg.com`のようなSTG用のドメインを別に用意しないといけません。すでにサブドメインで運用しているサービスだとドメインを変えるのは難しいので、例外として本番とSTGを同じアカウントに置き、代わりに権限を絞ってレビューも入れる形になりそうです。

## SCPのように、全アカウントをまとめて制限できる？

SCPにあたる仕組みは見つかりませんでした。AWSならSCPを使って、メンバーアカウントの管理者でも実行できない操作を決められますが、Cloudflareは基本的にアカウントごとの設定です。そこで、強い権限を持つ人を絞り、どのアカウントにも同じ設定をTerraformで入れようと考えています。

[Cloudflare自身の事例](https://blog.cloudflare.com/shift-left-enterprise-scale/)が参考になりました。社内の数百のアカウントをTerraformで管理していて、守ってほしいルールをコードで書き、PRの時点で自動でチェックしているそうです。いきなり同じ規模の仕組みは作れないので、本番の変更は必ずPRを通すことだけ先に決めて、自動チェックは後から足そうと思っています。ただ、PRを必須にしても、ダッシュボードの編集権限がある人は直接変更できてしまうので、SCPほど強い制限にはなりません。

# OrganizationsとEnterprise

## 複数のアカウントを集中管理するにはEnterpriseが必要？

1人のユーザーが複数のアカウントに参加できるので、Enterpriseでなくても管理はできます。SREのメンバーを各アカウントに招待しておけば、1つのログインで切り替えられます。

Enterpriseが必要になるのは、Organizationsを使う場合です。Organizationを作るにはEnterpriseプランのアカウントが必要ですが、中に入れるアカウントのプランは問われません。すでに使っているアカウントも、自分がSuper Administratorなら後から入れられます。全アカウントをEnterpriseにしなくてもよいのは意外でした。

ちなみに、Cloudflareは[2026年10月のブログ](https://blog.cloudflare.com/enterprise-for-all-update/)で、Organizationsを2027年の早い時期にFreeのアカウントにも広げる予定だと書いています。Enterpriseが必要という話は、わりとすぐ変わるかもしれません。

## Organizationsがあると何がうれしい？

一番うれしいのは、管理者の追加と削除が1か所で済むことだと思います。[ドキュメント](https://developers.cloudflare.com/fundamentals/organizations/for-enterprise/)などを読むと、ほかにもこういうことができます。

- OrganizationのSuper Administratorは、招待なしで全アカウントに入れる
- [対象のアカウントを選んでロールを渡せる](https://developers.cloudflare.com/changelog/post/2026-12-11-organization-user-roles/)（2026年12月の変更なので、まだ反映されていないドキュメントもある）
- 全アカウントの一覧と、HTTPの通信状況をまとめて見られる
- 双方のアカウントがEnterpriseなら、[WAFのカスタムルールなどを共有できる](https://developers.cloudflare.com/fundamentals/organizations/policy-sharing/)

グループ会社で使えるかも気になりました。ドキュメントには、想定する使い方の1つとして、独立したアカウントを持つ事業部や子会社が挙がっています。契約の名義が違う会社でもよいかまでは書かれていないので、使うなら契約の前に確認が必要です。

## Organizationsがあれば、アカウントの発行は楽になる？

Organizationsを使っても、自分で発行できる数は増えません。自分で追加できるのは[Freeのアカウント5つまで](https://developers.cloudflare.com/fundamentals/account/create-account/)で、Organizationの中で作る場合も[同じく5つまで](https://developers.cloudflare.com/fundamentals/organizations/limitations/)です。新しいアカウントに支払い方法やプランは引き継がれず、Organizationの中ではAPIトークンで作ることもできません。

会社ごとに本番と非本番で2つずつ作ると、数社で上限に届いてしまいます。Enterpriseなら追加をCloudflareに依頼でき、[依頼できる数に決まった上限はない](https://blog.cloudflare.com/enterprise-for-all-update/)そうです。ほかのプランでも増やせるのか、有料プランを使っているアカウントも数に入るのかは、ドキュメントを読んでもはっきりしませんでした。

## Enterpriseって高い？

安くはなさそうですが、公式の価格は公開されていません。[料金ページ](https://www.cloudflare.com/plans/)で分かるのは、個別見積もりの年払いということだけです。使う量が少なくても固定費がかかると考えておいたほうがよいと思います。AWSのOrganizationsは無料なので、費用のかかり方もAWSとは違います。

[月3,000〜5,000ドルから](https://www.cloudways.com/blog/cloudflare-enterprise-pricing/)と書いている記事もありました。ただ、根拠は書かれておらず、Enterpriseの機能を自社サービスのオプションとして売っている会社の記事なので、目安程度に見ています。

## Enterpriseはどんなときに必要になる？

自分で追加できるアカウントだけでは足りなくなったときや、メンバーの追加や棚卸しが手作業では回らなくなったときだと思います。IdPと連携してメンバーを自動で追加、削除できる[SCIM](https://developers.cloudflare.com/fundamentals/account/account-security/scim-setup/)も、Enterpriseでしか使えません。逆に、アカウントが少ないうちにOrganizationsのためだけに契約するのは早そうです。

# プランと支払い

## Free、Pro、Businessは何が違う？

WAFで使える範囲、DNSを移さずに使えるかどうか、SLAの有無、サポートの内容が違います。表の料金は年払いにした場合の1ドメインあたりの月額です。R2やWorkersには、これとは別に使った量に応じた料金がかかります。

| | Free | Pro | Business | Enterprise |
|---|---|---|---|---|
| [料金](https://www.cloudflare.com/plans/) | $0 | $20 | $200 | 個別見積もり |
| [WAFのマネージドルール](https://developers.cloudflare.com/waf/managed-rules/) | 最低限 | あり | あり | あり |
| [WAFのカスタムルール数](https://developers.cloudflare.com/waf/custom-rules/) | 5 | 20 | 100 | 1,000 |
| [DNSを移さずに使う](https://developers.cloudflare.com/dns/zone-setups/partial-setup/) | 不可 | 不可 | 可 | 可 |
| 稼働率100%のSLA | なし | なし | あり | あり |

Freeで使えるマネージドルールは最低限なので、一般に公開する本番はPro以上、止まると影響が大きいものはSLAのあるBusiness以上を候補にしています。STG用のドメインにも同じ料金がかかりますが、WAFの影響を先に確認できるように、できれば本番と同じプランにしておきたいです。

DNSをどこに置くかでも、必要なプランが変わります。Route 53に置いたままCloudflareのCDNやWAFを使うにはBusiness以上が必要です。DNSを移せるなら月20ドルのProで済みますが、移せないと月200ドルかかります。

[サポート](https://developers.cloudflare.com/support/contacting-cloudflare-support/)は英語です。Freeは主にコミュニティで、Pro以上ならチケット、Business以上なら平日のチャットも使えます。緊急時に24時間電話できるのはEnterpriseだけです。

## 会社ごとにOrganizationを分ければ、請求も分けられる？

Cloudflareの支払い方法は[アカウントごとに登録](https://developers.cloudflare.com/billing/get-started/create-billing-profile/)するので、会社ごとにアカウントを分けるだけで請求も分けられます。Organizationは[1つの会社で1つしか作れず](https://developers.cloudflare.com/fundamentals/organizations/for-enterprise/)、作成にはEnterpriseも必要なので、請求を分けるために増やすものではなさそうです。AWSだと管理アカウントがOrganization全体の料金を払うので、会社ごとにOrganizationを分けて請求先も分ける、という考え方をそのまま持ち込んでいました。

Enterpriseは1つの契約を複数のアカウントで使えるので、請求を会社ごとに分けられるかは契約のときに確認が必要です。

## クレジットカードはいつ登録する？

最初に有料のものを申し込むときに、アカウントごとに登録します。本番と非本番の両方で有料の機能を使う会社には、2回登録してもらいます。R2は無料枠の範囲で使う場合でも[申し込みの手続き](https://developers.cloudflare.com/r2/get-started/)が必要です。

請求まわりだけを扱える[Billingロール](https://developers.cloudflare.com/billing/understand/billing-permissions/)があるので、SREが作ったアカウントに各社の経理担当者をこのロールで招待すれば、SREがカード情報を預からなくても登録してもらえます。ただ、Billingロールではプランの申し込みや変更はできません。カードの登録は経理担当者、申し込みはSREという分担になりそうです。

## 支払いに失敗したらどうなる？

カードの期限切れなどで支払いに失敗すると[5日間の猶予](https://developers.cloudflare.com/billing/understand/faq/)があり、その間に解決しないとプランがFreeに下がります。R2のように使った量で払うものは、[カードの事前承認に失敗した時点](https://developers.cloudflare.com/billing/understand/billing-policy/)でバケットにアクセスできなくなることがあり、30日以内に支払い方法を更新しないとデータが削除される可能性もあります。

データまで消えるのは怖いので、本番のアカウントには予備の支払い方法も登録してもらおうと思っています（1アカウントに2つまで登録できます）。請求のメールも、SREが見られる共有の宛先に届くようにしておきたいです。使いすぎへの備えとしては予算アラートがありますが、[通知だけで、利用は止まりません](https://developers.cloudflare.com/billing/manage/budget-alerts/)。Enterpriseは対象外です。

# セキュリティ

## Security Hubみたいなものはある？

近いものに[Security Insights](https://developers.cloudflare.com/security/security-insights/)があります。アカウントの中を定期的にスキャンして、参照先のなくなったCNAMEレコード、オリジンが直接見えているDNSレコード、MFAを使っていないユーザー、WAFのマネージドルールの入れ忘れなどを一覧にしてくれます。Freeを含むすべてのプランで使えて、最初から有効です。

ただ、全アカウントの結果をまとめて見る画面や、CISベンチマークのような基準で採点する機能は見つけられませんでした。各アカウントで[重大な検出のメール通知](https://developers.cloudflare.com/security/security-insights/review-insights/)を有効にして、共有の宛先に集めるつもりです。

## R2のデータは日本に置ける？

保存先を日本国内に指定することはできません。アジア太平洋を指定するLocation Hintも[保証ではなくベストエフォート](https://developers.cloudflare.com/r2/reference/data-location/)なので、国内での保存が条件になるデータは置けません。個人情報などを置く場合は、先に保存場所の条件を確認する必要があります。

# 各社に使ってもらうとき

## どこまでSREがやって、どこから利用する側がやる？

まだ案の段階ですが、アカウントや権限、共通の設定はSRE、サービス固有の設定とデータは利用する側、という分け方を考えています。

| 項目 | SRE | 利用する側 |
|---|---|---|
| アカウントの作成と一覧の管理 | 実施 | 申請 |
| メンバーと権限の付与 | 実施 | 申請 |
| TLSやWAFなどの共通設定 | 実施 | 確認 |
| DNSレコードやキャッシュなど、サービス固有の設定 | レビュー | 実施 |
| R2に置くデータ、Workersのコード | 相談を受ける | 実施 |
| プランの申し込み | 実施 | 申請 |
| 支払い方法の登録 | 支援 | 実施 |

サービス固有の設定は、本番では利用する側がTerraformのPRを出して、SREがレビューする想定です。アカウント全体の管理者はSREだけにして、利用する側には[ドメインや機能を絞った権限](https://developers.cloudflare.com/fundamentals/manage-members/scope/)を渡します。CIなどでは個人に紐づかない[アカウントAPIトークン](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/)を使います。

## 結局、会社で使うならどうする？

アカウントは会社ごと、さらに本番と非本番で分けて、最初はOrganizationsを使わずにTerraformで設定をそろえるところから始めようと思っています。自分で追加できるアカウントは5つまでなので、増やせるかだけは先に確認しておかないと、途中で詰まりそうです。

## 同じことを考えている人はいる？

グループ会社に提供する立場で書かれた記事は見つけられませんでしたが、近いテーマの記事はいくつかあり、とても参考になりました。

- [CloudflareとVercelでAWSと同等の運用はできるのか](https://zenn.dev/edash_tech_blog/articles/4de537f2d10ba0)
- [Cloudflareには「プロジェクト」がない — 受託・SaaS事業者が知るべきリソース管理の現実と対策](https://zenn.dev/417/articles/masakazu-cloudflare-no-project-layer-20260616)
- [複数クライアントのCloudflare管理で気をつけたい権限制御とアカウント分離](https://qiita.com/Y-Y-dev/items/027bf9dde3c3a9483d5b)

# おわりに

AWSとまったく同じ形にはできませんが、まずは今の案で始めてみようと思っています。運用してみて考えが変わったところや、新しく出てきた疑問があれば、また書きます。
