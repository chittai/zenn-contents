---
title: "CloudflareをAWSと同じように会社の基盤として管理するならどうすればよい？"
emoji: "☁️"
type: "tech"
topics: ["cloudflare", "aws", "sre", "platformengineering"]
published: false
publication_name: "genda_jp"
---

# はじめに

今、チームでは会社で利用するAWS環境を集中的に管理しています。Cloudflareを同じように運用するためには何を知っておくと良いかを調べて整理しました。
自分の疑問ベースでまとめてみたので、同じような疑問を持っている人の参考になれば幸いです。

:::message
この記事は 2026/12/29 に調査して書いています。最新の情報はドキュメントをご確認ください。
:::

# 全体像とアカウントの分け方

## Cloudflareの全体感を押さえよう

まずはCloudflareの全体感を押さえてみましょう。AWSならこうという感じで整理してみました。
もちろん、各社いろんな観点で管理していると思うので、これだけではないと思いますが、集中的に管理するのであればこのあたりを押さえておくとイメージがつきやすいのかなという感じです。
言葉は一緒でも機能がまったく一緒というわけではありません。それはこのあともう少し深掘りしていこうと思います。

| AWS | Cloudflare |
|---|---|
| Organizations | [Cloudflare Organizations](https://developers.cloudflare.com/fundamentals/organizations/)（作成にはEnterpriseプランが必要） |
| OU | なし。アカウントはすべて同じ階層に並ぶ |
| SCP | 見当たらない |
| 一括請求 | なし。支払い方法はアカウントごと（Enterpriseは契約による） |
| IAM Identity Center | まるごと当たるものはなし ※ |
| CloudTrail | [監査ログ](https://developers.cloudflare.com/fundamentals/account/account-security/audit-logs/)（アカウントごと。18か月保存） |
| Security Hub（CSPM） | [Security Insights](https://developers.cloudflare.com/security/security-insights/)（アカウントごと） |
| GuardDuty | 見当たらない |

※ IAM Identity Centerと同様の仕組みを実現する場合：誰がどのアカウントを使えるかは、アカウントごとにメンバーを招待して決めます。今のところEnterpriseだけの機能ですが、[Organizationsで複数アカウントの権限をまとめて渡したり](https://developers.cloudflare.com/changelog/post/2026-12-11-organization-user-roles/)、[SCIM](https://developers.cloudflare.com/fundamentals/account/account-security/scim-setup/)でIdPのユーザーをアカウントごとに同期したりもできます。

## Cloudflareはどんな単位で分けられる？

アカウントと、その中のゾーン（ドメイン）の2段階です。Enterpriseなら、アカウントの上にOrganizationを置けます。
ちなみに、Organizationsの機能は今のところEnterpriseのみですが、2027年の早い時期に無料のアカウントにも広がる予定だそうです。
https://blog.cloudflare.com/enterprise-for-all-update/

```
AWS
Organization
└ OU
  └ アカウント
    └ リソース

Cloudflare
Organization（Enterpriseから）
└ アカウント（メンバー、権限、請求の単位）
  ├ ゾーン（ドメイン。プラン、DNS、WAFなどの単位）
  └ R2、Workersなど
```

## そもそもゾーンって何？

Cloudflareに登録したドメイン1つ分の管理単位です。たとえば`example.com`を登録すると、`example.com`というゾーンができます。

AWSで近いのはRoute 53のホストゾーンですが、ホストゾーンで管理するのはDNSだけです。Cloudflareのゾーンには、DNSのほかにロードバランサーやキャッシュ設定、WAFの設定も入り、プランもゾーンごとに選びます。[公式ドキュメント](https://developers.cloudflare.com/fundamentals/concepts/accounts-and-zones/)はこちらです。

## じゃあ環境分離はゾーン単位で考えればよい？

これはNoだと思います。先にアカウントの分け方を決める必要があります。プランはゾーンごとに選びますが、R2やWorkersはアカウントに紐づきますし、支払い方法や監査ログもアカウントごとです。

今のところ、アカウントはグループの会社ごとに分けて、さらに本番と非本番でも分けられると良さそうです。1つのアカウントにまとめると、本番を操作できる人を絞る設定が複雑になるためやめたほうがよさそうです。Workersは2026年9月から[Worker単位で権限を渡せる](https://developers.cloudflare.com/changelog/post/2026-09-15-granular-worker-permissions/)ようになりましたが、R2の管理者のように[アカウント全体が対象のロール](https://developers.cloudflare.com/fundamentals/manage-members/roles/)もまだ多くあります。Cloudflareの[Terraformのベストプラクティス](https://developers.cloudflare.com/terraform/best-practices/#use-separate-environments)でも、環境ごとにアカウントとドメインを分けることが勧められています。

> To safely manage separate environments (staging, QA, UAT, production), use separate Cloudflare accounts with separate domains (such as example.com and example-staging.com).

## 本番とSTGが同じドメインでもアカウントを分けられる？

本番が`example.com`、STGが`stg.example.com`のような構成だと、Enterprise以外では分けられません。ほかのプランだと、サブドメインを[独立したゾーンとして扱えない](https://developers.cloudflare.com/dns/zone-setups/subdomain-setup/#availability)からです。Enterpriseなら、[親のドメインと別のアカウントに置く](https://developers.cloudflare.com/dns/zone-setups/subdomain-setup/setup/parent-on-full/#subdomain-does-not-exist)こともできます。

Enterpriseを使わない場合は、`example-stg.com`のようなSTG用のドメインを別に用意しないといけません。すでにサブドメインで運用しているサービスだとドメインを変えるのは難しいので、例外として本番とSTGを同じアカウントに置き、代わりに権限を絞って運用する形になりそうです。

## SCPのように全アカウントをまとめて制限できる？

SCPにあたる仕組みは見つかりませんでした。Cloudflareは基本的にアカウントごとの設定です。統制をうまくきかせたい場合は、強い権限を持つ人を絞ったり、共通の設定をTerraformで入れたりと、少し工夫が必要そうです。

[Cloudflare自身の事例](https://blog.cloudflare.com/shift-left-enterprise-scale/)もあり、Cloudflare社内の数百のアカウントをTerraformで管理していて、守ってほしいルールをコードで書き、PRの時点で自動でチェックしているそうです。これは参考になりそうなので、もし運用するならその前にもう一度しっかり読み込もうと思います。

# OrganizationsとEnterprise

## 複数のアカウントを集中管理するにはEnterpriseが必要？

1人のユーザーが複数のアカウントに参加すればEnterpriseでなくても管理はできます。SREのメンバーを各アカウントに招待しておけば、1つのログインで切り替えられます。

Organizationsを使う場合は、Enterpriseが必要です。

ちなみに、既にこの記事で書いていますが、Cloudflareは[2026年10月のブログ](https://blog.cloudflare.com/enterprise-for-all-update/)で、Organizationsを2027年の早い時期に無料のアカウントにも広げる予定だと書いています。Enterpriseが必要という話は、わりとすぐ変わるかもしれません。

## Organizationsがあると何がうれしい？

一番うれしいのは、管理者の追加と削除が1か所で済むことかなと思います。[ドキュメント](https://developers.cloudflare.com/fundamentals/organizations/for-enterprise/)などを読むと、ほかにもこういうことができます。

- [全アカウント、または選んだアカウントのロールをまとめて渡せる](https://developers.cloudflare.com/changelog/post/2026-12-11-organization-user-roles/)
- 共有元と共有先の両方がEnterpriseなら、[WAFのカスタムルールなどを共有できる](https://developers.cloudflare.com/fundamentals/organizations/policy-sharing/)

## Enterpriseって高い？

安くはなさそうですが、公式の価格は公開されていません。Enterpriseはドキュメントで使われているプラン名で、[料金ページ](https://www.cloudflare.com/ja-jp/plans/)では「契約（Contract）」と書かれています。そこで分かるのは、個別見積もりの年払いということだけです。使う量が少なくても固定費がかかると考えておいたほうがよいと思います。AWSのOrganizationsは無料なので、費用のかかり方もAWSとは違います。

# プランと支払い

## Free・Pro・Businessは何が違う？

WAFで使える範囲、DNSをRoute 53などに置いたまま使えるかどうか、SLAの有無などが違います。表の料金は年払いにした場合の1ドメインあたりの月額です。R2やWorkersには、これとは別に使った量に応じた料金がかかります。

| | Free | Pro | Business | Enterprise |
|---|---|---|---|---|
| [料金](https://www.cloudflare.com/plans/) | $0 | $20 | $200 | 個別見積もり |
| [WAFのマネージドルール](https://developers.cloudflare.com/waf/managed-rules/) | 最低限 | あり | あり | あり |
| [WAFのカスタムルール数](https://developers.cloudflare.com/waf/custom-rules/) | 5 | 20 | 100 | 1,000 |
| [DNSをRoute 53などに置いたまま使う](https://developers.cloudflare.com/dns/zone-setups/partial-setup/) | 不可 | 不可 | 可 | 可 |
| [稼働率100%のSLA](https://www.cloudflare.com/plans/) | なし | なし | [あり](https://www.cloudflare.com/business-sla/) | [あり](https://www.cloudflare.com/enterprise-support-sla/) |

Freeで使えるマネージドルールは最低限なので、一般に公開する本番はPro以上、止まると影響が大きいものはSLAのあるBusiness以上が候補になりそうです。

DNSをどこに置くかでも、必要なプランが変わります。Route 53に置いたままCloudflareのCDNやWAFを使うにはBusiness以上が必要です。DNSを移せるなら月20ドルのProで済みますが、移せないと月200ドルかかります。ただ、Route 53に置いたままBusinessで使えるのは`www.example.com`のようなサブドメインで、[`example.com`そのものは通せません](https://developers.cloudflare.com/dns/zone-setups/partial-setup/)。

## 会社ごとに請求を分けられる？

Cloudflareの支払い方法は[アカウントごとに登録](https://developers.cloudflare.com/billing/get-started/create-billing-profile/)するので、会社ごとにアカウントを分けるだけで請求も分けられます。プランの料金は[ゾーンごとにかかります](https://developers.cloudflare.com/billing/understand/billing-policy/)が、支払いはアカウントに登録したカードなどにまとまります。
たとえば、1つのアカウントで2つのゾーンをProにすると、2つ分の料金が同じ支払い方法に請求されます。

## クレジットカードはいつ登録する？

ProやBusinessのプラン、R2などを申し込むまでに、[支払い方法の登録](https://developers.cloudflare.com/billing/get-started/create-billing-profile/)が必要です。ダッシュボードの請求のページから、先に登録しておくこともできます。登録はアカウントごとなので、本番と非本番の両方で有料の機能を使う会社には、2回登録してもらいます。R2は無料枠の範囲で使う場合でも[申し込みの手続き](https://developers.cloudflare.com/r2/get-started/)が必要です。

# セキュリティ

## Security Hubみたいなものはある？

近いものに[Security Insights](https://developers.cloudflare.com/security/security-insights/)があります。アカウントの中を定期的にスキャンして、参照先のなくなったCNAMEレコード、オリジンが直接見えているDNSレコード、MFAを使っていないユーザー、WAFのマネージドルールの入れ忘れなどを一覧にしてくれます。Freeを含むすべてのプランで使えて、最初から有効です。

ただ、全アカウントの結果をまとめて見る画面や、CISベンチマークのような基準で採点する機能は見つけられませんでした。各アカウントで[重大な検出のメール通知](https://developers.cloudflare.com/security/security-insights/review-insights/)を有効にして、共有の宛先に集めるのが良さそうです。

## R2のデータは日本に置ける？

保存先を日本国内に指定することはできません。アジア太平洋を指定するLocation Hintも[保証ではなくベストエフォート](https://developers.cloudflare.com/r2/reference/data-location/)なので、国内での保存が条件になるデータは置けません。個人情報などを置く場合は、先に保存場所の条件を確認する必要があります。

# 各社に使ってもらうとき

## どこまでSREがやってどこから利用する側がやる？

まだ案の段階ですが、アカウントや権限、共通の設定はSRE、サービス固有の設定とデータは利用する側、という分け方を考えています。これはAWSと変わらないかなという考えです。
ただ、統制など集中管理するうえで「何をすべきか」は、もう少し具体化する必要がありそうです。

| 項目 | SRE | 利用する側 |
|---|---|---|
| アカウントの作成と一覧の管理 | **実施** | 申請 |
| メンバーと権限の付与 | **実施** | 申請 |
| TLSやWAFなどの共通設定 | **実施** | 確認 |
| DNSレコードやキャッシュなど、サービス固有の設定 | 相談 | **実施** |
| R2に置くデータ、Workersのコード | 相談 | **実施** |
| プランの申し込み | 相談 | **実施** |
| 支払い方法の登録 | 相談 | **実施** |

## 結局会社で使うならどうする？

アカウントは会社ごと、さらに本番と非本番で分けて、最初はOrganizationsを使わずにTerraformで設定をそろえるところから始めるのが良さそうだと思っています。

# おわりに

AWSとまったく同じ形にはできませんが、運用を始めるためのイメージはできたなと思います。もし今後運用してみて考えが変わったところや、新しく出てきた疑問があれば、また書きます。
