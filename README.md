# NITMic 公式 Web サイト

![Deploy Website](https://github.com/nitmic/nitmic.club.nitech.ac.jp/actions/workflows/deploy.yml/badge.svg)

URL：https://nitmic.club.nitech.ac.jp/

GitHub Pages：https://nitmic.github.io/nitmic.club.nitech.ac.jp/

## Overview

- **名古屋工業大学コンピュータ俱楽部 NITMic** の公式 Web サイト開発リポジトリです
- 静的サイトジェネレーター [Hugo](https://github.com/gohugoio/hugo) を利用しています
  - 使用テーマ：[Mainroad](https://github.com/Vimux/Mainroad)
- ホスティングは課外活動用ウェブサイトホスティングサービスを利用しています
  - 詳細：[国立大学法人名古屋工業大学 情報基盤センター](https://www.cc.nitech.ac.jp/service/students/web-hosting-club.html)（学内のみからアクセス）

## Usage

詳細な使い方は[このリポジトリのWiki](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki)を参照してください。

### このリポジトリをローカルに clone する

下記のコマンドを実行することでこのリポジトリをローカルに clone することができます：

```
$ git clone git@github.com:nitmic/nitmic.club.nitech.ac.jp.git
```

または GitHub Desktop や Visual Studio Code の機能を利用してください。

### 記事の追加方法
[Wiki](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki) にある【記事の書き方】のとおりに、記事本文と画像を用意します。

基本的にはMarkdown記法による執筆が望ましいです。VSCodeのDev Container拡張機能を使うと、記事の見た目のプレビューをしながら執筆できます。

もちろん他の方法でコンテンツを用意してホームページ担当者にデータを投げてもよいです。

現在は、issue を立てて PR の merge によって issue を閉じる、という流れで記事を追加しています。また、メタ情報や画像の記述など、純 Markdown ではない記法に関してもWikiに記述があります。このあたりの情報が[【記事の書き方】MarkdownとGitでラクに](https://github.com/nitmic/nitmic.club.nitech.ac.jp/wiki/記事の書き方_mdとGitでラクに#記事データの作成方法) にあるので、必ず読んでください。

画像はwebp形式を推奨しています。[Squoosh](https://squoosh.app/) 等で変換してください。

## Deploy

### ホスティングサービス

NITMic 公式サイトは、大学の提供する [課外活動用ウェブサイトホスティングサービス](https://www.cc.nitech.ac.jp/service/students/web-hosting-club.html) を利用してホスティングされています。
くわしくは NITMic の Cosense（旧 Scrapbox）を参照してください。

### 自動デプロイの設定

`main` の更新時、Deploy Website ワークフローは GitHub-hosted runner で、独自ドメインと GitHub Pages 向けにそれぞれの公開 URL を使って Hugo をビルドします。
独自ドメイン向けの `public.zip` は Tailcat 経由の SSH でホスティングサーバーに送り、一時ディレクトリに展開してから `rsync` で `~/public/` に反映します。
公開後はディスク使用量を確認し、2 GiB 以上で警告し、3 GiB 以上で容量チェックを失敗扱いにします。
GitHub Pages には専用の成果物を公開します。

### Tailcat 受信側のセットアップ

1. ホスティングサーバーの `~/.local/bin/tailcat` に Tailcat v0.8.0 を配置します。
2. CI 専用の SSH 鍵ペアを作り、公開鍵をサーバーの `~/.ssh/nitmic-deploy.pub` に保存します。`"$HOME/.local/bin/tailcat" genkey --key=nitmic-deploy --fixed-region` で接続アドレスとリレー地域を固定します。
3. サーバーの `crontab -e` に次の行を追加します。Tailcat が稼働中は `flock` が二重起動を防ぎ、再起動や停止後は次の 15 分間隔の実行で起動します。

   ```cron
   */15 * * * * /usr/bin/flock -n "$HOME/.ssh/nitmic-tailcat.lock" "$HOME/.local/bin/tailcat" serve --key=nitmic-deploy --ssh-authorized-keys="$HOME/.ssh/nitmic-deploy.pub" ssh >/dev/null 2>&1
   ```

4. GitHub の `production` 環境に `TAILCAT_ADDRESS`（固定アドレス）、`TAILCAT_SSH_KEY`（CI 専用秘密鍵）、`TAILCAT_SSH_HOST_KEY`（Tailcat の SSH ホスト公開鍵を `ssh-ed25519 BASE64` 形式で）を登録します。ホスト公開鍵はホスティングサーバー側で確認したものを使います。CI 専用鍵には NITMic ユーザー権限でコマンドを実行できる権限があるため、`main` を保護し、`production` 環境のデプロイ元を `main` に制限します。
