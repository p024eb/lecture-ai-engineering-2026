# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[search_materials]
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning Amazon S3 overview'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Amazon S3 FAQs', 'context': '#### What is Versioning?\n\nVersioning …
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_agent.pyに新しいツールを追加し、モデルにそのツールを使用して質問に回答してもらった。
- 結果：
(aie2026-exercises) @p024eb ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**をテーマに、以下の内容を学びます。

* **事前学習とファインチューニングの違い**：ファインチューニングが向く場面・向かない場面の理解
* **SFT（教師あり微調整）**：入力と出力のペアを用いた追加学習の仕組みと、データの質・形式の重要性
* **PEFTとLoRA**：全パラメータを更新するのではなく、小さな低ランク行列（アダプタ）だけを学習することで、メモリとコストを削減する仕組み
* **ハイパーパラメータと注意点**：ランク $r$、学習率、エポック数や、過学習（オーバーフィッティング）についての理解
* **QLoRAとの関係**：4bit量子化とLoRAを組み合わせたアプローチの考え方

また演習では、Google Colab上で小さなモデルを架空のFAQデータでLoRA学習させ、学習の前後で出力の品質や形式の遵守率がどのように変わるかを体験します。

関連回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 252 tokens / モデル応答 2 回
(aie2026-exercises) @p024eb ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run pytest -q
.....................                                                                                                                                      [100%]
21 passed in 4.85s
- 気づき・疑問：ツールの説明文と機能がマッチしない場合、エージェントは検証機能を設定してないとそのツールを使ったあと出力がおかしいことに気付かないのか？
