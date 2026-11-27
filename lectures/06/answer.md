# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  直接登録するエージェント：search_materials
  MCPサーバーを使うエージェント：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- 気づき・疑問：
　　設定ファイルにサーバーを追加すると、エージェント本体を書き換えずに、使えるツールが増えた。　
　　用語集とfetchはコマンドでCodespaces内に起動し、AWSのサーバーにはURLで接続するという違いがあった。
　　AWSの検索では、日本語で検索したあとに英語でも検索していた。1つの質問に対して、モデルがツールを複数回呼ぶことを確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
　　app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加し、講義の要点を返すツールを公開した。
　　宿題の変更では、エージェント本体の app/mcp_agent.py と接続設定の app/mcp_servers.json は変更しなかった。
- 結果：
　　--list-tools の一覧に glossary_get_lecture_summary が増え、ツールの総数は7個から8個になった。
　　「第2回では何を学びますか？」と質問すると、次の呼び出しが確認できた。
　　[tool call]   glossary_get_lecture_summary({'lecture': 2})
　　ツールが返した第2回の要点を使って回答が作られた。モデル応答は2回だった。
　　uv run pytest -q の結果は 21 passed in 4.03s だった。
- 気づき・疑問：
　　サーバー側で公開するツールを追加すると、エージェント側を変更せずに、新しいツールを利用できた。
　　サーバーから受け取ったツールの名前・説明文・引数をもとに、モデルが質問に合うツールを選んで呼び出すことを確認できた。