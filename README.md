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
| `la` | ラテン語 | morpheus の stemlib、Whitaker's Words、Lewis & Short、Wiktionary | MPL 2.0、CC BY-SA 4.0、Whitaker's Words（許諾） |
| `grc` | 古典ギリシア語 | morpheus の stemlib、LSJ（Logeion）、Wiktionary、GLAUx の頻度 | MPL 2.0、CC BY-SA 4.0 |
| `el` | 現代ギリシア語 | eellak の形態論辞書（ギリシア語版 Wiktionary から）、Wiktionary、FrequencyWords、Tatoeba | CC BY-SA 3.0、CC BY-SA 4.0、CC BY 2.0 FR |
| `cop` | コプト語 | Comprehensive Coptic Lexicon、Coptic SCRIPTORIUM、UD Coptic、Wiktionary | CC BY-SA 4.0、CC BY 4.0 |
| `uk` | ウクライナ語 | morfologik-ukrainian-lt（brown-uk/dict_uk の ВЕСУМ から作られた LGPL 版）、Wiktionary、FrequencyWords、Tatoeba | LGPL 2.1 以降、CC BY-SA 4.0、CC BY 2.0 FR |
| `ru` | ロシア語 | OpenCorpora、Wiktionary、FrequencyWords、Tatoeba | CC BY-SA 3.0、CC BY-SA 4.0、CC BY 2.0 FR |
| `it` | イタリア語 | Morph-it!、Wiktionary、FrequencyWords、Tatoeba | CC BY-SA 2.0 / LGPL、CC BY-SA 4.0、CC BY 2.0 FR |
| `roa-oit` | 古イタリア語（神曲） | UD_Italian-Old。`it` のパックも要る | CC BY-SA 4.0 |
| `fr` | フランス語 | french-pos-dict、Wiktionary、FrequencyWords、Lexique | CC BY-SA 4.0 |
| `es` | スペイン語 | spanish-pos-dict、Wiktionary、FrequencyWords、Tatoeba | LGPL 2.1、CC BY-SA 4.0、CC BY 2.0 FR |
| `pt` | ポルトガル語 | portuguese-pos-dict、Wiktionary、FrequencyWords、Tatoeba | LGPL 2.1、CC BY-SA 4.0、CC BY 2.0 FR |
| `de` | ドイツ語 | german-pos-dict、Wiktionary、FrequencyWords | CC BY-SA 4.0 |
| `nl` | オランダ語 | dutch-pos-dict、Wiktionary、FrequencyWords | CC BY 3.0 / BSD、CC BY-SA 4.0 |
| `en` | 英語 | AGID、Open English WordNet、EJDict-hand、UD English EWT、CMUdict、Tatoeba | AGID（許諾）、CC BY 4.0、CC0、CC BY-SA 4.0、BSD-2、CC BY 2.0 FR |
| `ang` | 古英語 | Wiktionary（規則で作った形を含む）、Bosworth–Toller、UD Old English | CC BY-SA 4.0、CC BY 4.0 |
| `got` | ゴート語（ウルフィラ訳聖書） | Wiktionary（規則で作った形を含む）、Streitberg 版の聖書の本文（Wikisource） | CC BY-SA 4.0、パブリックドメイン |
| `cu` | 古代教会スラヴ語（9〜11 世紀の写本） | Wiktionary（規則と手で補った形を含む）、Corpus Cyrillo-Methodianum Helsingiense（CCMH）の写本の本文 | CC BY-SA 4.0、CC BY 4.0 |
| `syc` | シリア語（古典シリア語。ペシッタ聖書や教父の著作） | Wiktionary（規則と手で補った形を含む）、Digital Syriac Corpus の本文 | CC BY-SA 4.0、CC BY 4.0 |
| `akk` | アッカド語（翻字・楔形文字・正規形） | Oracc の注釈付き本文 | CC0 |
| `sux` | シュメール語（翻字・楔形文字） | Oracc の注釈付き本文 | CC0 |
| `xcl` | 古典アルメニア語（グラバル。聖書の訳や 5 世紀からの歴史書） | Wiktionary、uniparser-grammar-classical-armenian | CC BY-SA 4.0、MIT |
| `non` | 古ノルド語 | Wiktionary（規則で作った形を含む）、Zoëga の辞書（1910） | CC BY-SA 4.0、パブリックドメイン（電子化版は MIT） |
| `sa` | サンスクリット語 | vidyut-prakriya で作った全語形（Dhātupāṭha を含む）、Wiktionary | MIT、CC BY-SA 4.0 |
| `hbo` | 聖書ヘブライ語 | STEPBible-Data の TAHOT（ヘブライ語聖書の全語の形態の印と訳）と TBESH（見出し語）、Wiktionary | CC BY 4.0、CC BY-SA 4.0 |
| `he` | 現代ヘブライ語 | Wiktionary、UD Hebrew IAHLT、Wikidata | CC BY-SA 4.0、CC0 |
| `ar` | 古典アラビア語 | Wiktionary（英語版の変化表・語義、日本語版の語義） | CC BY-SA 4.0 |
| `arb` | 現代アラビア語 | Wiktionary、UD Arabic PUD、Wikidata | CC BY-SA 4.0、CC0 |
| `fa` | ペルシア語 | Wiktionary、UD Persian | CC BY-SA 4.0 |
| `ko` | 韓国語 | mecab-ko-dic、Wiktionary、FrequencyWords、Tatoeba | Apache 2.0、CC BY-SA 4.0、CC BY 2.0 FR |
| `ja` | 日本語 | UniDic、JMdict、JMnedict、KANJIDIC2、Wiktionary、Tatoeba | BSD-3、CC BY-SA 4.0、CC BY 2.0 FR |
| `ka` | ジョージア語（グルジア語） | Wiktionary（類推で作った形を含む） | CC BY-SA 4.0 |
| `mn` | モンゴル語 | Wiktionary（規則で作った形を含む） | CC BY-SA 4.0 |
| `zh` | 中国語 | CC-CEDICT、jieba、HanLP、Unihan、OpenCC、UD Chinese、Wiktionary | CC BY-SA 4.0、MIT、Apache 2.0、Unicode License v3 |
| `lzh` | 古典中国語（漢文） | 廣韻（tshet-uinh-data）、UD Classical Chinese Kyoto、UD-Kanbun、CC-CEDICT、Unihan、OpenCC、Wiktionary | CC0、CC BY-SA 4.0、MIT、Unicode License v3、Apache 2.0 |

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
