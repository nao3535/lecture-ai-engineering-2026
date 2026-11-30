# 第6回 解答

## 演習

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
  - サーバーを足すほど入力トークンが増え、コストが上がりました（715 → 2,224 → 6,345）。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に1行足して、「各回の内容を教えるツール」を使えるようにしました。ほかのファイルは変えていません。
- 結果：
  - ツールの一覧に、足したツール（glossary_get_lecture_summary）が出ました。
  - 「第2回では何を学びますか？」と聞くと、エージェントがこのツールを使い、第2回の内容（ファインチューニングと LoRA）を正しく答えました。
  - テストは全部通りました（21 passed）。
- 気づき・疑問：
  - エージェントのファイルを変えなくても、サーバーに1行足すだけで、新しいツールが使えるようになりました。
  - ツールの説明文の書き方で、AI がそのツールを使うかどうかが変わると思いました。
