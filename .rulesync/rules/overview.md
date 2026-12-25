---
root: true
targets: ["*"]
description: "Personal Claude Code marketplace overview"
globs: ["**/*"]
---

# seo-marketplace

自分用の Claude Code ローカルマーケットプレイス。

`CLAUDE.md`、`AGENTS.md`、各ツール用の rules は `.rulesync/` から `npx --yes rulesync@55.0.0 generate` で作る。直すときは `.rulesync/` を編集してから生成する。生成物は直接編集しない。

同梱プラグインと入れ方は [README.md](README.md) を見る。
