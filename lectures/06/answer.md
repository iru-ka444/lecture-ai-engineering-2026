# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：MCPサーバーを用いることで簡単にツールを使うことができた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：MCPサーバーに make_quiz のツールを追加した。
- 結果：範囲外の回は範囲外と返ってきた。関係ない事柄は(例：カレークイズ)は専門外と返答が来た。範囲内の回についてはクイズを出してくれた。
- 気づき・疑問：クイズを作ってというとQ&AのQだけ返答が来て、答えもつけてというとQとAの両方返ってきた。
