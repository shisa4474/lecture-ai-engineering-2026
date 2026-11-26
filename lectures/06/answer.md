# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：MCPサーバーを設定ファイルに追加するだけで、新しいツールがエージェントから利用できることを確認できた。ローカルで起動するサーバーだけでなく、AWSが公開している外部サーバーも同じように扱えることが印象的だった。また、質問内容に応じて適切なツールを自動で選択していることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py を変更し、get_lecture_summary をMCPツールとして公開した。エージェント側の実装は変更せず、ツール一覧に追加されることを確認した後、「第2回では何を学びますか？」という質問を実行して動作を確認した。
- 結果：ツール一覧に glossary_get_lecture_summary が追加されたことを確認できた。また、「第2回では何を学びますか？」という質問に対して、[tool call] glossary_get_lecture_summary({'lecture': 2})が実行され、第2回の講義概要が回答された。エージェント側を変更しなくても、MCPサーバー側で公開したツールを利用できることが確認できた。
- 気づき・疑問：エージェント側ではツールを追加していないにもかかわらず、MCPサーバー側で公開したツールが自動的に利用可能になったことが印象的だった。今後ツール数が増えた場合、似た機能を持つツールが複数あるときにどのように選択されるのか興味を持った。
