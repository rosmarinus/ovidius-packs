# ovidius-packs

ovidius（ラテン語・古典ギリシア語などの形態素解析器。翻訳の手助けをするもの。準備中）の**言語パック**の配布元。
言語ごとのデータ（形態論の辞書と語義など）を 1 つの圧縮ファイルにしたもので、必要な言語だけを入れて使う。
ファイルは Releases の [`packs`](https://github.com/rosmarinus/ovidius-packs/releases/tag/packs) に置き、一覧は
`index.json`（各パックの版・大きさ・sha256・ライセンス）。

Language packs for ovidius, a morphological analyzer for Latin, Classical Greek and other languages (in preparation).
The packs are attached to the [`packs`](https://github.com/rosmarinus/ovidius-packs/releases/tag/packs) release; `index.json`
lists them with their versions, sizes, sha256 and licenses.

## パック

| コード | 言語 | 中身 | ライセンス |
|---|---|---|---|
| `la` | ラテン語 | morpheus の stemlib、Whitaker's Words、Lewis & Short、Wiktionary（日本語） | MPL 2.0、CC BY-SA 4.0、Whitaker's Words（許諾） |
| `grc` | 古典ギリシア語 | morpheus の stemlib、LSJ（Logeion）、Wiktionary（英語・日本語）、GLAUx の頻度 | MPL 2.0、CC BY-SA 4.0 |
| `uk` | ウクライナ語 | brown-uk/dict_uk（ВЕСУМ）、Wiktionary、FrequencyWords | **CC BY-NC-SA 4.0（非営利のみ）**、CC BY-SA 4.0 |
| `ru` | ロシア語 | OpenCorpora、Wiktionary、FrequencyWords | CC BY-SA 3.0、CC BY-SA 4.0 |
| `it` | イタリア語 | Morph-it!、Wiktionary、FrequencyWords | CC BY-SA 2.0 / LGPL、CC BY-SA 4.0 |
| `non` | 古ノルド語 | Wiktionary（規則で作った形を含む）、Zoëga の辞書（1910） | CC BY-SA 4.0、パブリックドメイン（電子化版は MIT） |
| `sa` | サンスクリット語 | vidyut-prakriya で作った全語形（Dhātupāṭha を含む）、Wiktionary | MIT、CC BY-SA 4.0 |
| `en` | 英語 | AGID、Open English WordNet、EJDict-hand、UD English EWT、CMUdict | AGID（許諾）、CC BY 4.0、CC0、CC BY-SA 4.0、BSD-2 |

ウクライナ語のパック（`uk`）は辞書が CC BY-NC-SA 4.0 なので、**営利目的には使えない**。ovidius はこのパックを
入れる前に、その旨を示して確認する。

各パックの中に、元のデータのライセンスの文書（`LICENSE.md`）と出典（`README.md`）、ファイルの一覧と sha256
（`pack.json`）が入っている。パックのデータは ovidius のプログラム（MPL 2.0）とは別の著作物で、それぞれの元の
ライセンスに従う。

## 入れ方

ovidius の `ovidius-pack` か、GUI の「設定…」→「言語パック…」から入れる。

```
ovidius-pack list            # 入っているパックと、入れられるパック
ovidius-pack install la grc  # ダウンロードして入れる
ovidius-pack update          # 新しい版があれば入れ替える
ovidius-pack verify          # 入れたパックが壊れていないか確かめる
```

入れる場所は利用者のデータフォルダ（Windows は `%LOCALAPPDATA%\ovidius\packs`、macOS は
`~/Library/Application Support/ovidius/packs`、ほかは `~/.local/share/ovidius/packs`）。手で入れるときは、圧縮ファイルを
そこに展開する（`<コード>/` のフォルダができる）。

## 版

パックの版は作った日付（`2026.10.23` など）。新しい版は同じ `packs` のリリースのファイルを入れ替えて出す。
