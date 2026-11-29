# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[glossary_search_glossary]
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'}),aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
        mcp_server.pyに記述を追加し`server.tool()(tools.get_lecture_summary)`  、  
        新たにツールとして講義の要約を返すget_lecture_summaryを使用できるようにする  
        次に、`uv run python -m app.mcp_agent --trace "第2回では何を学びますか? "`  
        を実行し、ツール追加前と追加後の変化を確かめる
- 結果：  
    - 追加したツールを使用して回答を行った（get_lecture_summary）
    - 目的に合ったツールを使用したことでより講義の内容をより網羅した要約が可能になった。
    - ツールの追加前はツールコールが2回だったのに対して追加後は1回に減少した。適切なツールを用いたことでツールコールを減らすことができると考えられる。

    実際の出力
    - ツール追加前
        ```
        $ uv run python -m app.mcp_agent --trace "第2回では何を学びますか? "
        [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
        [model] gemini-3.5-flash-lite
        [tools] MCP サーバー（app/mcp_servers.json）
        第2回では、主に **LoRA** や **QLoRA** といった、大規模言語モデルの効率的なファインチューニング手法（PEFT）について学びます。

        具体的には、事前学習済みの重みを固定したまま、一部の小さなパラメータ（低ランク行列）だけを効率的に学習する「LoRA」の仕組みや、モデルを量子化してメモリを大幅に節約しながら学習を行う「QLoRA」についての知識と実践的な演習を扱います。

        関連する回：第2回

        - -- trace ---
        [tool call] glossary_search_glossary({'query': '第2回'})
        [tool return] glossary_search_glossary -> [{"term": "LoRA", "lecture": 2, "definition": "事前学習済みの重みは固定したまま、重みの更新分を2つの小さな行列の積（低ランク行列）で表し、その小さな行列だけを学習するPEFT手法。学習するパラ…
        [tool call] glossary_search_glossary({'query': '第2回の内容'})
        [tool return] glossary_search_glossary -> 用語集に「第2回の内容」は見つかりませんでした。…
        [usage] 入力 1,416 tokens / 出力 158 tokens / モデル応答 3 回
        ```
    - ツール追加後
        ```
        $ uv run python -m app.mcp_agent --trace "第2回では何を学びますか? "
        [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
        [model] gemini-3.5-flash-lite
        [tools] MCP サーバー（app/mcp_servers.json）
        第2回では、「ファインチューニングとLoRA」をテーマに以下の内容を学びます。

        - **事前学習とファインチューニングの違い**：ファインチューニングが向く場面や向かない場面の理解
        - **SFT（教師ありファインチューニング）**：入力と望ましい出力のペアを使った学習と、データ設計のポイント
        - **PEFTとLoRAの考え方**：全パラメータを更新せず、低ランク行列を追加して効率的に学習する仕組み
        - **QLoRAとの関係**：4bit量子化モデルとLoRAを組み合わせたメモリ効率の良い学習方法
        - **演習（Google Colab）**：小さなモデルを用いた、FAQデータによるLoRAの学習体験と評価

        関係する回：第2回

        - -- trace ---
        [tool call] glossary_get_lecture_summary({'lecture': 2})
        [tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

        ## この回のねらい

        - 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
        - LoRAの考え方を理解し、Google Colab上で小さなモデルを…
        [usage] 入力 1,276 tokens / 出力 187 tokens / モデル応答 2 回
        ```
- 気づき・疑問：
    エージェントがアクセス可能なツール群をMCPサーバとして、まとめて管理しておく仕組みと構成を学んだ。今回は使用可能なツール群を１つのMCPサーバー（mcp_server.py）にまとめたのち、`mcp_servers.json`でMCPサーバーごとにアクセス管理を行う構成だった。ツールを機能ごとのまとまりに分割して管理することで、保守やアップグレード作業が容易になるだろうと感じた。  
    疑問は実装コストがどれくらいかかるのかと思った点です。対象となるアプリケーションによっては必要なコストを考えて、場合によっては既存のAPIで対応できないのかや、外部に送信するデータの安全性などビジネス上の判断もかかわってくるので深く理解して実装コストについても理解できるところを目指したい。
