# インフラ（AWS CDK）

us-east-1 の 1 スタック `IzuSanSite` で、本番とプレビューの配信基盤を定義する（旧仕様書 `ZJS-A-1` の §8 に当たる）。

## 構成

| 対象 | 内容 |
| --- | --- |
| S3 | 本番・プレビューの非公開バケット（Block Public Access 有効、OAC 経由のみ）と、成果物保管用バケット（`releases/` に 30 日のライフサイクル） |
| CloudFront | 本番・プレビューを独立したディストリビューションにする。HTTP→HTTPS 転送、AWS 管理のキャッシュポリシーと `SecurityHeadersPolicy`、403/404→`/404.html`（応答 404） |
| ACM | 環境ごとに DNS 検証の証明書（`izu-san.com`、`preview.izu-san.com`） |
| WAF | 環境ごとに、ルール 0 件の Web ACL（定額プランに必須） |
| 料金プラン | `AWS::PricingPlanManager::Subscription`（`CloudFront` / `FREE`）。ディストリビューションと Web ACL を環境ごとに登録する |
| Function | 環境ごとの viewer-request Function（`infra/functions/viewer-request.js`）。プレビューは Basic 認証、両環境で URL の書き換えと 301 転送 |
| Route 53 | 既存ホストゾーンは参照のみ。追加するのは ACM 検証レコードとプレビューの A/AAAA Alias だけ |

全リソースに `Project=izu-san.com`（と `Environment`）のタグを付ける。費用通知（ZJS-13、下記「費用通知」）がこのタグで追加費用を絞る。

## 本番の Alias

本番の A/AAAA Alias は、context `enableProductionAlias` が `true` のときだけ作る（既定は `false`）。有効にするのは ZJS-14。

```bash
pnpm exec cdk synth -c enableProductionAlias=true
```

## 確認コマンド

```bash
pnpm test                 # synth のテスト（tests/infra.test.ts）
pnpm exec cdk synth -q    # テンプレートの生成
pnpm exec cdk diff        # 適用済みとの差分（AWS の認証情報が必要）
```

`CDK_DEFAULT_ACCOUNT` が未設定でも synth はできる。`cdk diff` と `cdk deploy` は、対象アカウントの認証情報で実行する。

## GitHub Actions の権限（OIDC、ZJS-8）

GitHub Actions は、長期のアクセスキーを持たず、OIDC の一時認証で AWS に入る。信頼条件は、すべて `StringEquals`（ワイルドカードなし）で、`aud=sts.amazonaws.com` と、次の `sub` に限る。このリポジトリは `sub` に不変の ID（所有者・リポジトリの数値 ID）を使う設定のため、名前ではなく ID で指す（`gh api repos/izu-san/izu-san.com/actions/oidc/customization/sub` で確認できる）。

| ロール | 定義 | 信頼する `sub` | できること |
| --- | --- | --- | --- |
| `izu-san-publish-production` | `IzuSanSite` | `repo:izu-san@236948214/izu-san.com@1434149513:ref:refs/heads/main` | 本番の S3 への配置・削除、`releases/production/` の読み書き、本番ディストリビューションのキャッシュ無効化 |
| `izu-san-publish-preview` | `IzuSanSite` | `repo:izu-san@236948214/izu-san.com@1434149513:ref:refs/heads/preview` | プレビューの S3 への配置・削除、`releases/preview/` の読み書き、プレビューのディストリビューションのキャッシュ無効化 |
| `izu-san-infra-diff` | `IzuSanDeployer` | `repo:izu-san@236948214/izu-san.com@1434149513:environment:infra-diff` | CDK の lookup ロール（読み取りのみ）を引き受けて `cdk diff` する |
| `izu-san-infra-deploy` | `IzuSanDeployer` | `repo:izu-san@236948214/izu-san.com@1434149513:environment:infra` | CDK の deploy・file-publishing・lookup ロールを引き受けて `cdk deploy` する |

