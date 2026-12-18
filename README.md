# dai/.copilot

GitHub Copilot のクラウドセッション向け personal dotfiles リポジトリです。

リポジトリルートの `.copilot/` を GitHub の Copilot クラウド設定で dotfiles として選択すると、クラウドサンドボックスのホームにコピーされ、個人の instructions・skills・agents が利用できます。

## 構成

```text
.copilot/
  copilot-instructions.md
  skills/
    <skill-name>/
      SKILL.md
  agents/
    <agent-name>.agent.md
```

- `copilot-instructions.md`: 複数リポジトリに適用する汎用の個人指示
- `skills/`: 個人スキル。各スキルは `SKILL.md` を持つディレクトリに置く
- `agents/`: 個人用カスタムエージェント。`<agent-name>.agent.md` 形式で置く

o-sumo 固有のルールは o-sumo 側の `.github/copilot-instructions.md` と `AGENTS.md` に置き、このリポジトリには入れません。

## スキルの追加

```text
.copilot/skills/<skill-name>/SKILL.md
```

```markdown
---
name: <skill-name>
description: いつ使うスキルかを具体的に書く
---

# 手順

1. ...
```

## エージェントの追加

```text
.copilot/agents/<agent-name>.agent.md
```

```markdown
---
description: どんな作業を任せるエージェントかを書く
---

あなたは...
```

## クラウドセッションでの有効化

1. GitHub の [Copilot クラウド設定](https://github.com/settings/copilot/coding_agent) を開く。
2. Dotfiles リポジトリとして `dai/.copilot` を選択する。
3. クラウドサンドボックスを新規作成するか、既存セッションを再開する。
4. [Customize の Installed](https://github.com/copilot/customize?tab=installed) で同期されたスキル・エージェントを確認する。

補足:

- dotfiles の選択は GitHub Codespaces の設定と共有されます。
- Copilot はリポジトリ全体をサンドボックスのホームにコピーします。`install.sh` などのインストールスクリプトは実行しません。
- 変更は次にクラウドサンドボックスを作成または再開したときに反映されます。
- GitHub Actions で実行されるセッションには適用されません。

## セキュリティ

このリポジトリは public です。secrets、tokens、`.env`、`.dev.vars`、設定ファイル、ログ、セッションデータ、シンボリックリンクをコミットしないでください。追加してよいのは `copilot-instructions.md` と `skills/`、`agents/` 配下の通常ファイルだけです。

## o-sumo との同期

o-sumo リポジトリの `.copilot/` は、このリポジトリの `.copilot/` を同期したコピーです。正本を更新したら、o-sumo のローカルクローンで次を実行します。

```bash
npm run copilot:sync -- --source <このリポジトリのローカルクローン>
npm run copilot:check -- --source <このリポジトリのローカルクローン>
```

詳細は o-sumo の `docs/copilot-dotfiles.md` を参照してください。
