# See here for image contents: https://github.com/microsoft/vscode-dev-containers/tree/v0.245.0/containers/ubuntu/.devcontainer/base.Dockerfile

# [Choice] Ubuntu version (use ubuntu-22.04 or ubuntu-18.04 on local arm64/Apple Silicon): ubuntu-22.04, ubuntu-20.04, ubuntu-18.04
ARG VARIANT="jammy"
FROM mcr.microsoft.com/vscode/devcontainers/base:0-${VARIANT}

# Hugo と Dart Sass（テーマの SCSS 変換に必要）を入れる
# バージョンは .github/workflows/hugo.yml と揃える
ARG HUGO_VERSION=0.172.2
ARG DART_SASS_VERSION=1.109.0
RUN wget -qO /tmp/hugo.deb "https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb" \
    && dpkg -i /tmp/hugo.deb \
    && rm /tmp/hugo.deb \
    && wget -qO- "https://github.com/sass/dart-sass/releases/download/${DART_SASS_VERSION}/dart-sass-${DART_SASS_VERSION}-linux-x64.tar.gz" \
    | tar -xz -C /usr/local/lib \
    && ln -s /usr/local/lib/dart-sass/sass /usr/local/bin/sass