- Pull Request のワークフロー（`verify.yml`）は `contents: read` だけで、`id-token: write` を持たない。OIDC の `sub` も PR のものは通らない。`tests/oidc.test.ts` が、PR で動くワークフローに AWS 関連の設定が入らないことを確認する。
- `infra-diff` は承認なしで動くが、引き受けられるのは読み取り専用の lookup ロールだけ。インフラの更新に使うロール（`izu-san-infra-deploy`）の信頼条件は、承認必須の Environment `infra` だけ。
- 成果物の保管先は環境ごとの接頭辞（`releases/production/<コミットID>/`、`releases/preview/<コミットID>/`）に分け、プレビューのロールが本番の保管済み成果物（ロールバックの元）を書き換えられないようにする。ライフサイクルの `releases/` 30 日は、両方に効く。
- CloudFormation の実行ポリシー（`izu-san-cfn-execution`）は管理者権限にせず、S3・CloudFront・ACM・WAF、料金プラン、Shield・Free Tier の読み取り、Route 53、公開用ロールの IAM だけを、サービス単位で許可する。細かい API 名で許可すると、依存先の権限が足りず適用が止まりやすいため。守る点は明示的な Deny と条件で担保する。
  - 有料への変更に使う `pricingplanmanager:ApprovePaidSubscription` と `UpdateSubscription` は、明示的な Deny で必ず拒否する（`DenyPaidPlans`）。
  - Route 53 の変更は条件キーで絞れる。対象は、このホストゾーンの `izu-san.com`・`preview.izu-san.com` の A/AAAA と、ACM 検証用の `_*.izu-san.com`・`_*.preview.izu-san.com` の CNAME。MX・TXT・NS・SOA などは拒否される。`_*` は検証レコード以外の `_` で始まる名前の CNAME も許すので、適用前の `route53-before.json` との差分確認は省かない。
  - 初回の適用で権限不足が出たら、拒否された操作だけを足す。広いワイルドカードに戻さない。

### 初期設定（サイト所有者が 1 回だけ。AWS・GitHub の変更なので、実行前に確認する）

1. 管理者権限で `IzuSanDeployer` を適用する（OIDC プロバイダー、`izu-san-infra-diff`・`izu-san-infra-deploy`、実行ポリシーを作る）。bootstrap より先に適用するため、`cdk deploy` は使えない（CDK が bootstrap を前提にする）。`cdk synth` したテンプレートを、CloudFormation で直接適用する。アカウントには GitHub の OIDC プロバイダーがまだ無いことを、`aws iam list-open-id-connect-providers` で確認する。
   ```bash
   pnpm deployer:apply   # synth → 変更セット作成 → 内容表示 → 確認（y/N）→ 適用 → 完了待ち
   ```
   `IzuSanDeployer` が変わるのは、実行ポリシーの権限・信頼条件・ロールを変えるときだけ。サイトの更新やインフラの通常の変更は `infra` ワークフロー（`IzuSanSite`）で適用でき、このスクリプトは要らない。インフラ更新ロールと実行ポリシー自体を CI で更新できると権限の分離が弱まるため、手元の管理者認証情報で行う。

2. 作った実行ポリシーを使って bootstrap する。
   ```bash
   pnpm exec cdk bootstrap aws://<アカウント>/us-east-1 \
     --cloudformation-execution-policies arn:aws:iam::<アカウント>:policy/izu-san-cfn-execution
   ```
3. GitHub に Environment を作る（リポジトリの Settings → Environments）。
   - `infra-diff`: 承認なし。Deployment branches は `main` だけ。
   - `infra`: Required reviewers にサイト所有者を設定する。起動する人と承認する人が同じになるため、「Prevent self-review」は有効にしない。Deployment branches は `main` だけ。
   - 両方の Environment に、Secret `PREVIEW_AUTH_SHA256` と、変数 `AWS_ACCOUNT_ID` を登録する（下記）。
4. ワークフロー `infra` を手動起動し、`diff` ジョブの要約を確認してから `infra` の承認を行う。

### Secrets と変数の登録

値自体はリポジトリに含めない。GitHub の画面か `gh` で登録する（値は標準入力で渡し、履歴に残さない）。

| 名前 | 種別 | 置き場所 | 内容 |
| --- | --- | --- | --- |
| `PREVIEW_AUTH_SHA256` | Secret | `infra`・`infra-diff` | 「user:pass」の SHA-256（後述の手順で作る） |
| `AWS_ACCOUNT_ID` | Variable | `infra`・`infra-diff` | AWS アカウント ID（ロールの ARN に使う） |

