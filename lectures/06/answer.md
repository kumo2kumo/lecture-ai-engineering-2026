# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
   ```
    [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
    [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
    [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})
    [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'What is Amazon S3?', 'context': '### S3 Versioning\n\nYou can use S3…
    [tool call]   glossary_search_glossary({'query': 'S3'})
    [tool return] glossary_search_glossary -> 用語集に「S3」は見つかりませんでした。…
    [usage] 入力 15,959 tokens / 出力 178 tokens / モデル応答 4 回
    ```
- 気づき・疑問：
    - modelを1追加したら、ツール（`uv run python -m app.mcp_agent --list-tools`）も1増えるわけではなく、MCPの中に複数のツールが入ってる場合もある。
    - STEP4で、`uv run python -m app.mcp_agent --trace "AWSのドキュメントを検索して、Amazon S3 のバージョニングを2行で説明して"`に対して、awsのMCPが呼ばれた後に、自作のMCP（glossary_search_glossary）ツールも呼ばれている。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
    - mcp_server.pyに`server.tool()(tools.get_lecture_summary)`追加
- 結果：
    - `uv run python -m app.mcp_agent --list-tools`で、[glossary_get_lecture_summary]がツールとして見えるようになった
    - `v run python -m app.mcp_agent --trace "第4回の講義の要点は"`実行結果
    ```
    [tool call]   glossary_get_lecture_summary({'lecture': 4})
    [tool return] glossary_get_lecture_summary -> # 第4回 評価（評価セットとLLM-as-a-Judge）
    [usage] 入力 5,939 tokens / 出力 447 tokens / モデル応答 2 回
    ```
- 気づき・疑問：
    - tool・関数を作っておけば、それをMCP化するのは想像以上に簡単。mcp_serverの設定にその関数を入れ込めばいいだけ。
