# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：

STEP1:
```
@p024eb ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate
2026/12/13 05:54:00 INFO mlflow.store.db.utils: Creating initial MLflow database tables...
2026/12/13 05:54:00 INFO mlflow.store.db.utils: Updating database tables
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 552661b
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 9.45s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.9 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.4 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・3.8 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 3.0 秒・中央値 2.9 秒・最大 3.8 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 552661b）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 05:55:02 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
```

STEP2:
```
@p024eb ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name 出典の指示なし
echo $?
[条件] モデル gemini-3.5-flash-lite ／ 指示 f5b3ae3f5037 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 552661b（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 4.70s
  ベースラインから変わったもの: 指示（答えが変わりうるので、段階1で測る必要があります）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・2.5 秒）
      回答の冒頭: 第1回講義資料によると、AIエンジニアリングにおける5つの工程は以下の通りです。  1. **問題設定**    - 入力と出力を決める    - 評価方法を決…
  lec02-lora     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・2.1 秒）
      回答の冒頭: 第2回の講義資料によると、LoRAでは以下のようになっています。  * **固定するもの：**   * 元の重み（モデル本体）は固定し、学習しません。 * **…
  lec03-loop     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 3 回・4.2 秒）
      回答の冒頭: 第3回講義資料では、エージェントの「ループ」の仕組みについて、次のような要素や流れとして説明されています。  - **基本的な仕組みと流れ**   - モデルが…
[集計]
  退行ケースの合格率: 0.00（ベースライン 1.00 ± 0.00）
  出典付与率: 0.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 2.9 秒・中央値 2.5 秒・最大 4.2 秒（ベースライン 平均 2.6 秒）
[判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 出典の指示なし）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 06:05:23 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
1
```

STEP3:
```
p024eb ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name 元に戻した
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 552661b（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 5.25s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・3.7 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.2 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・4.2 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 3.4 秒・中央値 3.7 秒・最大 4.2 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 元に戻した）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 06:23:02 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
```
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：退行ケース判定において出典部分から不合格になった。MLFLOWではexpected_lecture_rate、citation_rate、pass_rateが0になっていた。どちらもsearch_error_rateは変わらず0。instruction_shaだけが違う。

- 気づき・疑問：起こりうるエラーを想定してあらかじめて評価軸を作っとくのが難しいそう。それをやるコツは？

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：modelをgemini-3.1-flash-liteへ変更した。
- 結果：

| 値 | 見たところ |
|---|---|
| 品質 | 退行ケースの合格率は100%、出典付与率100% |
| 速さ | `latency_sec`が元では3.013に対して、変更後は5.92。`latency_sec_median`が2.87に対して、4.51、`latency_sec_max`が3.79に対して18.45 |
| 使う量 | `requests_per_question`がベースラインが2.3333333333333335で変更後は2　`input_tokens`がベースラインが11038で、変更後は21784　`output_tokens`がベースラインが657で変更後は2089 |
| 版 | `model_version`がベースラインがgemini-3.5-flash-lite、変更後は	gemini-3.1-flash-lite|

- 気づき・疑問：性能面では差がないが、速さ、トークン使用量の面においてはベースラインの方が優れている。トータルコストにおいてもベースラインの方が≈$0.0051
Lowest value
-25.66%と優れているため切り替えない方がいい。