```bash
gh secret set PREVIEW_AUTH_SHA256 --env infra      # 値は標準入力で入力する
gh secret set PREVIEW_AUTH_SHA256 --env infra-diff
gh variable set AWS_ACCOUNT_ID --env infra --body <アカウント ID>
gh variable set AWS_ACCOUNT_ID --env infra-diff --body <アカウント ID>
```

プレビューの平文の資格情報（`user:pass`）は、GitHub Actions では使わない。プレビューの公開ワークフロー（ZJS-9）が必要になったら、公開用の Environment に別途登録する。

## インフラ適用ワークフロー（`infra.yml`）

手動起動のみ（`workflow_dispatch`）。`main` 以外では動かない。

1. `diff` ジョブ（Environment `infra-diff`、承認なし）が `cdk diff` を実行し、ジョブの要約（Summary）に出す。Function に入るプレビュー認証のハッシュは `[REDACTED]` に置き換える。
2. 要約で、置換・削除（`replace`・`destroy`）と IAM の変更を確認する。ディストリビューションの置換・削除は、料金プランの解約が先に必要なので、適用せずサイト所有者に確認する（後述）。
3. `deploy` ジョブ（Environment `infra`）は、必須レビューの承認まで始まらず、AWS の権限も得られない。承認すると、同じコミットで `cdk deploy` する。
4. 実行ログと要約は誰でも読める。資格情報とハッシュを出力に含めない。

### 公開ロールの権限の確認方法

適用後に、公開ロールで引き受けて、許可していない操作が失敗することを確かめる（`main` の公開ワークフロー、または一時的に OIDC でロールを引き受けるジョブで実行する）。

```bash
aws s3 cp x s3://<公開先バケット>/probe          # 成功する（許可した配置）
aws s3 rm s3://<公開先バケット>/probe            # 成功する（許可した削除）
aws s3api put-bucket-policy ...                  # AccessDenied（バケットの設定は変更できない）
aws s3 cp x s3://<別環境のバケット>/probe        # AccessDenied（ほかの環境には書けない）
aws cloudfront update-distribution ...           # AccessDenied（無効化以外はできない）
aws route53 change-resource-record-sets ...      # AccessDenied
```

結果は、Issue のコメントに記録する。

## 料金プランの注意

- CloudFormation はプランの tier を変更しない（変更する更新は拒否される）。
- ディストリビューションを置換・削除する変更は、先にプランの解約が必要。CloudFormation のスタック削除では、解約から削除まで自動で進む（ZJS-2 で確認済み）。置換を含む `cdk diff` が出たら、適用前にサイト所有者へ確認する。
- CLI で確認するとき: `aws pricing-plan-manager list-subscriptions`（連続して呼ぶと `TooManyRequestsException` になることがあるため再試行する）。

## 費用通知（ZJS-13）

サイトによる追加費用を、既存の AWS 費用と区別して把握し、月 1 ドル・3 ドルを超えそうなときにメールで通知する。**通知だけで、課金は自動で止まらない。**

- 区別の方法: コスト配分タグ `Project=izu-san.com`（全リソースに付与済み）。AWS Budgets のフィルター（`TagKeyValue`）と Cost Explorer の「タグ: Project」で絞る。
- 予算: スタック `IzuSanCost`（`infra/lib/cost-stack.ts`）が `izu-san-site-1usd`・`izu-san-site-3usd` を作る。それぞれ、実績と予測が予算の 100% を超えたときに通知する。既存の `My Monthly Cost Budget`（月 20 ドル、アカウント全体）は変更しない。
- 通知先はパブリックリポジトリに載せない。適用時の環境変数 `COST_ALERT_EMAIL` で渡す（未設定なら `IzuSanCost` は作られない）。
- `IzuSanCost` は、通知設定を CI から変えられないよう、`IzuSanDeployer` と同じく管理者が手動で適用する（`infra` ワークフローの対象外。CloudFormation の実行ポリシーにも budgets 権限を足さない）。

### 適用手順（サイト所有者が 1 回だけ。課金設定の変更なので、実行前に確認する）

