# Waseda Forum — サイト運用・AIエージェント引き継ぎ

このリポジトリは、Waseda Forum の現在のサイトファイルと、2026-10-08時点で共有された運用状態を次の担当者へ引き継ぐためのものです。対象サイトは <https://waseda-forum.com/> です。このリポジトリには認証情報を保存していません。

## 重要な安全事項

- **パスワード、カード情報、CVC、2段階認証コード、API/OAuthトークン、Cookie、秘密鍵、認証情報の書き出しは、このリポジトリに保存しないでください。** `.env`、ブラウザプロファイル、タスクログ、無関係な個人データも追加しないでください。
- Cueの別エージェントがCloudflare、Google Workspaceなどにアクセスする必要がある場合は、Cueの安全な認証フォームまたはブラウザ認証を使ってください。認証情報をREADME、チャット、ソースコード、コミットに貼らないでください。GitHubへのアクセスも、認証済みのGitHub連携またはユーザー承認済みの安全な認証経路を使ってください。
- この引き継ぎを作成した作業では、公開サイト、DNS、Cloudflareアカウント、請求、Workspaceに変更を加えていません。READMEの記述は作成時点のスナップショットであり、変更作業の直前に実際の管理画面で状態を再確認してください。
- Cloudflareの認証済みダッシュボードで確認されたアカウント表示名は **Carnation Notify** です。接続済みAPIアカウントが異なる場合があるため、将来Cloudflareで変更する際は、対象ドメインとアカウントの一致を必ず確認してください。表示名だけを根拠にDNSやサイトを変更しないでください。
- ドメイン登録者情報（ユーザーが提示し、登録に使用した連絡先。ユーザーの明示的な依頼によりこのPrivateリポジトリに記載）: 法的氏名 `Tomoto Masuda`（名 `Tomoto`、姓 `Masuda`）、登録メール `tomoto@toki.waseda.jp`、電話 `+447858906893`、国 `United Kingdom`、住所 `Flat4, 12 St Michael's Place, Brighton, East Sussex, BN1 3FT`。公開リポジトリやログに転記しないでください。

## リポジトリの構成

```text
.
├── README.md                         # この引き継ぎ説明
├── .gitignore                        # 認証・ローカル作業データの除外
├── index.html                        # 現行サイトのルートHTML
├── assets/
│   └── waseda-campus.webp            # サイト画像の元ファイル
├── public/
│   ├── index.html                    # index.html と同一だったコピー
│   └── assets/
│       └── waseda-campus.webp        # assets/ と同一だったコピー
├── wrangler.jsonc                    # Cloudflare Worker / Static Assets 設定
└── docs/
    └── waseda-forum-homepage.png     # 最新確認済みホームページのスクリーンショット
```

`index.html` は `wrangler.jsonc` の `assets.directory` が `.` であることから、現行構成のルートに置かれたサイトHTMLです。作成時点では `public/index.html` はルートHTMLと同一、画像の2コピーも同一でした。どちらを今後の正本にするかを決め、コピーを残す場合は変更時に同期してください。

### デプロイ前に確認する点

HTMLは画像を `/waseda-campus.webp` から読み込みますが、リポジトリの元画像は `assets/waseda-campus.webp`（および `public/assets/`）にあり、ルート直下にはありません。一方、確認時点の公開URL `https://waseda-forum.com/waseda-campus.webp` はHTTP 200でした。公開環境の配信状態とローカルファイル配置に差があるため、今後デプロイする前にビルド／配信設定とドライランを調べ、同じ画像URLが保たれることを確認してください。現行公開サイトの確認では `/assets/waseda-campus.webp` は404でした。

サイトのブランド表記と「Not affiliated with Waseda University.（早稲田大学とは提携していません）」という非提携説明は維持してください。現行の問い合わせ先は `admin@waseda-forum.com` です。

## ドメイン・Cloudflare・サイトの状態

- サイト: <https://waseda-forum.com/>
- レジストラ: Cloudflare
- 登録更新: 自動更新オフ
- ドメイン有効期限: 2027-10-07
- Cloudflare Worker名: `waseda-forum`
- Cloudflareアカウント表示名: `Carnation Notify`（将来の変更前にアカウント一致を再確認）
- 公開DNSで2026-10-08に確認したネームサーバー: `hunts.ns.cloudflare.com`、`karina.ns.cloudflare.com`。
- 公開DNSで2026-10-08に確認したGmail用MX: 優先度 `1`、宛先 `smtp.google.com.`。Googleドメイン確認用TXTも公開DNSで確認しましたが、検証用トークンの値はこのリポジトリに保存していません。DNSの正確な状態は変更前にCloudflareの対象アカウントで確認してください。
- 公開サイトのトップページと `/waseda-campus.webp` が確認時点でHTTP 200、`/assets/waseda-campus.webp` はHTTP 404でした。これは読み取り確認のみで、サイト設定やDNSは変更していません。

## Gmail・Google Workspaceの状態

- ドメイン `waseda-forum.com` はGoogle Workspaceで確認済みで、Gmailは有効化済みとの引き継ぎ情報です。
- 唯一のWorkspaceユーザー／主アカウント: `admin@waseda-forum.com`
- 無料の別名（alias）: `tomoto@waseda-forum.com`
- 旧連絡先 `tomoto@toki.waseda.jp` はサイト連絡先として使用しません。
- 受信メールの実着テストは、ユーザーの希望により実施していません。受信が実証済みとは扱わず、必要な場合はユーザーに確認のうえでテストしてください。
- 引き継ぎ情報上のプランは Business Starter Flexible、1ユーザー、英国請求、14日間の試用期間です。試用終了後は解約しない場合、1ユーザーあたり月額 £7 と税金がかかる予定です。試用の開始日や残日数は記録されていないため、請求や契約に関する対応前に管理画面で現在の条件・残日数を確認してください。
- 任意のスマート機能はオフです。

## Cueでの引き継ぎ手順

1. GitHub連携でこのPrivateリポジトリを開き、最初にこのREADMEを読んでください。新しい作業用コピーを使い、ブランチ、差分、未コミット変更を確認します。
2. 変更対象と影響範囲を明確にし、サイト内容の編集とCloudflareへの公開を分けてください。まずローカルプレビューとテストを行います。上記の画像URLとローカル配置の差を特に確認してください。
3. 公開、DNS変更、Workspace変更、アカウント・請求設定変更の前に、実際の管理画面でアカウント、ドメイン、現状を再確認してください。依頼範囲を超える変更や、重要で取り消しにくい操作はユーザーに確認してください。この引き継ぎ作成自体ではライブ変更をしていません。
4. アカウントログインが必要ならCueの安全な認証フォームまたはユーザーのブラウザ認証を利用します。秘密情報をGitHub、README、コミット、チャットに保存しないでください。秘密情報が必要な作業では、既存のアカウント権限だけで無理に進めないでください。
5. 作業後は差分とステージ内容を確認し、秘密情報や`.wrangler/`などのローカル作業データが含まれないことを確認してからコミットします。公開デプロイはリポジトリへのプッシュとは別の操作として扱ってください。

## GitHub

この作業時に利用できたGitHubアカウント名は `tomoto0` です。対象リポジトリはこのアカウント配下の `waseda-forum` で、Privateとして運用します。GitHubのログイン状態や権限は将来変わる可能性があるため、アクセスできない場合は認証情報を書き込まず、CueのGitHub連携を確認してください。
