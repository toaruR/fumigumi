---
type: research
owner: ai
---
# 日本語の執筆支援をどう組み立てるか

2026年12月13日に公開資料を確認した。以下の負担や効果は設計上の見立てで、性能の比較結果ではない。

## 配布と読み込み

[Agent Skills 仕様](https://agentskills.io/specification)では、SKILL.md の先頭に YAML で name と description を置く。名前は親ディレクトリと一致させる。最大64文字で、小文字と数字、語間のハイフンを使える。説明は1〜1024文字。本文は500行未満が推奨される。参照先はスキルのルートから相対指定し、本文から直接たどれるようにする。

[skills CLI のコマンド](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)はローカルパスにも対応する。[対応表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)では Cursor のプロジェクト用に共有先 .agents/skills/ を示す。README の手動配置は各製品の文書に合わせた。CLI の導入試験はしていない。

## 既存の手法

- [coji/natural-japanese](https://github.com/coji/natural-japanese) は npx skills add coji/natural-japanese で導入できる。[本体](https://github.com/coji/natural-japanese/blob/main/skills/natural-japanese/SKILL.md)の説明には業務文書、ブログなどの作成と推敲が並ぶ。原文の確度を守り、読者と主題を決め、段落の意味を確認する。[報告書用の資料](https://github.com/coji/natural-japanese/blob/main/skills/natural-japanese/references/doctypes/report.md)では報告の目的によって提言の要否が変わる。[lint.py](https://github.com/coji/natural-japanese/blob/main/skills/natural-japanese/scripts/lint.py) は翻訳調や対比の反復を検出し、前回との差も扱う。[newfacts.py](https://github.com/coji/natural-japanese/blob/main/skills/natural-japanese/scripts/newfacts.py) は原稿との差から追加候補を探す。再点検しやすいが、短文にも実行環境が要る。[ライセンスは MIT](https://github.com/coji/natural-japanese/blob/main/LICENSE)。
- [Anthropic doc-coauthoring](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md) は仕様書や提案書の共同執筆を対象に、背景の聞き取り、節ごとの編集、事情を知らない読者による試読を案内する。暗黙の前提を見つけやすい。短い依頼に全工程を当てると対話が長くなる。
- [blader/humanizer](https://github.com/blader/humanizer/blob/main/SKILL.md) は誇張、機械的なリズム、装飾、読者の取り違えを例で扱う。表現を残す場面も示す。英語の語句をそのまま日本語の判定基準にはできない。

いずれも読者や文脈を考慮する。fumigumi では、情報を省いた場合の損失を、新規執筆の採否と既存原稿の移動・削除の両方に使う。固有の文章、例、コードは転載していない。

## 文章の判断に使う資料

- [文化庁の通知](https://www.bunka.go.jp/koho_hodo_oshirase/hodohappyo/93651301.html)で公用文の手引きの位置付けを確認した。適用範囲を私信や随筆に広げない。
- [日本翻訳連盟のスタイルガイド案内](https://www.jtf.jp/tips/styleguide)を表記統一の参考にした。編集では依頼元の表記を優先する。
- [Google Technical Writing](https://developers.google.com/tech-writing/one/audience) の読者の予備知識に関する説明を、既知の情報を削る判断に使う。
- [WAIC の WCAG 解説](https://waic.jp/translations/WCAG21/Understanding/headings-and-labels.html)を踏まえ、見出しだけで目的の箇所を探せるか確かめる。