1. コスト配分タグを有効化する（管理者の認証情報）。反映に最大 24 時間かかり、**有効化より前の費用はタグで絞れない**。有効化前は、予算の費用が 0 のままになる。

   ```bash
   aws ce update-cost-allocation-tags-status --region us-east-1 \
     --cost-allocation-tags-status TagKey=Project,Status=Active TagKey=Environment,Status=Active
   ```

2. 予算を適用する（変更セットの内容を確認してから y）。

   ```bash
   COST_ALERT_EMAIL=<通知先のメールアドレス> pnpm cost:apply
   ```

3. 確認する: `aws budgets describe-budgets --account-id <ID>` に 2 件が増えていること。タグの反映後（翌日以降）、Cost Explorer で「タグ: Project = izu-san.com」にすると、サイトの費用だけが見える。

### 別料金になりうる項目と見込み（2026-10-27 時点。「完全無料」とは断定しない）

| 項目 | 見込み |
| --- | --- |
| CloudFront | Free プランは月額 0 ドル（`CloudFront Flat-Rate Plans` は 0 ドルを確認）。プランの範囲を超える利用は想定しない |
| WAF の Web ACL | 2 つ（本番・プレビュー）。プランに含まれる想定だが、請求上の扱いは適用直後の請求で確認する（10/26 の `Global-WebACLV2` は 0.0043 ドル） |
| S3（公開先・成果物保管先） | 容量は小さく、PUT/GET も少ない。月数セント以下の見込み。成果物は 30 日で削除する |
| CloudFront Function | 呼び出し数に応じた従量課金（無料枠あり）。個人サイトの規模なら 0 に近い。ログ（`console.log`）は出力しない |
| ACM・IAM・OIDC・CloudFormation | 無料 |
| CDK の補助リソース（bootstrap のアセット用 S3 バケット） | 保管料は数セント以下。古いアセットが溜まったら削除する |
| Route 53 | ホストゾーン（月 0.5 ドル）は既存の支出。サイト用に増えるのは Alias（AWS リソース向けは無料）と ACM 検証 CNAME のクエリだけ |
| CloudWatch | Function のメトリクス・Budgets は無料枠内。アラームやログを追加しない限り 0 に近い |
| GitHub Actions | パブリックリポジトリのため無料（AWS の費用ではない） |

実績は、タグの有効化後に Cost Explorer で確認し、月 1 ドルを超えたときは通知メールを手がかりに内訳を調べる。

## DNS のスナップショット

適用前にホストゾーンの全レコードを保存し、適用後に比較する。

```bash
aws route53 list-resource-record-sets --hosted-zone-id <ZONE_ID> > route53-before.json
```

スナップショットには DKIM などが含まれるため、リポジトリにはコミットしない。比較では、追加した ACM 検証レコードとプレビューの Alias 以外に差分がないことを確認する。

## Function（認証・URL 書き換え）

`infra/functions/viewer-request.js` が本体で、`infra/lib/viewer-request.ts` が先頭に `AUTH_REQUIRED` と `AUTH_SHA256` を差し込む。本番とプレビューで別々の Function になる。

- プレビュー（`AUTH_REQUIRED=true`）: すべてのリクエストに Basic 認証を求める。viewer-request なのでキャッシュ参照より前に動き、`*.cloudfront.net` でも同じディストリビューションの Function が動く。認証が通らなければ、転送先も分からないよう 401 を返す。
- ハッシュが未設定・不正のとき、プレビューは**全リクエストを拒否する**（認証なしで公開しない）。
- 本番は認証なしで、書き換え（`/` → `/index.html`、`/en/` → `/en/index.html`）と 301（`/en` → `/en/`、`/index.html` → `/`、`/en/index.html` → `/en/`）だけを行う。クエリ文字列は転送でも保つ。
- 存在しないパスは S3 の 403/404 になり、CloudFront のカスタムエラー応答で `/404.html`（応答 404）に置き換わる。
- Function はログを出力しない。コードは 10KB 未満に収める。
- プレビューのビルドには `PUBLIC_SITE_ENV=preview` を付ける。全ページに `<meta name="robots" content="noindex, nofollow">` が入る（本番は付けない）。サイトマップ（ZJS-12）にはプレビューを含めない。

## プレビュー認証のハッシュとローテーション

