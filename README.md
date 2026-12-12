# Requirement

- hugo (extended, v0.92.2)

  https://gohugo.io/getting-started/installing/

  devcontainer を使う場合はコンテナ内に入っています。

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

# Deploy

`master` に push すると、GitHub Actions（`.github/workflows/hugo.yml`）がサイトをビルドして GitHub Pages に公開します。
ビルド結果（`public/`）はコミットしません。
