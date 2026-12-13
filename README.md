# fumigumi（文組み）

書く前に、何を書くべきかを考える。  
Think before writing. Write with intent.

fumigumi は、日本語の文章を設計し、執筆・編集・評価するための Agent Skill です。読者が何を知りたいかを考え、どの情報を残すか、何を省くか、どの順で伝えるかを決めます。

## 一文に縮めるとき、何を残すか

たとえば、Codex で次のように頼みます。

> $fumigumi 予約者向けのお知らせを一文で書いてください。明日の午前中は工事で第2会議室が使えません。工事は先月の会議で決まりました。

**出力例**

> 明日の午前中は、工事のため第2会議室を使えません。

「午前中」を削ると、午後の予約者まで予定を変えてしまうかもしれません。工事を決めた時期は、予約を変更するかどうかに影響しないので省きました。

長い原稿でも、段落や章を外したときに読者が何を失うかを考えます。たとえば調査報告書なら結論の適用範囲を、エッセイなら書き手があえて繰り返した言葉の響きを大切にします。

## このリポジトリで開発版を試す

Codex でこのリポジトリを開き、次の依頼を試してください。[AGENTS.md](AGENTS.md) では、日本語文書の作成・編集・レビューに[開発中のスキル](skills/fumigumi/SKILL.md)を使うよう指定しています。

> README を初めて読む人の立場で、導入時に迷う箇所を指摘してください。ファイルは変更しないでください。

スキル一覧に `fumigumi` があれば、依頼の先頭に `$fumigumi` を付けて明示的に呼び出せます。一覧にない場合も、依頼に「`skills/fumigumi/SKILL.md` を読んで使ってください」と添えれば、リポジトリ内の最新版を指定できます。

## 別のプロジェクトに導入する

このリポジトリの [skills/fumigumi](skills/fumigumi) をフォルダーごとコピーします。たとえば Codex なら、導入先のプロジェクトに `.agents/skills/` を作り、その中に `fumigumi` を置きます。既に同名のスキルがある場合は、内容を比較してから更新してください。

| エージェントと公式資料 | コピー後のファイル |
|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | .agents/skills/fumigumi/SKILL.md |
| [Claude Code](https://code.claude.com/docs/en/skills) | .claude/skills/fumigumi/SKILL.md |
| [Cursor](https://cursor.com/docs/context/skills) | .cursor/skills/fumigumi/SKILL.md |
| [Grok Build](https://docs.grok.com/build/features/skills-plugins-marketplaces) | .grok/skills/fumigumi/SKILL.md |

[skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) を使う場合は、導入先で次のパスを手元のものに置き換えて実行します。

```sh
npx skills add ./path/to/fumigumi/skills/fumigumi
```

導入後は、`SKILL.md` と同じ階層に `references/` があることを確認してください。スキルは Markdown だけで構成され、追加の API やスクリプトは使いません。

このリポジトリでは、Codex が開発版をスキルとして認識することを確認しました。別プロジェクトへの導入、CLI でのインストール、ほかのエージェントでの動作は未検証です。

## 原稿を添えて頼む

| 目的 | 依頼の例 |
|---|---|
| 構成を見直す | 部長が予算を承認できるように、提案書の順序を組み替えてください。 |
| 根拠を点検する | 調査結果からは言い切れない箇所を、理由と一緒に示してください。本文はそのままにしてください。 |
| 一部だけ直す | 第2節だけ短くしてください。要約や表と食い違う箇所があれば、別に知らせてください。 |
| 語り口を保つ | ぼくの口調を残して、ブログの冒頭で話が分かりにくいところだけ直してください。 |

同じ原稿でも、[貼り紙に短縮する場合と、根拠の不足を指摘する場合](examples/usage.md)で出力が変わります。

## 設計と評価

[設計](docs/spec/specification.md) · [調査記録](docs/research/2026-12-13-writing-skills.md) · [評価方法](evals/README.md) · [試行結果](evals/results.md)

## ライセンス

[MIT License](LICENSE)