平文の資格情報（`user:pass`）は GitHub Secrets など、リポジトリの外で管理する。Function に入るのは SHA-256 のハッシュだけで、`cdk synth`／`deploy` を実行する環境の環境変数 `PREVIEW_AUTH_SHA256` で渡す。ハッシュは CloudFormation テンプレートと Function コードに残るため、リポジトリ・ログ・成果物に出さない（`cdk.out` は ignore 済み）。

1. 新しい資格情報を作る。ハッシュはソルトなしの高速な SHA-256 で（CloudFront Functions では bcrypt などが使えない）、漏れると総当たりが速いため、パスワードは 32 文字以上の長いランダム文字列にする。スクリプトは 32 文字未満を拒否する。例: `openssl rand -base64 36`。
2. ハッシュを作る。引数や履歴に残さないよう、標準入力で渡す。
   ```bash
   read -rs CRED   # 「user:pass」を入力
   printf '%s' "$CRED" | node infra/scripts/hash-preview-auth.ts
   unset CRED
   ```
3. GitHub Secrets の平文と、`PREVIEW_AUTH_SHA256`（ハッシュ）を更新する。
4. インフラ更新（承認付きの手動ワークフロー、ZJS-8）で Function を再デプロイする。再デプロイ前は古い資格情報が有効で、反映後は新しい資格情報だけが通る。
5. 新しい資格情報で認証でき、古い資格情報と認証なしが 401 になることを確認する。

資格情報はほかのサービスと共用しない。Function の設定を読める管理者にはハッシュが見えるため、管理権限を限定する。

## 公開ワークフロー（`publish.yml`、ZJS-9）

`main` への push で本番、`preview` への push でプレビューを公開する（仕様書 §9.2）。手順は次のとおり。`pnpm check`・`pnpm test`・`pnpm build`・`node scripts/verify-dist.ts`（日英切り替え、ページ内リンク、参照ファイル、環境ごとの noindex・解析タグの出し分け）に成功したときだけ AWS のロールを引き受けるので、検証に失敗した変更は配信中のファイルに触れない。

`scripts/publish.sh release` が、次の順に行う。

1. `_astro/`（`public, max-age=31536000, immutable`）→ `public/` 配下などの HTML 以外（`public, max-age=3600`）→ HTML（`max-age=0, must-revalidate`）の順に配置する。
2. HTML と `public/` 配下のパスだけを無効化し、完了を待つ（`_astro/` は無効化しない）。
3. 公開後の確認。HTTP→HTTPS の 301、日英ページ、存在しないパスの 404、`_astro/` の長期キャッシュ。存在するページが 200 で、存在しないパスが 403 なら、権限ではなくエラー応答の設定の不備と切り分ける。確認先は `*.cloudfront.net`（本番の Alias は ZJS-14 まで無い）。プレビューは認証なしで 401 になることを確認する。
4. 成果物を `releases/<環境>/<コミット ID>/` に保管し、`releases/<環境>/LATEST` を更新する。
5. 今回のビルドに含まれず、最終更新から 30 日を超えた旧アセットだけを削除する（失敗しても公開は成功とする）。

途中（1〜3）で失敗したら、`LATEST` が指す直前の成功版を同じ手順で再公開し、ワークフローは失敗として終わる。直前の成功版が無い（初回）か、保管先のライフサイクル（30 日）で消えていれば復旧できない。公開コミット・日時・結果は、ジョブの要約に記録する。環境ごとに直列化し、進行中の公開はキャンセルしない。

### 事前準備（サイト所有者が 1 回だけ。GitHub の設定変更なので、実行前に確認する）

公開ロールの信頼条件は `ref:refs/heads/main`・`ref:refs/heads/preview` なので、公開ジョブには GitHub の Environment を使わない（`sub` が変わる）。値はリポジトリの Actions 変数・Secret に登録する。

1. `IzuSanSite` を `infra` ワークフローで適用する（このブランチの出力追加を反映するため）。出力には、バケット名・ディストリビューション ID・ドメインが入る。
   ```bash
   aws cloudformation describe-stacks --stack-name IzuSanSite --query 'Stacks[0].Outputs' --output table
   ```
