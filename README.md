# ovidius-packs

ovidius（ラテン語・古典ギリシア語などの形態素解析器。翻訳の手助けをするもの。準備中）の**言語パック**の配布元。
言語ごとのデータ（形態論の辞書と語義など）を 1 つの圧縮ファイルにしたもので、必要な言語だけを入れて使う。
ファイルは Releases の [`packs`](https://github.com/rosmarinus/ovidius-packs/releases/tag/packs) に置き、一覧は
`index.json`（各パックの版・大きさ・sha256・ライセンス）。

Language packs for ovidius, a morphological analyzer for Latin, Classical Greek and other languages (in preparation).
The packs are attached to the [`packs`](https://github.com/rosmarinus/ovidius-packs/releases/tag/packs) release; `index.json`
lists them with their versions, sizes, sha256 and licenses.

## ウェブアプリ / Web app

**<https://rosmarinus.github.io/ovidius-packs/>**

ブラウザの中で動く ovidius（語の解析・変化表・発音）。入力した文はどこにも送らない。使う言語のパックを画面から入れると
ブラウザに保存され、次からはネットにつながっていなくても使える。スマホではホーム画面に追加して使える。

Ovidius in your browser (word analysis, inflection tables, pronunciation). Nothing you type is sent anywhere.
Language packs are kept in the browser and work offline; on a phone, add it to the home screen.

ウェブアプリには morpheus（MPL 2.0）を移植した部分が入っているので、同じ版のプログラムのソースを Releases の
[`web`](https://github.com/rosmarinus/ovidius-packs/releases/tag/web) に `ovidius-src.tar.gz` として置いている（ライセンスは MPL 2.0）。
The source code of the same version is attached to the [`web`](https://github.com/rosmarinus/ovidius-packs/releases/tag/web)
release as `ovidius-src.tar.gz` (MPL 2.0).

Pages は GitHub Actions（`.github/workflows/pages.yml`）が、Releases の `web` と `packs` のファイルから組み立てる。

## パック

| コード | 言語 | 中身 | ライセンス |
|---|---|---|---|
| `la` | ラテン語 | morpheus の stemlib、Whitaker's Words、Lewis & Short、Wiktionary（日本語） | MPL 2.0、CC BY-SA 4.0、Whitaker's Words（許諾） |
| `grc` | 古典ギリシア語 | morpheus の stemlib、LSJ（Logeion）、Wiktionary（英語・日本語）、GLAUx の頻度 | MPL 2.0、CC BY-SA 4.0 |
| `uk` | ウクライナ語 | morfologik-ukrainian-lt（brown-uk/dict_uk の ВЕСУМ から作られた LGPL 版）、Wiktionary、FrequencyWords | LGPL 2.1 以降、CC BY-SA 4.0 |
| `ru` | ロシア語 | OpenCorpora、Wiktionary、FrequencyWords | CC BY-SA 3.0、CC BY-SA 4.0 |
| `it` | イタリア語 | Morph-it!、Wiktionary、FrequencyWords | CC BY-SA 2.0 / LGPL、CC BY-SA 4.0 |
| `non` | 古ノルド語 | Wiktionary（規則で作った形を含む）、Zoëga の辞書（1910） | CC BY-SA 4.0、パブリックドメイン（電子化版は MIT） |
| `sa` | サンスクリット語 | vidyut-prakriya で作った全語形（Dhātupāṭha を含む）、Wiktionary | MIT、CC BY-SA 4.0 |
| `hbo` | 聖書ヘブライ語 | STEPBible-Data の TAHOT（ヘブライ語聖書の全語の形態の印と訳）と TBESH（見出し語） | CC BY 4.0 |
| `ar` | 古典アラビア語 | Wiktionary（英語版の変化表・語義、日本語版の語義） | CC BY-SA 4.0 |
| `en` | 英語 | AGID、Open English WordNet、EJDict-hand、UD English EWT、CMUdict | AGID（許諾）、CC BY 4.0、CC0、CC BY-SA 4.0、BSD-2 |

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
