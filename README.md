# Requirement

- Hugo v0.172.2
- Dart Sass（テーマ hermit-v2 の SCSS 変換に必要）

  https://gohugo.io/getting-started/installing/

  devcontainer を使う場合は、どちらもコンテナ内に入っています。

# Building a Development Server

1. Clone this repository with `--recursive` option.
   ```
   git clone --recursive https://github.com/mijinko17/hoge.git
   ```
1. Run the following command.
   ```
   hugo server
   ```
   下書き（`draft: true`）も表示するには `hugo server -D` を使います。

# Writing a Post

記事は 1 記事 1 ディレクトリ（Hugo のページバンドル）で書きます。

```
hugo new posts/<記事名>/index.md
```

`<記事名>` がそのまま URL（`/posts/<記事名>/`）になります。
画像など記事で使うファイルは同じディレクトリに置き、相対パスで参照します。

```
content/posts/<記事名>/
├── index.md
└── graph.png      # 本文では ![説明](graph.png)
```

# Deploy

`main` に push すると、GitHub Actions（`.github/workflows/hugo.yml`）がサイトをビルドして GitHub Pages に公開します。
ビルド結果（`public/`）はコミットしません。