2. リポジトリの Actions 変数を登録する（Secret ではない）。

   | 変数 | 値 |
   | --- | --- |
   | `AWS_ACCOUNT_ID` | AWS アカウント ID |
   | `RELEASES_BUCKET` | 出力 `ReleasesBucketName` |
   | `PRODUCTION_SITE_BUCKET` / `PREVIEW_SITE_BUCKET` | 出力 `ProductionSiteBucketName` / `PreviewSiteBucketName` |
   | `PRODUCTION_DISTRIBUTION_ID` / `PREVIEW_DISTRIBUTION_ID` | 出力 `ProductionDistributionId` / `PreviewDistributionId` |
   | `PRODUCTION_DISTRIBUTION_DOMAIN` / `PREVIEW_DISTRIBUTION_DOMAIN` | 出力 `ProductionDistributionDomain` / `PreviewDistributionDomain`（`*.cloudfront.net`） |
   | `CF_ANALYTICS_TOKEN` | Cloudflare Web Analytics のトークン（任意。本番のビルドだけに入る。ZJS-11 以降で登録する） |

3. 任意: Secret `PREVIEW_BASIC_AUTH`（`user:pass` の平文）を登録すると、プレビューの公開後に、認証後の日英ページと 404 まで確認する。未登録なら、認証なしで 401 になることだけを確認し、警告を出す。平文はパブリックリポジトリのログに出さない（curl の引数に載せず、標準入力で渡す）。
   ```bash
   gh secret set PREVIEW_BASIC_AUTH      # 値は標準入力で入力する
   gh variable set AWS_ACCOUNT_ID --body <アカウント ID>
   ```

## ロールバック手順書（ZJS-10）

公開は、`releases/<環境>/<コミット ID>/` に保管した成功版へ戻せる（仕様書 §9.3）。保管先は公開先とは別のバケット（`RELEASES_BUCKET`）で、`releases/` に 30 日のライフサイクルがある。公開先にはライフサイクルがない。環境ごとに、直前の成功版のコミット ID が `releases/<環境>/LATEST` に入る。

### 手動ロールバック

1. 戻す版を決める。保管済みのコミット ID を確認する。
   ```bash
   aws s3 ls s3://<RELEASES_BUCKET>/releases/<環境>/      # <環境> は production または preview
   aws s3 cp s3://<RELEASES_BUCKET>/releases/<環境>/LATEST -   # 直前の成功版
   ```
2. 起動する。実行する参照（`main` は本番、`preview` はプレビュー）の環境へ公開される。コミット ID は 40 桁で指定する。再ビルドはしない。
   ```bash
   gh workflow run rollback.yml --ref preview -f commit=<40 桁のコミット ID>
   gh run watch <実行 ID>
   ```
3. 確認項目（ワークフローが自動で確認し、1 つでも失敗すると失敗で終わる）。
   - HTTP→HTTPS の 301。日英ページ 200。不存在パスの 404（403 のままなら、権限ではなくエラー応答の設定を疑う）。`_astro/` の長期キャッシュ。プレビューは認証なしで 401。
   - ジョブの要約に、再公開したコミット、日時、結果が残る。
   - 必要なら、公開先と保管済みの成果物が一致することを確かめる（`aws s3api list-objects-v2` の ETag の比較）。
4. 成功すると `LATEST` が戻した版になる。最新へ戻すには、`publish` を手動起動する（`gh workflow run publish.yml --ref <ブランチ>`）か、新しいコミットを push する。

### 自動復旧

公開（`publish.yml`）の配置〜公開後の確認で失敗すると、`LATEST` の版を同じ手順で再公開し、ワークフローは失敗で終わる。ジョブの結果は `rolled-back:<コミット ID>`。事前に、通常の公開を 1 回成功させておく（`LATEST` が必要）。初回の公開、または 30 日公開が無く `LATEST` が消えたときは復旧できない（`failed-no-previous`）。

確認のしかた（初回公開前と、公開の仕組みを変えたとき）:

```bash
gh workflow run publish.yml --ref preview -f simulate_failure=true
```

配置の後に意図的に失敗し、`直前の成功版 … を再公開する` → 公開後の確認 → `rolled-back:<コミット ID>` になる。終了後は、サイトが直前の成功版のままなので、通常の `publish` を起動して最新へ戻す。

### 失敗時の対応

