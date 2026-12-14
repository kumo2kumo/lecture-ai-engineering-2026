# `search_materials` ツールの仕組み

対象: [app/tools.py](../../../app/tools.py) の `search_materials`（L105〜）

## 概要

第1〜3回の講義資料を**ベクトル検索（RAG）**して、質問に近いページを返すエージェント用ツール。

- エージェントが資料の中身を知りたいときに `search_materials(query="...")` として呼び出す。
- docstring「第1〜3回の本講義資料を検索し…」が、そのままモデルに渡るツールの説明文になる。

## 処理の流れ

実際の検索処理は [app/retrieval.py](../../../app/retrieval.py) の `search`（L127〜）。

1. `query` が空なら `ValueError` を投げる。
2. 検索用DB `data/rag_data/index.sqlite3` を読み取り専用で開く（`open_index`）。
3. `query` を Gemini の埋め込みモデル（`gemini-embedding-001`）でベクトルにする（`embed_text`、task_type は `RETRIEVAL_QUERY`）。
4. DB内の各ページのベクトルとのコサイン距離を sqlite-vec の `vec_distance_cosine` で計算し、近い順に上位5件（`RAG_TOP_K = 5`）を取り出す。
5. 各ページの本文・タイトル・ページ番号・回などを JSON で返す: `{"results": [...]}`

## エラー処理（tools.py L114〜119）

| 原因 | 返す内容 |
| --- | --- |
| 検索語が空 / DBファイルなし / SQLiteエラー | `{"error": "<メッセージ>", "results": []}` |
| Gemini APIエラー（キー不正・レート制限など） | `api_error_message` で分かりやすくしたメッセージを `error` に入れて返す |

例外で処理を止めずにエラーを文字列として返すので、モデルは「検索に失敗した」と理解して次の行動を選べる。

## 補足

- 検索対象は `config.py` の `RAG_DOCUMENT_IDS = ("lec01-main", "lec02-main", "lec03-main")` で第1〜3回に絞られている。
- 検索DBは事前に作っておく必要がある。作っていないと「検索DBがありません。」が返る。
