# アプリ サポートサイト

App Store に登録する「サポートURL」「プライバシーポリシーURL」と、アプリ内のリンク先になるページです。
GitHub Pages で無料公開する前提の、HTML だけの静的サイトです。

```
support-site/
├── index.html          … 開発者トップ（アプリ一覧）
├── style.css           … 共通デザイン（ダークモード対応）
└── quicktimer/         … サクッとタイマー：ワンタップ・マルチタイマー
    ├── index.html      … サポート（App Store の「サポートURL」）
    ├── privacy.html    … プライバシーポリシー（App Store の「プライバシーポリシーURL」）
    ├── terms.html      … 利用規約
    └── icon.png
```

## GitHub Pages で公開する手順

1. GitHub で **Public** のリポジトリを新規作成（例：`app-support`）
   ※ 無料プランの GitHub Pages は Public リポジトリのみ。アプリのソースコード用 private リポジトリとは分けてください
2. このフォルダの中身をすべてアップロード（Web 画面の「Add file → Upload files」でドラッグ＆ドロップで可）
3. リポジトリの **Settings → Pages** で
   - Source：`Deploy from a branch`
   - Branch：`main` / `/(root)` → Save
4. 数分後に `https://<GitHubのユーザー名>.github.io/app-support/` で公開されます

公開後の URL：
- サポート：`https://<ユーザー名>.github.io/app-support/quicktimer/`
- プライバシー：`https://<ユーザー名>.github.io/app-support/quicktimer/privacy.html`
- 利用規約：`https://<ユーザー名>.github.io/app-support/quicktimer/terms.html`

## アプリ側の設定
`QuickTimer/QuickTimer/App/SupportLinks.swift` の `baseURL` を、公開した URL（`https://<ユーザー名>.github.io/app-support`）に書き換えてください。

## 新しいアプリを追加するとき
1. `quicktimer/` フォルダをコピーしてアプリ用の名前に変更
2. アプリ名・FAQ・プライバシーポリシーの「取得する情報」「広告」部分をそのアプリに合わせて修正
3. トップの `index.html` の一覧に追加

## 注意
- プライバシーポリシーと利用規約は、アプリの現状（端末内保存、Apple Watch 同期、AdMob 広告、ATT、HealthKit 不使用）に合わせたひな形です。法的な確認が必要な場合は専門家に相談してください。
- 広告 SDK を変更・追加したり、データを外部に送る機能を足したりしたときは、プライバシーポリシーと App Store Connect の「App のプライバシー」も更新してください。
