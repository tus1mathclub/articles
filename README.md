# 数研ノート

東京理科大学 神楽坂 Ⅰ部数学研究部の部員が書いた記事（PDF）を置くリポジトリです。
一覧は公式サイトの [数研ノート](https://tus1mathclub.github.io/tus1mathclub/articles.html) に表示されます。

GitHub Pages（`main` ブランチの `/(root)`）で `https://tus1mathclub.github.io/articles/` として公開しています。

## 構成

| パス | 内容 |
|---|---|
| `pdf/` | 記事のPDF |
| `articles.json` | 記事の一覧（公式サイトがこのファイルを読み込んで表示） |
| `index.html` | 公式サイトの数研ノートへの転送 |
| `.nojekyll` | Jekyll を使わずにそのまま公開するための設定 |

## articles.json の形式

```json
[
  {
    "title": "記事のタイトル",
    "author": "著者名",
    "date": "2026-12-01",
    "file": "pdf/ファイル名.pdf",
    "summary": "1〜2文の紹介",
    "tags": ["代数", "群論"]
  }
]
```

`summary` と `tags` は省略できます。タグは数研ノートのページで絞り込みに使われるので、表記をそろえてください（例：「解析」と「解析学」を混在させない）。一覧は `date` の新しい順に表示されます。
