# GitHub Actions（CI と OIDC デプロイ）

Issue [#14](https://github.com/tag0203/kintore-memo/issues/14) の最初のスライスです。CI は pull request と `main` で毎回動きます。`main` への push で CI が成功すると `dev` へ自動デプロイします。`staging` と `prod`、それに任意の再実行は手動です。OIDC ロールが無い間は、自動も手動も成功したまま何もしません。

長期のアクセスキー（`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`）は使いません。リポジトリの Secrets にも置きません。Secret に置くのはデプロイロールの ARN（`AWS_DEPLOY_ROLE_ARN`）だけです。アクセスキーではありません。

## ワークフロー

| ファイル | いつ動くか | 内容 |
| --- | --- | --- |
| `.github/workflows/ci.yml` | pull request、`main` への push、手動 | `npm test`、`npm run typecheck`、`npm run build`、`npm run check:secrets`、`go test`（Go 1.26.10 以上の 1.26 系。CVE-2026-111943）、`govulncheck -scan symbol ./...`（`api/`。到達する既知の脆弱性で失敗）、`npm audit --omit=dev`（警告のみ。失敗にしない）。`infra/template.yaml` があるとき `sam validate --lint` と `sam build`。OIDC 用テンプレートがあればそれも lint。Actions はフルコミット SHA 固定 |
| `.github/dependabot.yml` | 週次 | Go modules（`api/`）、npm、GitHub Actions。Actions はコミット SHA 固定なので、その SHA と版のコメントを更新する |
| `.github/workflows/ensure-main-ci.yml` | 約1時間ごと。Actions タブから同じ確認を手動実行できる | `main` の先端 SHA に成功または実行中の CI が無いときだけ、その SHA へ CI を出す。人の push で CI が走っていれば何もしない |
| `.github/workflows/deploy.yml` | `main` への push、または `github-actions[bot]` による `main` の CI `workflow_dispatch` が成功したあと（自動は `dev` だけ）。Actions タブからの Deploy の手動実行（`dev` / `staging` / `prod`） | Secret `AWS_DEPLOY_ROLE_ARN` が空なら no-op。あるときだけ、**ビルドと AWS 資格情報をジョブ分離**したうえで `sam deploy` し、SPA を S3 に同期して CloudFront を無効化。自動実行は CI がテストした SHA を checkout する |

デプロイは `main` からの実行だけがロールを引き受けます。pull request ではデプロイしません。OIDC の信頼条件は AWS がマップする `workflow` claim（workflow の `name:`。既定は `Deploy`）でも限定します。GitHub の JWT にある `workflow_ref`（ファイルパス）は AWS STS の condition key に出てこないので使いません。reusable workflow 向けの `job_workflow_ref` も、直接起動の Deploy には使いません。

## main から dev への自動デプロイ

`deploy.yml` は CI（`.github/workflows/ci.yml` の `name: CI`）が完了した `workflow_run` でも動きます。条件は次のとおりです。

- 対象ブランチは `main`
- 起動元イベントは `push`、または `github-actions[bot]` が `main` に対して行った CI の `workflow_dispatch`。pull request の CI と、人が Actions タブから実行した CI ではデプロイしない。人の push は今までどおり即時に CI が走る。`GITHUB_TOKEN` の squash は `push` の CI を起動できないので、`.github/workflows/ensure-main-ci.yml` が約1時間ごとに `main` の先端を見て、その SHA の成功または実行中の CI が無いときだけ同じ SHA へ CI を出す。人がこの確認を手動実行しても同じ判定で、別の SHA は指定できない
- `github.event.workflow_run.conclusion == 'success'`
- 起動元の workflow 名は `CI`、workflow id は `372805829`（このリポジトリの `.github/workflows/ci.yml`）
- `path` は `.github/workflows/ci.yml`、またはその後ろに `@main` / `@refs/heads/main` / `@<40桁の sha>` が付いた形。Workflow Run の REST 例は `.github/workflows/build.yml@main` で、このリポジトリの現行レスポンスは接尾辞なし。ファイル部分と ref を分けて見る
- `head_repository` の full name と id が、実行中のリポジトリかつ id `1389679197` と一致すること。fork の head は拒否する
- デプロイ先は `dev` 固定。`staging` / `prod` は手動の `workflow_dispatch` だけ

重複していた `test` workflow（`test.yml`）は削除済みです。`npm test`、`go test`、Lambda バイナリのコンパイルは CI の app ジョブが実行し、同じジョブで型チェック、ビルド、`check:secrets`、CSP の smoke も走ります。SAM の validate / build と脆弱性（`govulncheck` は到達する既知の脆弱性で失敗、`npm audit --omit=dev` は警告のみ）は別ジョブです。`workflow_run` は列挙した workflow のどれか一つが完了すると起動するので、テスト用の workflow を足すと片方が成功しただけでデプロイします。完了順のずれを API で突き合わせる方式は使っていません。

checkout するコミットは `github.event.workflow_run.head_sha` です。`workflow_run` の `github.sha` はデフォルトブランチの先端であり、テストしたコミットとは限りません。

同じ環境へのデプロイは concurrency group `deploy-<environment>` で重ねません。進行中のデプロイはキャンセルしません。GitHub はこのグループの待ちを 1 本だけ残し、新しい run が待ちの run を置き換えます。置き換えられた run のアプリケーション変更は、実行される run が最後の成功デプロイとの差分で見るので、デプロイから落ちません。自動実行は手動の `dev` と同じ `deploy-dev` に入ります。`staging` と `prod` の手動実行は別グループのままです。

`workflow_run` には `paths` フィルタがありません。gate は、GitHub Deployments の environment `dev` で最後に成功したデプロイの SHA から、テストした tip までの差分を見ます。push の `before` は使いません。CI がキャンセルされたり、`deploy-dev` の待ちが 1 本に置き換わったりしても、実行される run は未デプロイのアプリケーション変更を含んだ木をデプロイします。

成功した `dev` の publish のあと、`record-dev-deployment` が同じ SHA で deployment を作り、status を `success` にします。このジョブに AWS 資格情報はありません。手動の `dev` も記録します。`staging` と `prod` は記録しません。記録ジョブの `GITHUB_TOKEN` は `contents: read` と `deployments: write` です。gate は読み取りだけ（`contents: read`、`deployments: read`、`actions: read`）で、deployment は作りません。OIDC ロールの権限は変わりません。

gate の checkout は `fetch-depth: 0` でも、この run がキューに入ったときの `github.sha` までの履歴です。キュー後に `main` へ入ったコミットは含まれないので、計画の前に `origin/main` をもう一度 fetch します。git には `Authorization: Bearer` を付けません。GitHub の git smart HTTP は `GITHUB_TOKEN` の Bearer を受け取らず、ユーザー名入力で失敗します。`x-access-token:<token>` を改行なしの base64 にした Basic（`actions/checkout` と同じ）を使い、その base64 もマスクします。`set -x` は付けません。Deployments と CI 結論の REST は `Bearer` のままです。

- その範囲の変更が `docs/` 以下（ディレクトリ名は大文字小文字を区別する）と、拡張子 `.md` / `.markdown`（拡張子は区別しない）だけ、または差分が空なら、自動デプロイしません。ドキュメントだけの push でも CI 自体は動きます
- 成功記録が無い、API が読めない、SHA がリポジトリに無い、テストした SHA の祖先でないときは、範囲が分からないので tip をデプロイします
- テストしたコミットより新しいアプリケーションコミットが、すでに `dev` に載っているとき、またはそのコミット自身の CI（`push`、または `github-actions[bot]` の `workflow_dispatch`）が成功しているときは、古い SHA をデプロイしません。成功した新しい方のデプロイが新しい木を出すためです。新しいコミットの CI が失敗、実行中、または不明なときは、失敗した CI はデプロイを起動しないので、テスト済みの古い SHA をデプロイします
- 新しいコミットがドキュメントだけなら、テスト済みのアプリケーション SHA をデプロイします。そのドキュメントコミットの run が先に実行された場合も、最後の成功デプロイ以降にアプリケーション変更があれば、その tip をデプロイします
- 判定できない SHA（`main` の first-parent に無い、など）はデプロイしません。手動の `workflow_dispatch` はこの判定をしません

### 自動デプロイを一時的に止める

リポジトリ変数 `AUTO_DEPLOY_DEV` を `false` にします。Settings → Secrets and variables → Actions → Variables です。未設定または `true` のときは自動デプロイします。それ以外の値は打ち間違いとみなし、gate が失敗します。

この変数は自動実行だけを止めます。Actions タブからの手動 Deploy は今までどおりです。workflow 全体を無効にすると手動実行も止まるので、一時停止には使いません。再開するときは変数を `true` にするか、削除します。

本番 API は Go の `api/`（[#23](https://github.com/tag0203/kintore-memo/issues/23)）です。CI は `go test`、`govulncheck`、そのバイナリを対象にした `sam build` を実行します。Cloudflare DNS（[#13](https://github.com/tag0203/kintore-memo/issues/13)）はこのワークフローの対象外です。

## Deploy ジョブの分離

| ジョブ | AWS / `id-token` | 内容 |
| --- | --- | --- |
| `gate` | なし（`contents: read`、`deployments: read`、`actions: read`） | Secret `AWS_DEPLOY_ROLE_ARN` と `refs/heads/main` を確認。未設定なら以降を skip。自動実行では `AUTO_DEPLOY_DEV`、最後に成功した dev デプロイ以降の差分、新しいコミットの CI が成功済みかも見る。`origin/main` の更新は git Basic |
| `build` | なし | `sam build`。成果物を artifact へ |
| `deploy-stack` | OIDC | 検証済み SAM 成果物を `sam deploy`。公開スタック出力だけを artifact へ |
| `build-spa` | なし | `npm ci` / `npm run build` / `check:secrets`（公開 Cognito・API URL のみ） |
| `publish-spa` | OIDC | `dist/` を S3 同期し CloudFront を無効化 |
| `record-dev-deployment` | なし（`contents: read`、`deployments: write`） | `dev` の publish 成功後に、その SHA を GitHub Deployments の environment `dev` へ記録する。REST は `Bearer`。`staging` / `prod` では動かない |

`npm` の lifecycle やビルド依存が侵害されても、そのプロセスからは AWS 一時資格情報を読めません。ビルドを同じジョブの末尾へ移すだけでは不十分なため、資格情報付きジョブとは分けています。

## ログに出さないもの

- ワークフローは `set -x`、`sam --debug`、`aws --debug` を使いません。
- ロール ARN は Secret です。GitHub はステップの env と action の `with:` を出す前に、その値を `***` にします。形の確認はスクリプトの中で行い、値そのものは出しません。同じ名前の Variable へはフォールバックしません。Variable は自動では伏せられず、runner は `add-mask` より前に env と `with:` を出すので、フォールバックを書くとアカウント ID が再び平文になります。`GITHUB_TOKEN` に Variables の read はなく、そのための PAT は置きません。一時クレデンシャルは `configure-aws-credentials` がマスクし、ステップ出力には出しません。
- `sam deploy` の出力は `scripts/filter-sam-deploy-log.mjs` を通します。`CloudFormation outputs from deployed stack` から `Successfully created/updated stack` の手前までを捨て、進捗とエラーは残します。`pipefail` なので SAM が失敗すればステップも失敗します。スタックの値は `describe-stacks` で取り、コマンド置換に入れてログには出しません。CloudFront のディストリビューション ID、SPA バケット名、Cognito の ID、API の URL は、次のコマンドの前に `add-mask` します。
- ジョブ開始時にアクセスキー系の環境変数があると、引き受ける前に失敗します。
- デプロイロールは Notion 用 SSM パラメータの読み書きを明示的に拒否します。値は [aws-deploy.md](./aws-deploy.md) のとおり、手元の CLI で作ります。ワークフローはパラメータ名を解決しません。
- `npm run check:secrets` は (1) ブラウザ側と `dist/` にトークン名・ホストが無いこと、(2) **追跡ファイル全体**に Notion トークン値（`ntn_…` / `secret_…`）が無いことを見ます。漏れていたらファイルパスとパターン名だけを出し、一致した中身は出しません。

## 一度だけ用意する IAM

テンプレートは `infra/github-oidc.yaml` です。アプリの `template.yaml` とは別スタックです。Actions からは適用しません。アカウントに管理者としてサインインし、**ap-northeast-1** で実行します（ワークフローのリージョンと揃えます）。

**順序:** この OIDC ブートストラップを先に更新・適用してから、アプリの `sam deploy` を行ってください。アプリの API ロールは PermissionsBoundary `kintore-memo-api-permissions-boundary` を必須にします。境界ポリシーが無いとアプリスタックのロール作成・更新は失敗します。

```bash
aws cloudformation deploy \
  --template-file infra/github-oidc.yaml \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --no-fail-on-empty-changeset
```

同じ URL の OIDC プロバイダがアカウントに既にあるときは、プロバイダを二重に作れません。その ARN を渡します。

```bash
aws cloudformation deploy \
  --template-file infra/github-oidc.yaml \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --no-fail-on-empty-changeset \
  --parameter-overrides \
    CreateOidcProvider=false \
    ExistingOidcProviderArn=arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com
```

成功したら、出力 `DeployRoleArn` を控えます。git には書きません。

```bash
aws cloudformation describe-stacks \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --query "Stacks[0].Outputs[?OutputKey=='DeployRoleArn'].OutputValue" \
  --output text
```

GitHub の **Settings → Secrets and variables → Actions → Secrets** に、名前 `AWS_DEPLOY_ROLE_ARN` でその ARN を追加します。Variables には置きません。Secret が無い、または空のとき、Deploy ワークフローは AWS を呼ばずに成功します。

### すでに Variable にある場合

`main` の古いワークフローは Variable の `AWS_DEPLOY_ROLE_ARN` を読みます。Secret を先に作り、この変更が `main` に入ってから Variable を消します。先に Variable を消すと、マージまでの自動デプロイが止まります。

1. **Settings → Secrets and variables → Actions → Secrets** で、名前 `AWS_DEPLOY_ROLE_ARN`、値はいまの Variable と同じロール ARN を追加する
2. この変更を `main` にマージする
3. 同じ画面の **Variables** から `AWS_DEPLOY_ROLE_ARN` を削除する

Secret を作る前にマージした場合、そのデプロイは成功のまま何もしません。Secret を作ったあと、Actions の **Deploy** を `main` で手動実行します。Variable へのフォールバックはありません。Secret が空のときに Variable を `env` や `with:` へ足すと、runner がその値を平文で出すためです。

この移行で `infra/github-oidc.yaml` の出力説明は Secret 向けに直しています。ロールの ARN は変わらないので、OIDC スタックの再適用は要りません。

## 信頼ポリシー

プロバイダ URL は `https://token.actions.githubusercontent.com`、audience は `sts.amazonaws.com` です。証明書の thumbprint はテンプレートに書きません。IAM が CA から取得します。

このリポジトリは 2026-09-26 作成なので、OIDC の `sub` は不変 ID 付きです。確認:

```bash
gh api repos/tag0203/kintore-memo/actions/oidc/customization/sub
```

現在の prefix は `repo:tag0203@20207728/kintore-memo@1389679197` です。`main` で Deploy を実行したときの `sub` は次です。

```text
repo:tag0203@20207728/kintore-memo@1389679197:ref:refs/heads/main
```

加えて AWS がマップする `workflow` を次に固定します（`.github/workflows/deploy.yml` の `name: Deploy`）。

```text
Deploy
```

テンプレートの既定パラメータがこの値です。信頼は `StringEquals` でこの `sub`・`aud`・`workflow` だけです。pull request、他ブランチ、名前の違う workflow、GitHub Environment は一致しません。Environment を足すと `sub` が `repo:…:environment:名前` に変わるので、そのときはテンプレートを更新します。

`workflow` はファイルパスではなく表示名です。同じ名前の別 workflow を `main` に置けば理論上は一致します。パス単位で縛るなら、GitHub の OIDC `sub` カスタマイズで `workflow_ref` を `sub` に含め、信頼条件の `sub` で照合してください（AWS は `workflow_ref` を単独の condition key としては公開していません）。

名前だけの古い形式（`repo:tag0203/kintore-memo:ref:refs/heads/main`）では引き受けられません。

自動デプロイの `workflow_run` でも、この信頼のままで引き受けられます。このイベントはデフォルトブランチ（`main`）で動き、OIDC トークンを要求するのは引き続き `name: Deploy` の workflow です。そのため `sub` は上の `ref:refs/heads/main`、`workflow` は `Deploy` のままです。`event_name` は `workflow_run` になりますが、信頼条件は `event_name` を見ていません。reusable workflow ではないので `job_workflow_ref` は `deploy.yml@refs/heads/main` であり、条件には使っていません。

CI から `workflow_call` で Deploy を呼ぶ方式にはしていません。その場合 AWS が見る `workflow` は呼び出し元の `CI` になり、信頼の更新と、CI という名前の workflow からの引き受けが必要になります。信頼条件はこの自動デプロイのために変えていません。アクセスログ、予約同時実行、CloudFront のレスポンスヘッダーポリシーの権限を足したときは、下の手順で OIDC スタックを先に更新します。

## 権限の範囲

ポリシーの実体は `infra/github-oidc.yaml` です。概要だけここに書きます。

デプロイロール `kintore-memo-gha-deploy` の権限は、インラインポリシーではなくカスタマー管理ポリシーです。ロールに付くインラインポリシーは合計 10,240 バイトまでで、flush 関数のステートメントを足すと超えます。管理ポリシーは 1 つ 6,144 バイト、ロールへのアタッチは 10 個までです。アクション、リソース、条件はインラインだったときと同じで、`ManagedPolicyArns` で次の 5 つを付けます。

| 管理ポリシー | 中身 |
| --- | --- |
| `kintore-memo-gha-deploy-cfn-sam` | CloudFormation と S3 |
| `kintore-memo-gha-deploy-lambda-iam` | Lambda、API ロールの IAM、アクセスキーの拒否 |
| `kintore-memo-gha-deploy-logs-http` | ログと HTTP API の動詞 |
| `kintore-memo-gha-deploy-data-edge` | DynamoDB、Cognito、CloudFront、EventBridge、Notion 用 SSM の拒否 |
| `kintore-memo-gha-deploy-http-api-tags` | ステージの `apigateway:TagResource` / `UntagResource` |

境界 `kintore-memo-api-permissions-boundary` は別の管理ポリシーのままです。デプロイロールには付けません。API ロールの権限は `infra/template.yaml` のインラインポリシーのままです。サイズは `npm test`（`infra/github-oidc.test.mjs`）が見ます。最小化 JSON で、管理ポリシーは 6,144 バイト以下、ロールのインライン合計は 10,240 バイト以下です。手元では `node infra/iam-policy-size.mjs` でも出せます。見積もりはパーティション `aws`、リージョン `ap-northeast-1`、12 桁のアカウント ID で、`${AWS::Partition}` などを展開したあと空白を除いた長さです。

| 許す | 範囲 |
| --- | --- |
| CloudFormation | スタック `kintore-memo-dev` / `staging` / `prod` と、SAM が成果物バケットに使う `aws-sam-cli-managed-default`。SAM Transform。`ValidateTemplate` のみリソース `*` |
| S3 | SPA バケット `kintore-memo-*-spa-<account>` と SAM 管理バケット。`ListAllMyBuckets` のみ `*`。ACL の付与はしない |
| Lambda / ログ | 関数名 `kintore-memo-*-api` と `kintore-memo-*-flush`（`PutFunctionConcurrency` / `DeleteFunctionConcurrency` を含む）と、そのロググループ、および `/aws/apigateway/kintore-memo-*-http`。`logs:DescribeLogGroups` はリソースを指定できないので `*` |
| EventBridge | ルール `rule/kintore-memo-*` への `PutRule` / `DeleteRule` / `DescribeRule` / `EnableRule` / `DisableRule` / `PutTargets` / `RemoveTargets` / `ListTargetsByRule` / `ListTagsForResource` / `TagResource` / `UntagResource`。Scheduler 用のロールは作らない |
| IAM | ロール `kintore-memo-*-api` の作成・更新は **PermissionsBoundary `kintore-memo-api-permissions-boundary` 付きに限定**。境界の削除は拒否。`iam:PassRole` は `lambda.amazonaws.com` だけ。API Gateway のサービスリンクロールを一度だけ作る権限 |
| DynamoDB | テーブル `kintore-memo-dev` / `staging` / `prod` |
| HTTP API | そのリージョンの `/apis` と `/tags`（GET/POST/PUT/PATCH/DELETE）。ステージの `AccessLogSettings` 更新もこの `PATCH` / `PUT` に含まれる。ステージのタグ付けだけ `apigateway:TagResource` / `UntagResource` を `/apis` と `/apis/*` に追加。`/tags` や全リソースには付けない |
| アクセスログの配信 | `logs:CreateLogDelivery` / `GetLogDelivery` / `UpdateLogDelivery` / `DeleteLogDelivery` / `ListLogDeliveries` / `PutResourcePolicy` / `DescribeResourcePolicies`。これらはリソースタイプが無く、`PutResourcePolicy` と `DescribeResourcePolicies` は単一ロググループの ARN では権限にならないので `*`。有効化に必要な `logs:DescribeLogStreams` / `FilterLogEvents` / `GetLogEvents` はアクセスロググループ `/aws/apigateway/kintore-memo-*-http`（`GetLogEvents` 用に `:log-stream` 側の `:*` も）だけ。Lambda のロググループと `*` には付けない |
| Cognito | `CreateUserPool` はリソースを指定できないため `*`。ほかは user pool |
| CloudFront | ディストリビューションの作成は `*`。タグ付き作成 API は `CreateDistribution` と `TagResource`（作成時は id が無いので `*`）。取得・更新・無効化はアカウント内の distribution。OAC は origin access control。レスポンスヘッダーポリシーの作成（`CreateResponseHeadersPolicy`）も id が無いので `*`。取得・更新・削除（`GetResponseHeadersPolicy` / `GetResponseHeadersPolicyConfig` / `UpdateResponseHeadersPolicy` / `DeleteResponseHeadersPolicy`）は `response-headers-policy/*` |

意図的に外しているもの:

- Lambda ロググループに対する `logs:DescribeLogStreams` / `GetLogEvents` / `FilterLogEvents`。HTTP API のアクセスログを有効にするとき AWS がこの 3 つを要求するので、アクセスロググループにだけ付ける
- デプロイロールへの `lambda:InvokeFunction`。終了の非同期呼び出しは API の実行ロールだけが行い、境界 `kintore-memo-api-permissions-boundary` が関数 `kintore-memo-*-flush` への `lambda:InvokeFunction` を許す。アクセスログは API Gateway のログ配信が書き、予約同時実行は関数の設定であって、デプロイロールの権限ではない
- アクセスキーの作成（明示的に拒否）
- Notion 用 SSM（`/kintore-memo/*/notion/*`）の読み書き（明示的に拒否）。ただし境界導入後も、正当な API ロール経由の Notion 読取は Lambda コード変更で間接利用され得る。デプロイ担当が SSM を直接読めないことと、Lambda が読めないことは別
- スタックの削除（`cloudformation:DeleteStack` は付けていません。削除は手元の管理者で行います）
- デプロイロール自身（`kintore-memo-gha-deploy`）の信頼ポリシー変更。管理できるロール名は `kintore-memo-*-api` だけです
- デプロイロールから他のロールへのマネージドポリシーのアタッチ（`iam:AttachRolePolicy` はありません）。上表の管理ポリシーは、このデプロイロール自身にブートストラップが付けるものです。Lambda の権限は `infra/template.yaml` のインラインポリシーのままにしてください
- API ロールへの `Action: '*'` 級の拡大。PermissionsBoundary がログ・DynamoDB アイテム・Notion SSM 読取・KMS（SSM経由）に上限を置く

`main` に入ったテンプレート変更は、このロールの範囲と境界の内側でそのまま適用されます。それは git に残る変更であり、アクセスキーを配ることではありません。

## GitHub 側で手動設定するもの（リポジトリ設定）

このリポジトリのコードだけでは Branch Protection / Rulesets / Environments は変わりません。公開リポジトリかつ個人利用でも、次を推奨します。

1. **`main` の Branch protection / Ruleset** … PR 必須、必須 CI（`CI` workflow）成功、管理者も含めて直 push 禁止、Rulesets で workflow / `infra/` 変更のレビューを強制できるならそうする
2. **GitHub Environment `prod`（任意）** … 必須 reviewer。入れる場合は OIDC の `sub` が `environment:prod` 形式になるので `infra/github-oidc.yaml` の信頼条件を同時更新し、Deploy の `prod` だけその Environment を `environment:` に指定する
3. **Actions の SHA pinning ポリシー** … 対応プランでは `sha_pinning_required` を有効化。ワークフローは既にフル SHA 固定
4. **Secret Scanning / Push Protection** … GitHub のリポジトリまたは org 設定で有効化（`check:secrets` の補完）

## アクセスログと予約同時実行の権限を先に適用する

`infra/github-oidc.yaml` に、HTTP API アクセスログ用のログ配信権限と、API Lambda の `lambda:PutFunctionConcurrency` / `DeleteFunctionConcurrency`、ロググループ `/aws/apigateway/kintore-memo-*-http` への `logs:CreateLogGroup` を足しています。アプリの `sam deploy` より先に、手元の管理者でこのスタックを更新します。

`main` は PR 必須です。マージ後、CI が成功すると `workflow_run` で `dev` が自動デプロイされます。先にロールを更新しないと、そのデプロイが権限不足で失敗します。`main` に入っている古い `infra/github-oidc.yaml` では足りません。この変更を含むツリーで、リポジトリルートから実行します。

```bash
aws cloudformation deploy \
  --template-file infra/github-oidc.yaml \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --no-fail-on-empty-changeset
```

成功の確認はスタックの状態だけを見ます。ロール ARN や他の出力は出しません。

```bash
aws cloudformation describe-stacks \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --query "Stacks[0].StackStatus" \
  --output text
```

`UPDATE_COMPLETE` になってから、アプリ側の変更を `main` にマージします。予約同時実行の値は `0` のままです。上げる手順は [aws-deploy.md](./aws-deploy.md) です。値を変えるだけなら、このスタックの再適用は要りません。

同じファイルには、CloudFront のレスポンスヘッダーポリシー用に `cloudfront:CreateResponseHeadersPolicy`（リソース `*`）と、`response-headers-policy/*` への `GetResponseHeadersPolicy` / `GetResponseHeadersPolicyConfig` / `UpdateResponseHeadersPolicy` / `DeleteResponseHeadersPolicy` も入っています。アクセスログ用にこのスタックを更新済みでも、その更新にはこの CloudFront 権限は含まれません。セキュリティヘッダーを `main` に入れる前に、上と同じコマンドをこのツリーで再実行し、`StackStatus` が `UPDATE_COMPLETE` であることを確認してください。確認は `StackStatus` だけです。ロール ARN は出しません。

## 下書きの自動反映を先に適用する

`infra/github-oidc.yaml` に、関数 `kintore-memo-*-flush`、そのロググループ、EventBridge ルール `rule/kintore-memo-*` の権限を足しています。境界ポリシー `kintore-memo-api-permissions-boundary` も、flush 関数のロググループへの `logs:CreateLogStream` と `logs:PutLogEvents` を許可します。同じ境界に `lambda:InvokeFunction` を、関数 `kintore-memo-*-flush` とそのバージョンへ足しています。API ロールが終了を非同期で渡すためです。デプロイロール自体には `lambda:InvokeFunction` を足していません。アプリの `sam deploy` より先に、手元の管理者でスタック `kintore-memo-github-oidc` を更新します。Actions からは更新しません。境界を更新する前にアプリをデプロイすると、ロールのポリシーは書けても、実行時の Invoke は境界で拒否されます。

`main` は PR 必須です。マージ後、CI が成功すると `workflow_run` で `dev` が自動デプロイされます。先にこのスタックを更新しないと、そのデプロイが権限不足で失敗します。この変更を含むツリーで、リポジトリルートから実行します。

```bash
aws cloudformation deploy \
  --template-file infra/github-oidc.yaml \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --no-fail-on-empty-changeset
```

成功の確認はスタックの状態だけを見ます。ロール ARN や他の出力は出しません。

```bash
aws cloudformation describe-stacks \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --query "Stacks[0].StackStatus" \
  --output text
```

`UPDATE_COMPLETE` になってから、アプリ側の変更を `main` にマージします。この権限をインラインポリシーのまま足すと、ロール `kintore-memo-gha-deploy` の合計が 10,240 バイトを超えてスタック更新が失敗します。適用するテンプレートは、次の節の管理ポリシーに分けた版です。

## デプロイロールのインラインポリシー上限

`kintore-memo-gha-deploy` のインラインポリシー合計が 10,240 バイトを超え、スタック `kintore-memo-github-oidc` の更新は IAM 409（`Maximum policy size of 10240 bytes exceeded for role kintore-memo-gha-deploy`）で失敗します。権限の追加も削除もしていません。同じステートメントを、上の 5 つのカスタマー管理ポリシーへ移しています。境界 `kintore-memo-api-permissions-boundary` の中身も変えていません。flush 関数 `kintore-memo-*-flush` の `logs:CreateLogGroup` は `kintore-memo-gha-deploy-logs-http` にあります。境界はこれまでどおり、そのロググループへの `logs:CreateLogStream` と `logs:PutLogEvents`、および `lambda:InvokeFunction` を許します。

デプロイ済みスタックの `HttpApiStageTagPolicy` は `AWS::IAM::Policy`（インライン名 `HttpApiStageTags`）です。同じ論理 ID のまま `AWS::IAM::ManagedPolicy` にすると、変更セットの作成が `Update of resource type is not permitted` で止まります。論理 ID は `DeployHttpApiStageTagPolicy` です。CloudFormation は新しい管理ポリシーを作り、古いインラインポリシーを消します。管理ポリシー名 `kintore-memo-gha-deploy-http-api-tags` はインライン名 `HttpApiStageTags` と別なので、作成が削除より先でも名前は重なりません。ロール更新はインラインポリシーを大きくするのではなく外すので、更新の途中で 10,240 バイトの合計は増えません。他の論理 ID は型が変わっていません。

この更新が終わる前の dev デプロイ（[run 38241587055](https://github.com/tag0203/kintore-memo/actions/runs/38241587055)）は、ロググループ `/aws/lambda/kintore-memo-dev-flush` の `logs:CreateLogGroup` が AccessDenied になります。アプリの `sam deploy` より先に、手元の管理者でこのスタックを更新します。Actions からは更新しません。リポジトリルートで、この変更を含むツリーを使います。

```bash
aws cloudformation deploy \
  --template-file infra/github-oidc.yaml \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --no-fail-on-empty-changeset
```

成功の確認はスタックの状態だけを見ます。ロール ARN や他の出力は出しません。

```bash
aws cloudformation describe-stacks \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --query "Stacks[0].StackStatus" \
  --output text
```

`UPDATE_COMPLETE` になってから、アプリをデプロイします。

## デプロイの実行

`AWS_DEPLOY_ROLE_ARN` を Secret に保存したあと、`main` への push で CI が成功すると `dev` は自動でデプロイされます。Secret が空の間は、その実行も成功のまま何もしません。同じ名前の Variable があっても使いません。

`staging` / `prod`、または `dev` の再実行は、Actions の **Deploy** を `main` で手動実行します。入力は `dev` / `staging` / `prod`（既定 `dev`）です。手動実行は `AUTO_DEPLOY_DEV` の影響を受けません。

行うことは次のとおりです。

1. AWS 資格情報の無いジョブで `sam build` し、成果物を artifact にする
2. OIDC ジョブで `sam deploy`（変更セットの確認待ちはしない）。スタック名は `kintore-memo-<environment>`。初回も先にスタックを作る
3. 公開出力だけを次のジョブへ渡し、AWS 資格情報の無いジョブで `npm ci` / `npm run build` / `check:secrets` する
4. OIDC ジョブで `SpaBucketName` が `kintore-memo-<environment>-spa-<account>` のときだけ `aws s3 sync dist/` し、ディストリビューションを無効化する

`infra/samconfig.toml` の `confirm_changeset = true` は手元用です。ワークフローは `--no-confirm-changeset` で上書きします。

実アカウントがまだ無い状態では、Secret を作らずにこのリポジトリをマージして構いません。CI は AWS なしで通り（`sam validate --lint` / `sam build` を含む）、Deploy は選んでも no-op です。

## 初回デプロイが ROLLBACK_COMPLETE で止まったとき

[run 38000076207](https://github.com/tag0203/kintore-memo/actions/runs/38000076207) は `HttpApiStage` の作成で `apigateway:TagResource` が拒否され、スタック `kintore-memo-dev` は `ROLLBACK_COMPLETE` です。ロールバックは各リソースの削除まで終わっているので、残っているのはスタックの記録だけです。`ROLLBACK_COMPLETE` は更新できないので、消してから作り直します。

この作業は手元の管理者で行います。デプロイロールには `cloudformation:DeleteStack` が無く、OIDC スタック自身も Actions からは更新しません。先にロールを更新してからスタックを消してください。順序を逆にすると、同じ拒否でもう一度 `ROLLBACK_COMPLETE` になります。

リポジトリルートで、更新済みの `infra/github-oidc.yaml` を使います。

```bash
aws cloudformation deploy \
  --template-file infra/github-oidc.yaml \
  --stack-name kintore-memo-github-oidc \
  --region ap-northeast-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --no-fail-on-empty-changeset
```

```bash
aws cloudformation delete-stack \
  --stack-name kintore-memo-dev \
  --region ap-northeast-1

aws cloudformation wait stack-delete-complete \
  --stack-name kintore-memo-dev \
  --region ap-northeast-1
```

上の run は、`UserPool` に `DeletionPolicy: Retain` を付ける前のものです。今のテンプレートでは、初回作成が失敗してもユーザープールは消えずに残り、作り直すたびに新しいプールができます。`wait` のあと、失敗した作成で残った空のプールを Cognito コンソールで削除します。同じ名前のプールが複数あり得るので、作成日時とユーザー数を見て、使用中のプールでないことを確かめてください。

そのあと、Actions の **Deploy** を `main` で `dev` として再実行します。
