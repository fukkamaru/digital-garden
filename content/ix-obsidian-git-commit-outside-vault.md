---
title: Obsidian GitでVault外のファイルをコミットできない
aliases:
  - Obsidian GitでVault外のファイルをコミットできない
type:
created: 2026-12-14T21:47:28+09:00
updated: 2026-12-14T21:50
id: 20261214-214728
permalink:
draft: false
tags:
  - ai-generated
---

2026-12-14

- Quartzの `custom.scss` を編集したところ、Obsidian GitでCommit & Pushができなくなった。
    - エラー：`Path "../quartz/styles/custom.scss" is outside the vault.`
    - 続けて `No commits to push` と表示された。
- 原因
    - Obsidian Gitの既知の不具合。
    - Vault外にある同一Gitリポジトリ内のファイルを正常に処理できなかった。
- 解決方法
    - Obsidian Gitをアップデートする。
    - アップデート後、正常に動作することを確認した。
- ディレクトリ構成やGitの運用方法を変更する必要はなかった。

参考：[Obsidian Git - Issue #1241](https://github.com/Vinzent03/obsidian-git/issues/1241?utm_source=chatgpt.com)