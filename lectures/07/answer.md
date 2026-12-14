# 第7回 演習・宿題の回答

## 1 演習

### 1.1 terraform plan の最後の行

```text
Plan: 36 to add, 0 to change, 0 to destroy.
```

plan は「36 to add, 0 to change, 0 to destroy」で、destroy / replace はなかった。

### 1.2 Lambda ブロック（マスク済み）

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage {
          + size = (known after apply)
        }

      + logging_config {
          + application_log_level      = (known after apply)
          + log_format                 = (known after apply)
          + log_group                  = (known after apply)
          + system_log_level           = (known after apply)
        }

      + tracing_config {
          + mode = (known after apply)
        }
    }
```

### 1.3 terraform apply の最後の行

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
```

### 1.4 CloudFront distribution id

```text
E1U3KPN4QL32WG
```

### 1.5 未認証 curl の1行目

```text
HTTP/2 401
```

### 1.6 Lambda ログ（抜粋）

```text
2026-12-14T07:32:39.885000+00:00 2026/12/14/[LATEST]34ae66df1f8f4f8ba551a0018ed0dae Using model: us.amazon.nova-lite-v1:0
2026-12-14T07:32:40.659000+00:00 2026/12/14/[LATEST]34ae66df1f8f4f8ba551a0018ed0dae Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンアシスタントです。様々な質問に答え、お手伝いすることが私の役目です。どうぞお気軽に質問してくださいね。"}], "role": "assistant"}], "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 38, "totalTokens": 49, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}}
2026-12-14T07:32:40.666000+00:00 2026/12/14/[LATEST]34ae66df1f8f4f8ba551a0018ed0dae REPORT RequestId: cd2a857e-c655-4d33-ae40-3f9884febb021 Duration: 2503.23 ms Billed Duration: 2860 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 356.76 ms
```

## 2 宿題（基礎）

### 2.1 どこまで進んだか

- 基礎

### 2.2 やったこと

- 演習のとおり、CloudFront 経由でチャットアプリにサインインし、「こんにちは。自己紹介を一言でお願いします。」と質問して回答が返ることを確認した。
- 未認証でチャット API を curl すると HTTP/2 401 になることを確認した。
- Lambda のログから、使用モデル・入出力トークン数・実行時間を確認した。
- その実測トークン数を使って月額を試算した。
- 構成を `terraform state list`（36 リソース）で裏付けた。

### 2.3 基礎の記録

#### 2.3.1 動作

- 使用モデル（ログより）: `us.amazon.nova-lite-v1:0`
- トークン数（ログの usage より、1 回の質問）: 入力 11 トークン、出力 38 トークン、合計 49 トークン
- 実行時間（ログの REPORT より）: Duration 2503.23 ms、Billed Duration 2860 ms、Memory Size 128 MB、Max Memory Used 90 MB、Init Duration 356.76 ms
- 質問「こんにちは。自己紹介を一言でお願いします。」に対し、画面に「こんにちは！私はオープンアシスタントです。様々な質問に答え、お手伝いすることが私の役目です。どうぞお気軽に質問してくださいね。」と回答が返った。
- なお、STEP1 の直接の Bedrock 呼び出し（`aws bedrock-runtime converse`）でも Nova Lite から回答が返った。

#### 2.3.2 公開範囲

- CloudFront の画面は、ログインした allowed_emails のユーザーのみが利用できる。画面に新規登録（サインアップ）の導線はなく、招待されたユーザーのみがサインインできる。
- 未認証でチャット API に POST すると `HTTP/2 401`（`{"message":"Unauthorized"}`）が返り、認証なしでは回答生成は利用できない。

#### 2.3.3 構成

- CloudFront = 画面配信
- S3 = 画面保存（フロントエンドの静的ファイル）
- Cognito = 認証（ユーザープール、招待ユーザー）
- API Gateway = 入口（Cognito 認可つき POST /chat）
- Lambda = 処理（`simplechat-chat`、Python 3.14、メモリ 128 MB、タイムアウト 30 秒）
- Bedrock Nova Lite = 回答生成（`us.amazon.nova-lite-v1:0`、共有 Bedrock ロール経由）
- CloudWatch Logs = ログ（`/aws/lambda/simplechat-chat`）
- state 用 S3 = Terraform state の保存先
- `terraform state list` で 36 リソースを確認した。主なものは次のとおり。

```text
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_integration.chat_post
aws_api_gateway_method.chat_post
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend.index.html
```

#### 2.3.4 月額試算

- 前提: 利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月。1 回あたりのトークン数は STEP5 のログ実測値（入力 11、出力 38）を使う。
- 単価（AWS 公式）: Amazon Nova Lite 入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン。
- 式: 月額 = 20,000 × (11 × 0.06 / 1,000,000 + 38 × 0.24 / 1,000,000)
- 計算: 20,000 × (0.00000066 + 0.00000912) = 20,000 × 0.00000978 = $0.1956
- 月額（Bedrock のみ）: 約 $0.20 / 月
- ただし、Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatch Logs などの従量料金は無料枠前で別途かかる。

## 3 AIツールを使った箇所と自分で確かめた範囲

- AI ツール（ブラウザ操作エージェント）を使った箇所: GitHub の fork 同期と Codespace 作成、ターミナルでの git / AWS / Terraform コマンドの入力と実行、CloudFront 画面の操作、answer.md の記入、commit・push・PR 作成。
- 自分で確かめた範囲: plan の「36 to add, 0 to change, 0 to destroy」、apply の「36 added, 0 changed, 0 destroyed」、CloudFront 画面へのサインインとチャットの回答、未認証 curl の 401、Lambda ログのモデル・トークン数・実行時間、`terraform state list` の 36 リソース。
- AWS SSO のデバイスコード承認と、Cognito の仮パスワードでの初回サインイン・新パスワード設定は、ユーザーの承認・入力を経て行った。

## 4 気づき・疑問

- CloudFront の作成には数分かかり、apply 全体で約 3 分程度だった。期限が近い演習では、CloudFront の作成を最優先で開始するのがよい。
- Lambda は直接 Bedrock を呼ぶのではなく、共有 Bedrock ロール（`simplechat-shared-bedrock`）を経由する構成だった。直接の Bedrock 呼び出しも成功したので、教材の「Lambda が共有 Bedrock へ自動切替」という説明と整合する。
- 新規 Codespace は最新の devcontainer から起動したため、Rebuild Container は実施せず、代わりに `terraform version`（v1.17.2）、`aws --version`（aws-cli/2.43.7）、`node --version`（v26.15.0）で環境を確認した。
- `aws configure sso` の対話プロンプトがブラウザ上のターミナルで入力を受け付けなかったため、同等の設定を `~/.aws/config` に直接書き、`aws sso login --use-device-code` でデバイスコード承認を行った。
- 新パスワードの値はエージェントにも表示・記録されておらず、ユーザーが忘れた場合は Cognito のパスワード再設定（サインイン画面の「Forgot password」）で再設定できるかを確認する必要がある。

## 5 片付け

- [ ] すぐに片付ける（terraform destroy を実行する）
- [x] 後で行う（予定の時期：2026年12月中）
- [ ] 片付けない

※ 提出確認のため、terraform destroy は実行していない。リソースは残っており、料金がかかり続ける。2026年12月中に destroy して片付ける予定。
