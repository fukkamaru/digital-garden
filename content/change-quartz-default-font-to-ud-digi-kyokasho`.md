---
title: Quartzの基本フォントをUDデジタル教科書体に変更する
aliases:
  - Quartzの基本フォントをUDデジタル教科書体に変更する
type: permanent
created: 2026-12-14T21:29:17+09:00
updated: 2026-12-14T21:31
id: 20261214-212917
permalink:
draft: false
tags:
  - ai-generated
---

2026-12-14

- Quartzの基本フォントを変更するには、CSS変数を上書きする。
    - 編集ファイル：`quartz/styles/custom.scss`
    - `--bodyFont`：本文
    - `--headerFont`：見出し
    - `--titleFont`：サイトタイトル
    - `--codeFont`：コードブロック（今回は変更しない）
- UDデジタル教科書体 NPを使用する場合は、以下を追記する。

```
/* 基本フォントの変更 */
body {
  --bodyFont: "UD デジタル 教科書体 NP",
              "UD Digi Kyokasho NP",
              "UD デジタル 教科書体 NP-R",
              "UD Digi Kyokasho NP-R",
              sans-serif;

  --headerFont: var(--bodyFont);
  --titleFont: var(--bodyFont);
}
```

- 複数のフォント名を指定する理由
    - Windows 11の24H2からフォント名が変更されたため。
    - 指定したフォントが存在しない場合は、次の候補が使用される。
- ローカル環境で表示を確認する。

```
npx quartz build --serve
```

- 注意点

- 閲覧者の端末にインストールされているフォントを利用するため、端末によって表示が異なる。
- Windows付属のフォントは、別途許諾を得ずにWebフォントとして配信することはできない。
- 端末間で書体を統一したい場合は、Webフォントの利用を検討する。

## 参考資料

- [Quartz - theme.ts](https://github.com/jackyzha0/quartz/blob/v4/quartz/util/theme.ts?utm_source=chatgpt.com)
- [Microsoft - UD Digi Kyokasho font family](https://learn.microsoft.com/ja-jp/typography/font-list/ud-digi-kyokasho?utm_source=chatgpt.com)
- [Microsoft - Windowsフォントの再配布について](https://learn.microsoft.com/en-us/typography/fonts/font-faq?utm_source=chatgpt.com)
- [モリサワ - フォントラインナップ](https://www.morisawa.co.jp/products/fonts/ud-public/lineup/?utm_source=chatgpt.com)