| 症状 | 対応 |
| --- | --- |
| `rollback-failed`（自動復旧にも失敗） | 公開後の確認のログで原因を読み、保管済みの別のコミット ID で手動ロールバックする |
| `failed-no-previous` | 復旧できる版が無い。原因を直して再公開する。本番を公開する前なら外部には影響しない |
| `保管済みの成果物がない` | コミット ID の誤り、または 30 日で削除済み。`aws s3 ls` で存在する ID を確認する |
| `Actions の変数 … が未設定` | 「事前準備」の変数を登録する |
| ロールの引き受けに失敗 | 起動した参照が `main`・`preview` か、OIDC の信頼条件（`sub` は不変の ID）を確認する |
| 公開が同時に走っている | 同じ環境の公開とロールバックは直列化される。進行中の公開は止めず、終わるのを待つ |

### 実演の記録（2026-10-27、プレビュー）

| 項目 | 手動ロールバック | 自動復旧（`simulate_failure`） |
| --- | --- | --- |
| 実行 | `rollback`、実行 ID 40433298789 | `publish`、実行 ID 40434223249 |
| 日時（UTC） | 01:33:45〜01:34:31 | 01:43:13〜01:44:41 |
| 対象 | `cb203040c979dde2deb935049c516dc390de8d08`（直前の版 `019b5fa…` から戻した） | 失敗した `019b5fa74db594bb74b20e3cdf11796fa8e594fd` から、直前の成功版 `cb203040…` へ |
| 所要時間 | 約 46 秒（無効化の完了待ちが約 21 秒） | 失敗から復旧の確認まで約 35 秒 |
| 結果 | 成功。公開後の確認がすべて OK | 結果 `rolled-back:cb203040…`。ワークフローは failure で終了（設計どおり） |
| 整合 | 公開先 232 ファイルが保管済み 232 ファイルと ETag まで一致。余分なファイルなし。HTML は `max-age=0, must-revalidate` | 同じ手順で再公開し、公開後の確認がすべて OK |

保管先のライフサイクル（`releases/` の 30 日、1 ルール）と、プレビューの公開先にライフサイクルが無いことを、S3 の設定の読み取りで確認した。本番の実演は、本番の変数と Alias がそろう ZJS-14 の時点で、同じ手順で行う。

### 解析タグの切り替え

`PUBLIC_SITE_ENV=preview` のビルド（`preview` ブランチ）は、`noindex` を出し、解析タグを入れない。本番のビルドだけが、変数 `CF_ANALYTICS_TOKEN` があるときに Cloudflare Web Analytics のタグを入れる。`scripts/verify-dist.ts` が、プレビューに解析タグが混入していないこと、本番に `noindex` が無いことを公開前に検証する。

### 検索・共有まわり（ZJS-12）

- 共有画像は、ビルド時に `src/pages/og/[lang].png.ts`（`src/lib/og-image.ts`、satori と resvg）が `dist/og/ja.png`・`dist/og/en.png`（1200×630）として出力する。名前と一言はプロフィールから取る。フォントは `@fontsource` のサブセットを字ごとに読む。
- `robots.txt` と `sitemap.xml` は、`PUBLIC_SITE_ENV` でビルド時に出し分ける。本番はクロール許可と日英の alternate 付きサイトマップ、プレビューは全面拒否と空のサイトマップ。
- OGP の `og:url`・`og:image` は環境の URL を指す（プレビューは `https://preview.izu-san.com`。画像も認証の内側にあるので、共有カードの確認は認証済みの環境で行う）。canonical と hreflang は、どちらの環境でも本番の URL。
- `public/`（`favicon.svg`）と、生成した画像・`robots.txt`・`sitemap.xml` は、`scripts/publish.sh` が `_astro/` 以外として `max-age=3600` で配置し、公開のたびに無効化する。
- `scripts/verify-dist.ts` が、OGP・canonical・hreflang・JSON-LD（メールアドレスを含まない）・`robots.txt`・`sitemap.xml` を環境ごとに検証する。
- Cloudflare Web Analytics のトークン（公開される値）は、Actions の変数 `CF_ANALYTICS_TOKEN` に登録する。未登録なら本番にもタグは入らない。登録後の公開で、本番の HTML にタグが入ることを確認する。
