# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
```
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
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

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```


- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2NHWBT3RTO8QJ`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

`Bedrock response:`（jq で整形）

```json
Bedrock response:
{
  "output": {
    "message": {
      "content": [
        {
          "text": "眠い時の対処法には、以下のような方法があります。状況や環境に応じて、適切な方法を選ぶとよいでしょう。\n\n### 短期的な対処法\n\n1. **カフェインを摂取する**\n   - コーヒー、紅茶、エナジードリンクなどのカフェインを含む飲み物を摂取します。ただし、カフェインの効果は個人差があり、長期的な使用は健康に影響を与える可能性があるため、適量に注意しましょう。\n\n2. **軽い運動をする**\n   - 散歩、ストレッチ、軽いジョギングなどの運動は、血行を良くし、覚醒状態を促進します。\n\n3. **水を飲む**\n   - 脱水は眠気を引き起こす要因の一つです。水やスポーツドリンクを飲むことで体を目覚めさせることができます。\n\n4. **缶コーヒーを軽く叩く**\n   - コーヒーの缶を軽く叩くだけでも覚醒効果がある場合があります。\n\n5. **音楽を聴く**\n   - 好きな音楽や、アップビートな曲を聴くことで気分を高揚させることができます。\n\n6. **瞑想や深呼吸**\n   - 深呼吸や短時間の瞑想は、緊張を和らげ、集中力を高める効果があります。\n\n### 長期的な対処法\n\n1. **睡眠の質を向上させる**\n   - 睡眠環境の改善（冷暗所、静かな場所）、就寝時間の管理、睡眠ルーティンの確立などが重要です。\n\n2. **定期的な運動**\n   - 定期的な運動は、体全体の血行を良くし、睡眠の質を向上させます。\n\n3. **食生活の改善**\n   - カフェインやアルコールの過剰摂取を避け、バランスの取れた食事を取ることが重要です。\n\n4. **昼間の日光浴**\n   - 朝の自然光を浴びることで、体内時計をリセットし、昼間の覚醒度を高めることができます。\n\n5. **睡眠障害の治療**\n   - 睡眠時無呼吸症候群などの睡眠"
        }
      ],
      "role": "assistant"
    }
  },
  "stopReason": "max_tokens",
  "usage": {
    "inputTokens": 7,
    "outputTokens": 512,
    "totalTokens": 519,
    "cacheReadInputTokenCount": 0,
    "cacheWriteInputTokenCount": 0
  }
}
```

`REPORT`：

```text
2026-12-05T11:17:59.639000+00:00 2026/12/05/[$LATEST]8b5d3ee08ad84d7994a4ac362f7edf12 
REPORT RequestId: cab85c41-232e-453e-8f68-d3b6afcf91c5    Duration: 4754.81 ms    
Billed Duration: 5090 ms        
Memory Size: 128 MB     
Max Memory Used: 90 MB  
Init Duration: 334.21 ms
```

- 気づき・疑問：
  - まずは`simplachat/terraform`に移動してから各種実行を行うこと
  - 

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2 -> 実装
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 月額試算：
    - 使用モデル：nova-lite-v1: Price per 1M input tokens=$0.06, Price per 1M output tokens=0.24$
    - 7 input/512 output
    - 質問数：1500回/月(50回/日)  入力：100token/回 * 1500 = 0.15M  出力：1000token/回 * 1500 = 1.5M
    - 0.15*0.06 + 0.24* 1.5=**0.369$**/月
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：
  - 月額試算で質問数・入力・出力の利用量試算が難しい。どんな人達がどんな用途で使うかによって数が変わる。今回の試算はgoogle検索の代わりにAIを使う、程度の簡単で短い質問用途で試算した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - `index.py`内、`MAX_MESSAGE_CHARS`を超えた時のカスタム例外を追加、ユーザーに少し分かりやすくなるように。
- plan の差分（最後の行と、変わるリソース）：
```
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-05T11:01:55.159+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "Fc90A7gA2VFCXu4l//oti2cJrhcVCh1tdGG4Vx+vtgk="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```
- 変更の前後の結果（同じ質問での違い）：
  - 4000字を超える質問をした場合、
    - UIでは413ステータスコードを表示、CloudWatchには`Message too long: message must be at most 4000 characters`を表示
      - ` aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m   --filter-pattern '"Message too long"'`で確認可能
- 戻し方と、戻した結果：
  - commitしていない場合、変更を元に戻す
  - commitしている場合、git restoreで変更前に戻す
  - その後、再度terraform apply
- 気づき
  - `lambda.tf`L65でdataを宣言、L82でそのhashを見ているため、lambdaフォルダ内に変更が入った場合に、terraformが感知する。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / ○後で行う（予定の時期：2027.1上旬　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
