# 開発方針＆開発環境ルール(open-gitea)

作業ドライブは`F:\runo`。この節は[`open-raid-z`](https://github.com/aon-co-jp/open-raid-z)の
`CLAUDE.md`を正本とし、各プロジェクトへコピーして同期する方針に準じる。
GitHubリポジトリ: [aon-co-jp/RGit](https://github.com/aon-co-jp/RGit)。

> ⚠️ **正直な開示(最重要、2026-07-22更新)**: git smart HTTPプロトコル
> によるclone/push/fetch、OTPログイン(管理者+登録アカウント)、
> リポジトリ単位のアクセス制御(private/public/group/アカウント個別、
> 閲覧・ダウンロード・push個別許可)、自己申請フロー、**Wiki**
> (`<name>.wiki.git`という兄弟bareリポジトリ、閲覧はWeb UI、編集は
> `git clone`/`git push`)まで実装済み。Gitea/GitBucketが持つ
> Issue・Pull Request・Webhookはまだ無い。`README.md`参照。
>
> **外部バックアップ同期スクリプトの組み込み状況(2026-07-22更新)**:
> 以前このCLAUDE.mdで繰り返し「保留中」としていた項目は、
> [aon-co-jp/RS-Sync](https://github.com/aon-co-jp/RS-Sync)(`F:\runo\rs-sync`)
> というプロジェクトとして着手済み。RS-SyncはRGitを「プロバイダ」の
> 1つとして実装しており(`GET /api/repos`でのリポジトリ一覧取得、
> `PUT /repos/:name`でのリポジトリ作成、標準git smart-HTTPでの
> clone/push)、GitHub⇄RGit間の一方向バックアップ同期・双方向同期を
> スケジュール実行できる汎用Webアプリとして`https://runo.tokyo/rs-sync`
> で稼働中。ただしRGitプロバイダ自体は実機(本番RGitインスタンス)に
> 対しては未検証(GitHubプロバイダのみ実機検証済み、RGit向けAPI呼び出しは
> ローカルのfilesystemプロバイダでのテストのみ)——RGit側にAPIキー認証等の
> 変更が今後入る場合は、RS-Sync側の`RGitProvider`(`rs-sync`リポジトリ
> `src/provider.rs`)の追従が必要になる点に留意。既存の`/root/sync-repos.sh`
> (cron)は当面併存させる方針で、RGitの`git http-backend`実装自体への
> 変更は今回行っていない。

## このプロジェクトの役割

Gitea(Go製)のRust版を目指す、自己ホスト型Git forge。GitHub上の
`aon-co-jp`組織の全リポジトリをバックアップ目的で自己ホスト環境へ
ミラーする用途を最初の実用シナリオとする(GitBucket/Gitea導入の代替)。

## 技術スタック

`aruaru-llm`・`e-gov.info`と同じ方針: `poem`クレートを直接利用する
単純なHTTPサービス。DB非依存(Gitリポジトリ自体がデータストア)。

## 実装方式

Gitプロトコル自体を再実装せず、`git http-backend`(gitに標準同梱される
CGIプログラム)をサブプロセスとして起動し、HTTPリクエストをCGI環境変数
(`PATH_INFO`/`QUERY_STRING`/`REQUEST_METHOD`/`CONTENT_TYPE`)へ変換して
橋渡しする(`src/main.rs`の`git_http_backend`関数)。認証は未実装
(`REMOTE_USER`は固定値"open-gitea")。

## HANDOFF

- **2026-08-01 電源/機能プロファイル(チェックボックス+ボタン)を追加+
  実バグ発見・修正: コミット済み`static/`バンドルが2026-07-27の
  `RGit`→`open-gitea`リネーム以降ずっと再生成されていなかった**:
  1. **電源プロファイルUI**: `open-raid-z/CLAUDE.md`のエコシステム標準
     方針への対応。ユーザー指示で「省メモリ・常時電源接続などは
     チェックボックスとボタンに」という形式指定を受け、
     `open-easy-web`の`PowerProfileFlags`(省電力/省メモリ/常時電源接続を
     独立チェックボックスとして組み合わせ可能、「通常」は3つとも未
     チェック)と同じ設計をチェックボックスUIとして移植。「省機能表示に
     切替」「全機能を復元」はボタンのまま(open-redmine先行実装と
     同じ、UIの見せ方が異なるだけでチェックボックス化していない)。
     **正直な開示**: このアプリにもバックグラウンドポーリングループが
     無いため、実際に効果があるのは1軸のみ——省電力または省メモリの
     いずれかが有効ならリポジトリ選択時のWikiページ一覧自動取得を止め、
     常時電源接続が有効ならその抑制を上書きして常に自動取得する
     (`open-easy-web`の「常時電源接続がバッテリー節約軸を上書きする」
     という合成ルールと同じ考え方)。省電力チェックボックス自体は今は
     単独では効果を持たないが(省メモリと同じ抑制軸に相乗り)、将来
     ポーリング処理を追加する際にすぐ使えるようUI規約として先行して
     用意した。
  2. **実バグ発見・修正**: `git ls-files static/`で確認したところ、
     コミット済みの`wasm-bindgen`生成物が`static/rgit_web.js`
     (2026-07-27のリネーム前の名前)のままで、`index.html`が実際に
     importする`open_gitea_web.js`は**リポジトリに一度も追加されて
     いなかった**——`grep -c wiki static/rgit_web.js`が0件だったことから、
     このコミット済みバンドルはWiki機能実装(2026-07-22)より前の、
     半年近く古いビルドだったと判明。本番がこれまで動いていたのは、
     VPS上でローカルに再ビルドした(未コミットの)`open_gitea_web.*`が
     残っていたためと推測される(正直な開示: このセッションでは
     VPS側の実際の状態は未確認)。`git rm`で`rgit_web.*`一式を削除し、
     新規ビルドした`open_gitea_web.js`/`open_gitea_web_bg.wasm`を
     コミットして解消。
  3. **検証**: `cargo test`(サーバー本体)31件+RPoem互換試用1件、
     全green(回帰無し)。`cargo build --target wasm32-unknown-unknown
     --release`警告0件。**ローカルで実際にブラウザ操作で確認**
     (静的ファイルを`python -m http.server`で配信、バックエンド無しで
     チェックボックス/ボタンの純粋なDOM挙動を検証): (a) 「省メモリ」
     チェック→ステータス文言が「有効: 省メモリ」に変化・
     `localStorage`へ`1`永続化、(b) 追加で「常時電源接続」をチェック→
     「有効: 省メモリ + 常時電源接続」に更新、(c) 「省機能表示に切替」→
     `#wiki-panel`/`#intro`の`getComputedStyle().display`が実際に`none`
     になることを確認、(d) 「全機能を復元」→全チェックボックスが
     未チェックに戻り、ステータスが「通常モード」、Wikiパネルが
     `block`に戻ることを確認。
  - 次にすべきこと: 省電力チェックボックスに独立した実効果を持たせる
    かどうかの検討(現状は省メモリと同じ抑制軸を共有)。

- **2026-08-01(続き) 本番デプロイ完了・実害の確認**: VPS
  (`/root/open-gitea`)は`git pull`で`cb8fdc9`(2026-07-27時点)から
  大幅に遅れていたことが判明——上記の`static/rgit_web.*`問題に加え、
  `src/issues.rs`(labels/assignee/milestone)・`src/releases.rs`
  (gitタグ一覧)・`main.rs`の関連ルーティングも未反映のままだった。
  `git pull`→`cargo build --release`→`systemctl restart open-gitea`で
  反映。**実害を確認**: 修正前は`curl https://easy-web.tokyo/
  open-gitea/ui/open_gitea_web.js`が実際に`404`(本番ユーザーが
  2026-07-28以降ずっと壊れたUIを見ていたことを実証)、修正後は`200`。
  `curl https://easy-web.tokyo/open-gitea/ui/`のHTML本文に
  `profile-power-save`/`profile-memory-saver`/`profile-always-on`が
  実際に含まれることを確認。**正直な開示**: `runo.tokyo/open-gitea/ui/`は
  今回`404`のまま(このドメイン側のテナント登録自体が現状無い可能性、
  本番の主系統は`easy-web.tokyo`に統一されている——他リポジトリの
  HANDOFFでも同様の傾向、次回確認事項として記録するに留め、今回は
  深追いしていない)。

- **2026-07-22(続き) RPoemのpoem互換ファサード(`open-runo-poem-compat`)を
  試用(トライアル、本番コードは未変更)**: ユーザー指示「RS-Git等の
  実プロジェクトでの試用もまだ。試用して」に対応。
  1. `Cargo.toml`の`[dev-dependencies]`に`open-runo-poem-compat`
     (`../RPoem/crates/open-runo-poem-compat`、パス依存)・
     `open-runo-poem-compat-macro`を追加。
  2. `tests/poem_compat_trial.rs`新規: RS-Gitが実際に使っている
     依存(`open-runo-poem-compat`・`rust-json`のfullモジュール)を
     組み合わせ、Issue一覧・作成相当の最小ロジックをその場で構築し、
     実TCP経由(モック無し)で動作することを確認する統合テスト。
     **正直な開示**: RS-Gitに`[lib]`ターゲットが無く`src/issues.rs`等の
     既存モジュールをテストから直接importできないため、本番ハンドラ
     そのものの移植ではなく、同じ依存クレートの組み合わせでの実証に
     留まる。本番`main.rs`のpoem実装をRPoemへ実際に置き換える判断・
     作業はまだ行っていない。
  3. **検証**: `cargo test --release`で既存26件+新規試用1件、
     **27件全green**(既存機能への影響皆無)。RPoem側のビルド時間は
     ワークスペース全体を巻き込むため約2〜3分(初回)——実用上許容範囲か
     どうかは次回、本採用を検討する際に再確認すべき点として記録。
  - 次にすべきこと: (1) この試用結果を踏まえ、本番`main.rs`を
    `poem`から`open-runo-poem-compat`へ実際に置き換えるかどうかの
    判断(型駆動の`Data`/`Path`抽出子が無い等、現状の制約を踏まえた
    判断が必要)、(2) 置き換える場合は既存26件のテストが引き続き
    greenであることの確認、(3) 置き換えない場合もこの試用コードは
    「実際に組み合わせて動くことの証拠」として残置してよい。

- **2026-07-21(続き) `https://runo.tokyo/open-gitea`で公開デプロイ完了**
  (ユーザー指示「runo.tokyo/rgitと言うサブドメインでお願いします」——
  実際にはサブドメインではなくパスベースのサブルート):
  1. **WASM側の絶対パスfetch修正**: `web/src/auth.rs`/`web/src/lib.rs`の
     `fetch("/api/...")`はブラウザの現在ページのパスと無関係にオリジン
     直下を叩くため、`/open-gitea`配下にマウントすると壊れる(nginx側で
     `/open-gitea`プレフィックスを剥がしてバックエンドへプロキシしていても、
     ブラウザが送信するリクエストURL自体は絶対パスのまま)。
     `auth::BASE_PATH = "/open-gitea"`+`auth::api_url()`ヘルパーで一元的に
     プレフィックスを付与するよう修正(現状はこの1デプロイ先に
     ハードコード、複数マウント先の使い回しは未対応と正直に明記)。
  2. **nginx設定**: `/etc/nginx/conf.d/runo-tokyo-tls.conf`の**443番
     (SSL)側**の`server`ブロックに`location /open-gitea/ { proxy_pass
     http://127.0.0.1:8090/; ... }`を追加(末尾スラッシュでプレフィックス
     除去)。`location = /open-gitea`・`location = /open-gitea/`は`/open-gitea/ui/`へ
     301リダイレクト。
  3. **実装中に発見したミス**: 設定追加スクリプトが誤って**80番
     (HTTPリダイレクトのみ)側**の`server`ブロックに`/open-gitea`設定を
     入れてしまい、実際にリクエストを処理する443番側には反映されて
     いなかった(`curl`で`404 not found`〈メインrunoアプリの404応答〉が
     返ることで発覚、`nginx -t`の構文チェックだけでは検出できない
     種類のミス——正しいserverブロックに入っているかは実アクセスでしか
     確認できない、という教訓)。443番側へ移動して解消。
  4. **実機検証**: `https://runo.tokyo/open-gitea/healthz`→`200 ok`、
     `https://runo.tokyo/open-gitea/api/repos`→`200 []`、
     `https://runo.tokyo/open-gitea/api/capacity`→実容量データ、
     `https://runo.tokyo/open-gitea`・`/open-gitea/`→ともに`301`で`/open-gitea/ui/`へ
     リダイレクトし最終的にWASM UIが表示されることを確認済み。
  - 次にすべきこと: (1) 実際にブラウザで`https://runo.tokyo/open-gitea/ui/`を
    開いてログインフォーム・容量表示が正しく描画されること(Claude
    Browser pane等での確認は未実施、curlでのHTML取得のみ)、
    (2) アクセス許可設定・申請一覧・グループ管理UIの実装、
    (3) ~~保留中の外部バックアップ同期スクリプトへのRGit組み込み~~
    →2026-07-22、[aon-co-jp/RS-Sync](https://github.com/aon-co-jp/RS-Sync)
    として着手・`https://runo.tokyo/rs-sync`で稼働開始(冒頭の正直な開示
    ブロック参照)。残課題はRGitプロバイダの実機(本番RGitインスタンス)
    検証。

- **2026-07-21 新規作成・実機検証**: `runo-forge`という仮称で開発を
  開始した後、`aon-co-jp/RGit`という既存の空リポジトリ(説明文
  「Gitea(Go製)のRust版」)が見つかったため、正式名称を`RGit`に統一。
  ローカルで実機検証済み: `PUT /repos/:name`でbareリポジトリ作成→
  `git clone`→ファイル追加・commit→`git push`→別ディレクトリへ再clone
  →push内容が正しく取得できることを確認(モックではなく実際の`git`
  コマンドとの相互運用性を確認)。
  - 次にすべきこと: (1) GitHubの空リポジトリへ初回push、(2) VPS
    (conoha)へのデプロイ(systemdサービス化)、(3) `aon-co-jp`組織の
    全リポジトリをバックアップ目的でミラーする同期スクリプトとの接続。

- **2026-07-21 GitHub初回push・VPSデプロイ完了、README表示機能に着手
  (未検証部分あり、雷雨のため中断・チェックポイント)**:
  1. **完了・実機検証済み**: GitHubへの初回push成功
     ([aon-co-jp/RGit](https://github.com/aon-co-jp/RGit))。VPS(conoha)
     上でclone→`cargo build --release`→systemdサービス化
     (`/etc/systemd/system/open-gitea.service`)し、`healthz`で稼働確認済み
     (メモリ使用量1.5MB)。
  2. **完了・実機検証済み**: バックエンドに`GET /api/repos`
     (リポジトリ一覧、既存`list_repos`を再利用)・
     `GET /api/repos/:name/readme`(`git show <branch>:README.md`を
     サブプロセス実行してJSON化)を追加、`cargo build`成功を確認。
     `poem`の`static-files` feature有効化、`/ui`配下で`static/`を配信する
     設定を追加。
  3. **未検証(雷雨のため中断)**: GitHub README表示機能をWASMフロント
     エンド(`web/`、新規crate`open-gitea-web`)として実装。ユーザー指示により
     「省メモリ・ハイスピード」を追求する方向で、以下の判断を経た:
     - 当初`serde`/`serde_json`を使う設計→WASMバイナリサイズへの影響が
       大きいとユーザー指摘を受け撤回。
     - 次に`js_sys::JSON::parse`(ブラウザ組み込み)+`Reflect`でのJSON
       パースに変更→「JSON.parseをRJSON.parseとして開発して」という
       ユーザー指示を受け、自作の最小JSONパーサ`web/src/rjson.rs`
       (`RJson`、文字列エスケープ・`\uXXXX`・サロゲートペア対応の
       再帰下降パーサ、単体テスト4件同梱)を新規実装し、
       `js_sys`/`Reflect`依存も撤去。WASM↔JS境界を跨ぐ呼び出し回数の
       削減が狙い。
     - `web/Cargo.toml`に`opt-level="z"`+LTO+`panic=abort`+`strip=true`の
       release profileを追加(バイナリ極小化)。
     - **`cargo build --target wasm32-unknown-unknown --release`は
       雷雨によるシャットダウンのため未実行**。`rjson`の単体テスト
       (ネイティブターゲットでの`cargo test`)も未実行。次回セッション
       開始時に最優先で検証すること(型チェックだけで「完了」と
       報告しない、というこのエコシステム共通のルール通り)。
  - 次にすべきこと: (1) `web/`のネイティブテスト実行(`rjson`パーサの
    正しさ検証)、(2) `wasm32-unknown-unknown`ターゲットでのビルド、
    (3) `wasm-bindgen` CLIでJSグルーコード生成し`static/`へ配置、
    (4) 実ブラウザでリポジトリ一覧・README表示が実際に動くことを確認、
    (5) VPSへの再デプロイ、(6) 外部バックアップ同期スクリプトへの
    RGit自身の組み込み(同期先の詳細はVPS上の設定のみで管理し、
    このリポジトリには記載しない方針、次項参照)。

> ⚠️ **運用ルール(2026-07-21追記)**: 外部バックアップ先(アカウント名・
> ホスト名・トークン等)は、このリポジトリを含むいかなるGitリポジトリの
> コミット・ドキュメントにも記載しない。関連設定はVPS上の環境変数・
> 認証情報ファイル(`/root/.secrets/`等)のみで管理する。

- **2026-07-21(続き) WASM実ビルド検証・[RJSON](https://github.com/aon-co-jp/RJSON)への
  JSONパーサ統合・open-easy-web方式のOTP認証を追加**:
  1. **WASM実ビルド・実機検証完了**: `cargo build --target
     wasm32-unknown-unknown --release`成功、`wasm-bindgen`でJSグルー
     生成、`.wasm`は234KB。実際に`open-gitea`サーバーを起動しリポジトリを
     push、`/api/repos`・`/api/repos/:name/readme`のJSON応答を確認。
  2. **`web/src/rjson.rs`(独自最小JSONパーサ)を撤去し、
     [aon-co-jp/RJSON](https://github.com/aon-co-jp/RJSON)(`rust-json`
     クレート)の`light`モジュールへ統合**(ユーザー指示「統廃合して
     融合して」)。RJSON側に`serde_json`依存ゼロの`light`モジュールを
     新設してもらい(`full` featureで既存のserde_json依存コードと分離、
     `default-features = false`で完全排除可能)、`web/Cargo.toml`で
     `rust-json = { path = "../../RJSON", default-features = false }`
     として依存。旧`web/src/rjson.rs`は削除、`lib.rs`は
     `rust_json::{parse_light, LightValue}`を使うよう書き換え。
     ビルド後の`.wasm`サイズは234KBのまま(serde_json非混入を確認済み)。
  3. **open-easy-webと同じOTP認証を追加**(ユーザー承認: フル実装、
     SMTP設定込み): `src/auth.rs`(open-easy-webの`server/src/auth.rs`
     から、RGitは単一管理者アカウントのみのため`UserStore`相当・
     連絡先変更機能を省いて移植)・`src/mail.rs`(同`mail.rs`から
     `send_otp`のみ移植、`lettre`)。`RGIT_ADMIN_EMAIL`・
     `RGIT_SMTP_{HOST,PORT,USERNAME,PASSWORD,FROM}`環境変数で設定。
     `POST /api/auth/{request-otp,verify-otp,logout}`、
     `PUT /repos/:name`(リポジトリ新規作成)に`Authorization: Bearer`
     必須化(`require_session`)。**実SMTP(既存open-easy-webと同じGmail
     アカウントを再利用)で実際にOTPメールを送受信し、
     未ログイン→401・OTP送信→200・OTP検証→トークン発行→
     トークン付き作成→201・無効トークン→401・ログアウト後の同一
     トークン→401という一連のフローを実HTTPで確認済み**(モックでは
     なく実メール到達・実コード入力による検証)。
     `cargo test`—auth関連5件green。
  - 次にすべきこと: (1) WASMフロントエンド側にログインUI(メール
    OTP入力フォーム)がまだ無い(現状はcurlでの検証のみ、サーバー側
    APIは完成)、(2) git smart HTTP(clone/push)自体への認証は未着手
    (現状はWeb UI操作のみ保護、モジュールdoc参照)、(3) VPSへの
    再デプロイ(認証・RJSON統合を反映した最新版)、(4) 保留中の
    外部バックアップ同期スクリプトへの組み込み。

- **2026-07-21(続き) アクセス制御の大幅拡張: private/public/group/
  アカウント個別許可、閲覧・ダウンロード・push個別許可、自己申請フロー、
  git push自体への認証を実装・実機検証**(ユーザー指示の積み重ね:
  「管理者が許可すればREADME/ファイルを誰でも閲覧・DL・ZIP可能に」→
  「グループ/チーム単位でも」→「登録アカウント制+push権限も」→
  「誰でも申請できて管理者がメールで気づいて許可・不許可を選べる」)。
  1. **`src/access.rs`新設**: `AccessConfig`(`mode: private/public/group`、
     `allow_view`/`allow_download`/`allow_push`、`accounts:
     HashMap<email, AccountPermission>`)。管理者ログイン済みは常に許可、
     それ以外は`mode`のルール(public=誰でも、group=共有招待トークン
     一致)またはアカウント個別許可のどちらかで判定
     (`access::is_allowed`、単体テスト9件でprivate/public/group/
     アカウント個別/push許可の組み合わせを検証)。
  2. **`src/accounts.rs`新設**: 登録メールアドレス管理
     (`.open-gitea-accounts.json`)+自己申請(`AccessRequest`、
     `POST /api/accounts/request`は認証不要で誰でも送れる)。
  3. **`src/auth.rs`拡張**: `Session`にメールアドレスを持たせ、
     `create_session(email)`/`session_email(token)`に変更(旧:
     管理者1名専用→どのメールでもログインできる汎用OTP機構に)。
  4. **管理者専用API**: グループ作成/一覧/削除(`/api/groups*`)、
     アカウント追加/一覧/削除(`/api/accounts`)、申請一覧・審査
     (`/api/accounts/requests*`、`decide`で閲覧/DL/push を個別に選んで
     承認・却下)。すべて`require_admin_session`(セッションのメールが
     `RGIT_ADMIN_EMAIL`と一致)でガード。
  5. **git smart HTTP自体への認証を実装**(これまでの既知の制限を解消):
     `git_get`/`git_post`が`PATH_INFO`からリポジトリ名と
     clone/pull(`git-upload-pack`→`Need::Download`)/push
     (`git-receive-pack`→`Need::Push`)を判定し、ディスパッチ前に権限
     チェックする。**実装中に発見した重要な罠**: gitクライアントは
     `403`では認証情報を送り直さず、`401`+`WWW-Authenticate`ヘッダを
     受け取って初めてBasic認証を試みる仕様——最初`403`を返す実装にして
     しまい、認証情報付きpushが延々`403`になるバグを実機検証で発見・
     修正(`git_access_error`関数、資格情報無し→`401`+
     `WWW-Authenticate: Basic realm="RGit"`、資格情報ありで権限不足
     →`403`、と使い分けた)。
  6. **git CLI向け認証方式**: `Authorization: Basic
     base64(email:セッショントークン)`をサポート(`session_identity`が
     `Bearer`と`Basic`両方を解釈)。`git remote set-url`でURLに
     `email:token@host`を埋め込む運用で、追加ツール無しに
     `git clone`/`git push`が認証付きで行える。
  7. **実機E2E検証(モックではなく実際の`git`コマンド・実SMTP)**:
     非公開リポジトリへの匿名`git push`→`401`(WWW-Authenticate付き)、
     管理者Basic認証での`git push`→成功→別クローンで内容確認、
     リポジトリを`public`(閲覧・DL許可・push不許可)に変更→匿名`git
     clone`は成功・匿名`git push`は依然`401`拒否、を確認。
     **検証中に発生した紛らわしい現象**: 一度Basic認証成功後、Windows
     Git Credential Manager(`credential.helper=manager`)が資格情報を
     キャッシュし、別ディレクトリでの「匿名のはずのclone」が
     管理者権限で成功してしまい、一瞬「権限チェックが機能していない」
     ように見えた——原因はサーバー側ではなくクライアント側のGCM
     キャッシュと特定し、`git -c credential.helper=`で無効化してから
     再検証し、正しく拒否されることを確認した(この教訓を記録:
     このエコシステムで今後同様のテストをする際、GCM等の資格情報
     キャッシュを疑うこと)。
  8. **未検証のまま保留(ユーザーが離席中はメール送信を控える指示のため)**:
     自己申請→管理者審査(`decide_access_request`)のフルE2Eは、
     管理者ログイン自体が実OTPメール送信を要するため、このパスでは
     実行しなかった。申請の保存(`POST /api/accounts/request`、認証
     不要でメールも飛ばないSMTP未設定インスタンスで検証済み)と
     `decide_access_request`のコードレビュー(承認時のみアカウント
     登録+リポジトリ`access`設定への書き込み、却下時は申請削除のみ、
     SMTP未設定なら送信をスキップ)までは確認済み。
  - 次にすべきこと: (1) `decide_access_request`の実ログイン込みE2E検証
    (次回、メール送信が許容されるタイミングで)、(2) WASM側UI
    (ログイン・アクセス許可設定・申請一覧・グループ管理の画面が
    すべて未着手)、(3) VPSへの再デプロイ、(4) 保留中の外部バックアップ
    同期スクリプトへのRGit組み込み。

- **2026-07-21(続き) 自己申請フローのフルE2E検証(実SMTP)・VPS本番
  デプロイ・容量ベースの新規リポジトリ作成自動判定を追加**:
  1. **自己申請→承認のフルE2E、実SMTP・実ログインで検証完了**
     (前回保留していた項目): 匿名で`POST /api/accounts/request`
     →管理者へ実際に通知メール到達を確認(ユーザーがメール本文を
     提示して確認)→管理者が実OTPログイン→`GET
     /api/accounts/requests`で申請確認→`POST .../decide`で
     閲覧+ダウンロード許可・push不許可を選んで承認→`GET
     /api/accounts`・`GET /api/repos/:name/access`で、アカウント登録と
     `access::AccessConfig::accounts`への権限書き込みが正確に反映
     されていることを確認。
  2. **VPS本番デプロイ**: `git pull`→`cargo build --release`→
     `systemctl restart open-gitea`で最新版(アクセス制御・RJSON統合)を反映、
     `healthz`で稼働確認。systemdユニットに`RGIT_ADMIN_EMAIL`・
     `RGIT_SMTP_*`を追加(VPS上のみ、Gitには含めない)し、本番でも
     ログイン機能が使える状態にした。
  3. **`src/capacity.rs`新設(ユーザー指示: 「HDDの限界に応じて新規
     リポジトリ作成を許可するか、管理者でも他人やチームに対しても
     AIが自動で考慮する機能」)**: `fs2::available_space`で実際の
     ディスク空き容量を計測し、閾値(`RGIT_MIN_FREE_DISK_MB`、既定
     1GB)を下回れば`507 Insufficient Storage`で拒否する自動判定。
     **「AI」という言葉が指すのは機械学習モデルではなく、実測値に基づく
     ルールベースの自動判定である旨をモジュールdocに明記**(誇張表示を
     避けるこのエコシステムの方針通り)。
  4. **リポジトリ作成権限をアカウント単位に拡張**:
     `accounts::AccountStore.can_create_repos`(登録アカウントのうち、
     新規リポジトリ作成が許可された集合)を追加、
     `PUT /api/accounts/:email/create-permission`(管理者のみ)で
     付与・剥奪。`create_repo`ハンドラは「管理者、または`emails`かつ
     `can_create_repos`両方に含まれるアカウント」のみ許可し、**管理者
     自身の作成要求にも`capacity::decide`を必ず適用**(要件通り、
     管理者だからといって容量判定を素通りしない)。
  5. **検証**: `cargo test` **15件全green**(新規: `capacity`モジュール
     2件、実際のボリュームで非ゼロの空き容量を計測できることと、
     存在しないパスでは安全側〈不許可〉に倒れることを確認)。実機でも
     `GET /api/capacity`が実際のディスク空き容量(検証時2.6TB)を返す
     こと、`RGIT_MIN_FREE_DISK_MB`を意図的に極端な値にすると
     `allowed:false`になることを確認済み。
  - 次にすべきこと: (1) WASM側UI(ログイン・アクセス許可・申請一覧・
    グループ管理・容量表示のいずれも未着手)、(2) 保留中の外部
    バックアップ同期スクリプトへのRGit組み込み、(3) 今回の変更を
    VPS本番へ再デプロイ(現在のVPSはアクセス制御拡張版までで、
    容量判定機能はまだ反映していない)。

- **2026-07-21(続き) WASMフロントエンドにログインUI・容量表示を追加、
  実機検証済み**: 上記(1)のログインUI着手分。
  1. **`web/src/auth.rs`新設**: `POST /api/auth/{request-otp,verify-otp,
     logout}`をfetchで叩くログインフォームロジック。メール入力→
     「OTP送信」ボタン→コード入力欄出現→「ログイン」ボタンで
     `verify-otp`→成功したら`localStorage`(キー`rgit_token`/
     `rgit_email`)へトークン保存。JSONパースは既存方針通り
     `rust_json::parse_light`(RJSON)のみ、`serde`は使わず自前で
     JSONエスケープ関数を実装(メールアドレス等をリクエストボディへ
     埋め込む際の最小限のエスケープ)。認証付きリクエストは
     `authorized_fetch`(`RequestInit`+`Headers`で`Authorization:
     Bearer <token>`を付与)に一本化。
  2. **`web/src/lib.rs`**: `load_capacity()`を追加し`GET
     /api/capacity`の結果(空き容量GB換算・作成可否)を`#capacity-status`
     に表示。`start()`で`auth::wire_auth_ui()`を呼び、ログイン成功時
     `reload_after_login()`でリポジトリ一覧・容量表示を再取得。
  3. **`static/index.html`**: `#auth-bar`(メール入力・OTP送信ボタン・
     コード入力・ログインボタン・ログイン中表示・ログアウトボタン・
     エラー表示・容量表示)を追加。
  4. **`web/Cargo.toml`**: `web-sys` featuresに`Headers`・`Storage`・
     `HtmlInputElement`・`DomTokenList`を追加(既存の
     `opt-level="z"`+LTO+`panic=abort`+`strip`構成は維持)。
  5. **実機検証(モックではなく実サーバー・実ブラウザ)**:
     `cargo build --target wasm32-unknown-unknown --release`警告0件で
     成功、`.wasm`は262KB(旧234KBから微増、認証UI分)。`wasm-bindgen
     --target web`でJSグルー再生成し`static/`へ配置。実際に`open-gitea`
     サーバーを起動(`RGIT_ADMIN_EMAIL`設定・SMTP未設定)し、Claude
     Browser paneで`http://127.0.0.1:8095/ui/index.html`を開いて
     ログインフォーム・容量表示(「空き容量: 2546.3GB (作成可)」)・
     リポジトリ一覧が実際にレンダリングされることを確認。
     コンソールエラー無し。メールアドレス入力→「OTP送信」を実クリック
     →SMTP未設定のため`503`が返り、UI上に「サーバーのメール設定が
     未完了です」と正しく表示されることまで確認(実SMTPでのOTP送受信
     自体は今回未実施、メール設定が無い環境での検証のみ)。
  - 次にすべきこと: (1) 実SMTP環境でのOTPログインE2E(コード入力→
    ログイン成功→ログアウトの一連)、(2) アクセス許可設定・申請一覧・
    グループ管理のWASM UIは依然未着手、(3) VPS本番への再デプロイ
    (今回の変更はローカル検証のみ、VPSは未反映)、(4) 保留中の外部
    バックアップ同期スクリプトへのRGit組み込み。

- **2026-07-21(続き) WASMフロントエンドにアクセス許可設定・申請一覧・
  アカウント管理・グループ管理UIを追加(上記(2)の着手分)**:
  1. **`web/src/admin.rs`新設**: `auth::authorized_fetch`+
     `rust_json::parse_light`の既存方針を踏襲し、以下4セクションを実装。
     - **アクセス申請一覧**(`GET /api/accounts/requests`):
       申請ごとに閲覧/DL/push を個別チェックボックスで選び、「承認」
       (`POST /api/accounts/requests/:id/decide`)/「却下」ボタンを
       イベント委譲(`#requests-list`のクリックリスナー1本)で配線。
     - **登録アカウント管理**: 一覧(`GET /api/accounts`)、追加
       (`POST /api/accounts`)、削除(`DELETE /api/accounts/:email`)、
       リポジトリ作成許可のON/OFF(`PUT
       /api/accounts/:email/create-permission`)。**正直な開示**:
       `can_create_repos`を個別アカウントについて読み出すAPIが存在しない
       ため(`list_accounts`はメール一覧のみ返す)、現在値を表示せず
       「作成許可ON」「作成許可OFF」の2ボタンで都度上書きする方式にした
       (チェックボックスで現状を反映する設計は次回、対応APIを追加して
       からにすべき)。
     - **グループ管理**: 一覧(`GET /api/groups`)、作成(`POST
       /api/groups`、招待トークンは作成直後のレスポンスにしか出ない
       仕様通り画面に1回だけ表示)、削除(`DELETE /api/groups/:name`)。
     - **リポジトリ別アクセス設定**: `<select>`でリポジトリを選び
       `GET /api/repos/:name/access`で現在の`AccessConfig`(mode・group・
       allow_view/download/push・`accounts`マップ)を読み込んでフォームへ
       反映、編集後`PUT /api/repos/:name/access`で保存。`accounts`マップの
       各エントリ(閲覧/DL/push個別許可)も行として表示・削除・追加編集
       可能。**`rust_json`の`light`モジュールはパース専用でシリアライズ
       APIを持たない**ため、送信JSONは`auth::json_escape`
       (今回`pub(crate)`化)を使った手組み文字列で構築(既存の
       OTPリクエスト構築と同じ手法をアクセス設定という複雑なネスト
       構造にも拡張)。
  2. **`RGIT_ACCOUNTS_LOCKED`の403を明示表示**: `add_account`・
     `decide_access_request`(承認時)が返す403(「管理者メール以外は
     現状受け付けない」)を、それぞれのエラー表示領域(`#admin-error`)に
     そのままメッセージとして出す(黙って失敗させない、というタスク
     要件通り)。401/403は「管理者ログインが必要です」、それ以外の
     ステータスはstatusコードと本文をそのまま表示。
  3. **`web/Cargo.toml`**: `web-sys` featuresに`HtmlSelectElement`・
     `HtmlCollection`を追加(モードのプルダウン取得、アカウント行の
     動的追加・走査用)。
  4. **`static/index.html`**: `#admin-panel`(ログイン中は表示、
     `admin::refresh_all()`が`auth::stored_email()`の有無で判定)配下に
     4セクションのマークアップを追加。
  5. **検証**:
     - `cargo build --target wasm32-unknown-unknown --release`
       **警告0件で成功**。`wasm-bindgen --target web --no-typescript
       --out-dir static`でJSグルー再生成、`.wasm`は284KB(旧262KBから
       管理UI分増加)。
     - `cargo test`(ワークスペース、ネイティブ)**15件全green**(既存の
       access/auth/capacityテストのみ、今回のWASM側追加に伴うネイティブ
       側ロジック変更は無いためテスト数は変わらず)。
     - `cargo build --release`(サーバー本体)成功。
     - ローカルで`RGIT_DATA_DIR`・`RGIT_ADMIN_EMAIL=norukia.jp@gmail.com`・
       `RGIT_ACCOUNTS_LOCKED=false`でサーバーを起動し、Claude Browser
       paneで`http://127.0.0.1:8099/ui/index.html`を開いて確認: ページが
       コンソールエラー無しで読み込まれ、未ログイン時は管理パネルが
       非表示、`localStorage`にダミーのメール/トークンを注入して
       ログイン中の見た目にすると管理パネルの4セクションが正しく描画
       されることを確認。
     - **未検証・正直な開示**: (a) SMTP未設定のため実OTPログインができず、
       **有効なセッショントークンでの管理パネルのフルE2E(実際に申請を
       承認・アカウント追加・グループ作成・アクセス設定保存が成功する
       ところまで)は未検証**。ダミートークンでの検証では、各`fetch`が
       `auth::BASE_PATH="/open-gitea"`のハードコードによりローカル環境
       (`/open-gitea`マウント無し)では常に404になることをNetwork
       タブで確認しただけ(これは今回の実装の問題ではなく、既存の
       固定パス仕様——本番`runo.tokyo/open-gitea`環境でのみ意味を持つ)。
       (b) 各`fetch`のURL/メソッド/ボディ形状は`src/main.rs`の該当
       ハンドラのコードを直接読んで突き合わせただけで、`curl`での
       ステータス確認(401系のみ)に留まり、管理者トークンでの200系
       応答は未確認。次回はSMTPが許容されるタイミングで、実ログイン→
       各画面の実操作(申請承認・アカウント追加・グループ作成・
       アクセス設定保存)まで通しで検証すること。
     - VPSへの再デプロイは今回未実施(次項参照)。
  - 次にすべきこと: (1) 実SMTP環境でのフルE2E(上記未検証(a)(b))、
    (2) `can_create_repos`を個別に読み出すAPI追加(現状は書き込みのみ)、
    (3) VPS本番への再デプロイ、(4) 保留中の外部バックアップ同期
    スクリプトへのRGit組み込み。

- **2026-07-21(続き) `GET /api/accounts/:email`(反映的エンドポイント)を
  追加、WASM管理UIの「作成許可ON/OFF」2ボタンをチェックボックスへ置換
  (上記(2)の宿題への対応)**:
  1. **`src/main.rs`**: `get_account`ハンドラ新設(管理者のみ)。
     `AccountDetail { email, registered, can_create_repos }`をJSONで
     返す。未登録メールでも`404`にはせず`registered:false`で返す設計
     (「まだ登録されていない」という状態を呼び出し側が扱いやすい
     ように)。ルーティングは既存の`/api/accounts/:email`
     (`DELETE`のみだったもの)に`get(get_account)`を追加する形で
     `/api/repos/:name/access`と同じ「同一パスにGET/PUT/DELETEを
     チェーン」パターンを踏襲。
  2. **ルーティング定義を`build_routes(state, static_dir) -> impl
     poem::Endpoint`として切り出し**、`main()`とテストの両方から
     再利用できるようにした(`RS-Chiketto`で先行実施済みの同パターンを
     RGitにも適用)。`Cargo.toml`の`poem`依存に`features =
     ["test"]`を追加(`poem::test::TestClient`を使うために必須)。
  3. **`#[cfg(test)] mod handler_tests`を`src/main.rs`末尾に追加**、2件:
     未登録メールで`registered:false`・`can_create_repos:false`、
     登録+作成許可付与後の状態が正しく反映されること、および
     認証なしアクセスが`401`になることを確認。
  4. **`web/src/admin.rs`**: `refresh_accounts()`が一覧取得後、各
     アカウントについて新設の`GET /api/accounts/:email`を呼び、
     返ってきた`can_create_repos`の実際の値をチェックボックス
     (`.acc-can-create`、`checked`属性で反映)として描画するよう変更。
     `wire_accounts_list()`にチェックボックスの`change`イベント
     リスナーを追加し(`click`リスナーは削除ボタン専用のまま残す)、
     ON/OFF切り替えで既存の`PUT
     /api/accounts/:email/create-permission`を呼ぶ。旧「作成許可ON」
     「作成許可OFF」の2ボタン(`btn-allow-create`/`btn-deny-create`)は
     削除。
  5. **検証**: `cargo build`(サーバー本体、ネイティブ)警告0件。
     `cargo test` **17件全green**(既存15件+今回追加2件)。
     `cargo build --target wasm32-unknown-unknown --release`
     (`web/`)**警告0件**、`wasm-bindgen --target web --no-typescript
     --out-dir static`でJSグルー再生成、`.wasm`は289KB(旧284KBから
     微増、per-account fetchとチェックボックス配線分)。
     `cargo build --release`(サーバー本体)成功。
     **正直な開示**: 実SMTP環境でのブラウザ実操作(実ログイン→
     チェックボックスの実クリックでON/OFFが切り替わり、リロード後も
     状態が保持されることの実機確認)はこのセッションでは未実施
     (ビルド成功・型/ロジックレベルのテストのみ)。次回、SMTPが
     許容されるタイミングで実ブラウザ確認を推奨。
  - 次にすべきこと: (1) 上記の実ブラウザでのチェックボックスE2E確認、
    (2) 実SMTP環境でのフルE2E(ログイン・申請承認・グループ管理含む)、
    (3) 保留中の外部バックアップ同期スクリプトへのRGit組み込み。
---

- **2026-07-22(続き) `RGit`→`open-gitea`へリネーム完了(GitHub・ローカル・VPS)**:
  ユーザー指示によりGitHub側`gh repo rename`で`aon-co-jp/RGit`→
  `aon-co-jp/open-gitea`(旧URLは301リダイレクト)。ローカル`F:\runo\RGit`も
  `F:\runo\open-gitea`へリネーム済み、`git remote`も更新済み。
  1. **VPS側対応**: `/root/RGit`→`/root/open-gitea`へ`mv`(サービス停止後、
     ロック無し確認済み)。systemdサービス`open-gitea.service`を新規
     `open-gitea.service`として再作成(`WorkingDirectory`/`ExecStart`を
     `/root/open-gitea`へ、`Description`も`open-gitea - self-hosted git forge
     (Rust)`へ更新)、旧`open-gitea.service`は`disable`後にバックアップ退避
     して削除、`daemon-reload`→`open-gitea`を`enable --now`。
     `systemctl status open-gitea`で`active (running)`、
     `curl 127.0.0.1:8090/ui/`・`/api/repos`とも`200`を確認。
  2. **nginx**: `/etc/nginx/conf.d/runo-tokyo-tls.conf`の`/open-gitea`関連
     locationを`/open-gitea`へ更新しつつ、後方互換のため`/open-gitea`→`/open-gitea`
     への301リダイレクト(正規表現location`^/open-gitea/(.*)$`含む)を追加
     残置。`nginx -t`で構文検証後`reload`。実機`curl`で
     `https://runo.tokyo/open-gitea/ui/`→`200`、
     `https://runo.tokyo/open-gitea/`・`/open-gitea`・`/open-gitea/api/repos`いずれも
     `https://runo.tokyo/open-gitea/...`へ`301`リダイレクトされることを確認。
  3. **WASMフロントエンドのBASE_PATH修正(重要)**: `web/src/auth.rs`の
     `BASE_PATH`定数がハードコードで`"/open-gitea"`だったため、nginxパス変更
     だけでは絶対パスfetchが壊れる。`"/open-gitea"`へ修正し、
     `cargo build --target wasm32-unknown-unknown --release`→
     `wasm-bindgen --target web --no-typescript --out-dir static`で
     再生成(`.wasm`更新)。`cargo test`(サーバー本体)20件全green、
     `web/`側もwarning無しでビルド成功。
  4. **UI文言更新**: `static/index.html`の`<title>`・見出し・
     GitHubリンク(`releases/latest`・ソース)を`open-gitea`へ更新、
     「旧名RGit、2026-07-22にRS-Gitへ改名」の注記を追加。
  5. **RS-Sync紹介を追加(ユーザー指示「rs-syncはRS-Gitのサイトでも
     一緒に使うように紹介して」)**: `#intro`セクションに
     [RS-Sync](https://runo.tokyo/rs-sync/)への案内リンク・簡単な
     紹介文を追加(GitHub/open-gitea/Gitea/Gitbucket間のバックアップ同期
     ツールである旨)。
  6. **エコシステム内の参照更新**: `open-raid-z/CLAUDE.md`(関連
     プロジェクト節)・`rs-sync`(CLAUDE.md/README.md/Cargo.toml)・
     `runo.tokyo`(`src/lib.rs`/`src/meta_index.rs`、TOPページの
     `/open-gitea`リンク・メタ索引)・その他`aruaru-db`/`open-cuda`/
     `open-web-server`/`RPoem`/`RS-Blog`/`RS-Chiketto`/`RS-EC`の
     `CLAUDE.md`/`PORTING.md`内の現在形の`RGit`表記を`open-gitea`へ
     更新(過去の経緯を語るHANDOFFログ本文中の当時の名称は維持)。
  - 次にすべきこと: (1) ブラウザでの`https://runo.tokyo/open-gitea/ui/`
    実クリック確認(ログイン・README・Wiki表示、今回はcurlでの
    ステータス確認のみ)、(2) Gitea/GitBucketが持つIssue・Pull
    Request・Webhookは引き続き未実装、(3) 保留中の外部バックアップ
    同期スクリプト自体の`/root/sync-repos.sh`統合可否判断。

- **2026-07-22 Wiki機能を実装(Gitea/GitBucketが持つ未実装4機能のうち
  最も現実的だったもの)、実機・実git検証済み**:
  1. **設計**: GitHub/GitLab/Gitea同様、各リポジトリ`<name>.git`の兄弟
     として`<name>.wiki.git`という素のbareリポジトリを持つだけ
     ——Wikiページの実体はそのリポジトリ内の`.md`ファイルであり、
     Web版ページエディタは実装しない(このリポジトリ自体が通常の
     リポジトリ向けにもWeb版ファイルエディタを持たないことと一貫
     させた判断——「編集は`git clone`+`git push`」で正直に済ませる)。
  2. **`src/main.rs`**: `wiki_dir_name(repo_dir_name)`
     (`<name>.git`→`<name>.wiki.git`)、`access_config_dir`
     (`git_get`/`git_post`のアクセス判定で、`<name>.wiki.git`への
     リクエストも**本体`<name>.git`の[`access::AccessConfig`]を
     そのまま見る**ようにマッピング——Wiki専用の権限系統は持たない、
     という要件通り)。`GET /api/repos/:name/wiki`(ページ名一覧、
     `git ls-tree`)・`GET /api/repos/:name/wiki/:page`(1ページの内容、
     `git show`)を追加、既存のREADME表示(`get_readme`/`get_tree`)と
     全く同じ「gitコマンドに任せる」方針を踏襲。**コミット0件の
     Wikiリポジトリ(作成直後)でもエラーではなく空配列を返す**
     (要件5対応——`git symbolic-ref --short HEAD`はコミットが無くても
     成功する〈ブランチ名だけを返す〉ため、後続の`git ls-tree`失敗を
     「まだページが無い」として飲み込む設計にした、実装中に気づいた罠)。
  3. **`create_repo`(`PUT /repos/:name`)を拡張**: 本体bareリポジトリ
     作成に続けて`<name>.wiki.git`も`git init --bare`で自動作成
     (要件通り、「Wiki有効化」という別ステップ無しに`git clone
     .../<name>.wiki.git`が最初から使える)。
  4. **`list_repos`(`GET /api/repos`)を修正**: `<name>.wiki.git`
     ディレクトリを一覧から除外(README表示等の対象ではないため、
     管理者から見ても紛らわしいだけと判断——ブラウザ実機検証中に
     `demo.wiki.git`が別リポジトリのように一覧に出てしまうのを発見して
     追加した修正)。
  5. **`web/src/wiki.rs`新設**(`web/src/lib.rs`に`mod wiki;`追加):
     既存の`auth.rs`/`admin.rs`と同じ方針(`rust_json::parse_light`の
     みでJSONパース、`serde`不使用)。リポジトリを選ぶと
     `load_readme`と同時に`wiki::load_wiki_list`も走り、Wikiページ名の
     一覧(`#wiki-list`)とページクリックでの内容表示
     (`#wiki-content`、README同様Markdown→HTML変換)、および
     `git clone`/`git push`での編集手順の案内(`#wiki-edit-instructions`)
     を描画する。`static/index.html`に`#wiki-panel`セクションを追加。
  6. **検証**:
     - `cargo build`(サーバー)警告0件。
     - `cargo test` **20件全green**(既存17件+今回追加3件: (a)
       `create_repo_also_creates_wiki_sibling`——`PUT /repos/:name`が
       `<name>.wiki.git`も作ること、および空Wikiの一覧APIが空配列を
       返すことを確認、(b)
       `wiki_repo_git_clone_push_roundtrip`——**実際に生きたHTTPサーバー
       をエフェメラルポートで起動し、本物の`git clone`→ファイル追加→
       `git commit`→`git push`(HTTP Basic認証、`http.extraheader`)→
       別ディレクトリへの再`git clone`という一連を実サブプロセスで実行
       し、pushした内容が正しく取得できること・`GET
       /api/repos/:name/wiki`・`/wiki/:page`からも同じ内容が見えること
       を確認**(モック無し)、(c)
       `wiki_access_control_mirrors_main_repo`——本体リポジトリが
       privateなら未ログインでのWiki一覧取得も403、本体を
       `public`+`allow_view`に変えればWiki一覧も見えるようになること、
       および`git-receive-pack`(push)側も未認証なら401
       (`WWW-Authenticate`付き)になることを確認し、Wikiが独立の権限
       系統を持たないことを実際のHTTPリクエストで裏付けた。
       実装中に発見した罠2件: (i) `git -c "Authorization: ..."`という
       構文は誤り(`git -c`はconfigキー=値の形式が必須)で
       `-c http.extraheader=Authorization: Basic ...`が正しい、(ii)
       pushを固定で`refs/heads/main`に向けると、空リポジトリのbareの
       `HEAD`シンボリック参照が(環境の`init.defaultBranch`次第で)
       `master`を指したままになり再clone時にワークツリーが空になる
       ため、**cloneした側の実際のブランチ名
       (`git symbolic-ref --short HEAD`)へpushする**よう修正した。
     - `cargo build --target wasm32-unknown-unknown --release`
       (`web/`)警告0件。`wasm-bindgen --target web --no-typescript
       --out-dir static`でJSグルー再生成、`.wasm`は293KB
       (旧289KBからWiki UI分増加)。生成物に`wiki-list`/`wiki-content`/
       `wiki-edit-instructions`等の新規UI文字列が実際に埋め込まれている
       ことをバイナリ内文字列grepで確認。
     - **実機git検証(ローカル、curl+実git)**: サーバーを起動し、
       `git init --bare`で`demo.git`/`demo.wiki.git`を作成→
       `demo.git`を`public`+`allow_view`に設定→`demo.wiki.git`へ実際に
       `git clone`→`Home.md`/`Setup.md`を追加して`git push`→
       `GET /api/repos/demo/wiki`が`["Home.md","Setup.md"]`を返すことを
       確認。
     - **ブラウザ実機確認**: Claude Browser paneで`/ui/index.html`を
       開き、コンソールエラー0件、新設の`#wiki-panel`
       (「📚 Wiki」見出し・`#wiki-list`・`#wiki-content`)が正しく
       描画されることを確認。**未検証・正直な開示**: このデプロイの
       WASM側`fetch`は`auth::BASE_PATH="/open-gitea"`が固定でハードコード
       されているため(既存の既知の制限、上記HANDOFF既出)、`/open-gitea`
       マウント無しのローカル環境ではWikiページの実クリック→
       実レンダリングまでは確認できなかった(README表示など既存機能も
       同じ制限を受ける、今回のWiki実装固有の問題ではない)。本番
       `runo.tokyo/open-gitea`環境でのみ意味を持つ制限のため、次回VPS上で
       実クリック確認をすること。
  - 次にすべきこと: (1) 本番`runo.tokyo/open-gitea`でのWikiページ実クリック
    確認(上記未検証分)、(2) VPSへの再デプロイ(今回の変更を反映)、
    (3) 保留中の外部バックアップ同期スクリプトへのRGit組み込み。

## HANDOFF追記(2026-07-27) リポジトリ改名: RS-Git → open-gitea

ユーザー指示「RS-Gitをopen-giteaに改名して、実際のGitea(別のOSSプロジェクト)
と同様にLinux、macOS、WindowsとAndroid省電力+省メモリ対応のスマホと
タブレット対応...そっくりにして」への対応(第一段階、改名部分)。

1. **GitHub側**: `gh repo rename open-gitea -R aon-co-jp/RS-Git`で実施。
   旧URL(`aon-co-jp/RS-Git`)はGitHubの自動リダイレクトで維持される。
2. **ローカル**: 作業ディレクトリを`F:\runo\RS-Git`→`F:\runo\open-gitea`へ
   `mv`、`git remote set-url origin`で新URLへ更新。
3. **クレート名・バイナリ名を`rgit`/`rgit-web`→`open-gitea`/
   `open-gitea-web`へ一括変更**(`Cargo.toml`/`web/Cargo.toml`)。
   **意図的に変更しなかったもの**: 環境変数`RGIT_ADMIN_EMAIL`等
   (大文字の`RGIT_*`プレフィックス)は既存デプロイ(VPS systemdユニット)
   との後方互換のため据え置き——正規表現は大文字小文字を区別するため、
   小文字の`rgit`のみが対象になり、これらの環境変数名は自動的に
   影響を受けなかった(意図せず壊さずに済んだ、という設計上の僥倖)。
4. **静的ファイル・localStorageキーも追従**: `static/index.html`の
   `rgit_web.js`→`open_gitea_web.js`、`web/src/auth.rs`の
   `rgit_token`/`rgit_email`→`open_gitea_token`/`open_gitea_email`。
5. **検証**: `cargo build`/`cargo test`(ルートクレート27件・
   `web/`クレートの`wasm32-unknown-unknown`ビルド)いずれも成功、
   全テストgreen(回帰なし、リネームのみで機能変更は無し)。
6. **正直な開示・未着手**: (1) VPS側のsystemdユニット名・デプロイ先
   フォルダの改名・再デプロイは次のステップ(このコミット時点では
   未実施)。(2) 「実際のGitea(Go製)にそっくりにする」という本体
   要望(Linux/macOS/Windows/Android省電力+省メモリ対応のネイティブ
   クライアント等)は改名とは別の大規模な機能拡張であり、このパスでは
   未着手——現状の機能(git smart HTTP clone/push・OTPログイン・
   アクセス制御・Wiki・Issue)と実Giteaとの機能差分の棚卸しから
   着手する必要がある。
  - 次にすべきこと: (1) VPS上のsystemdユニット・デプロイフォルダの
    改名+再デプロイ、(2) `open-easy-web`/`open-raid-z`等、他リポジトリ
    からの「RS-Git」参照の一括更新、(3) 実Giteaとの機能差分棚卸し
    (Android等マルチプラットフォーム対応は特に大規模、優先順位の
    すり合わせが必要)。

## エコシステム全体マップ(2026-07-21追記)

同時並行開発の対象プロジェクト一覧・各リポジトリの現況は
[`open-raid-z`のCLAUDE.md](https://github.com/aon-co-jp/open-raid-z/blob/main/CLAUDE.md)
「関連プロジェクト」節を参照。**どのリポジトリから読み始めても、
この節を起点に他プロジェクトへ辿れる**ようにしてある(このリポジトリ
自身の状況はこの上のHANDOFF節を参照)。

## HANDOFF追記(2026-07-27続き) 実Giteaとの機能差分解消(1): Issueにlabels/assignee/milestoneを追加

ユーザー指示「open-giteaと実Gitea(about.gitea.com/Wikipedia)との機能差分
(Pull Request、Labels/Milestones、Releases、Webhooks等)…実装に着手して」
への対応(外部監査で洗い出した差分のうち、既存の`Issue`構造体への
追加フィールドだけで実現できる、最も低リスクな項目から着手)。

1. **`src/issues.rs`の`Issue`構造体に3フィールド追加**: `labels:
   Vec<String>`(自由記述タグ、色・説明文管理は無し)・`assignee:
   Option<String>`(担当者メールアドレス1名のみ)・`milestone:
   Option<String>`(自由記述の名前のみ、期日・進捗率を持つ独立
   エンティティではない)。いずれも`#[serde(default)]`で既存の
   `.open-gitea-issues.json`との後方互換を維持。
2. **`update_metadata()`関数を新設**: 3フィールドを個別に部分更新できる
   (`Option<T>`で「変更しない」、内側の`Option`で「明示的にNoneへ戻す」
   を区別する二重Option設計)。
3. **`PATCH /api/repos/:name/issues/:id/metadata`エンドポイントを新設**
   (`main.rs`、`Need::Push`権限が必要、既存の`set_issue_status`と同じ
   アクセス制御パターン)。
4. **検証**: 新規テスト4件(`update_metadata_sets_labels_assignee_and_
   milestone_and_persists`・`update_metadata_on_missing_issue_errors`・
   `loads_pre_existing_issue_json_without_new_fields`〈後方互換確認〉)
   を追加。`cargo test`**30件全green**(既存26件+新規4件、回帰無し)。
5. **正直な開示・実Giteaとの残差分**: 今回はデータモデルへのフィールド
   追加のみで、(a) 色付きLabel管理画面・Label一覧API、(b) 期日・進捗率・
   説明文を持つ独立したMilestoneエンティティ・Milestone一覧API、
   (c) WASMブラウザUI側でのlabels/assignee/milestone表示・編集フォーム、
   はいずれも今回未実装(バックエンドのデータモデル+APIのみ)。
  - 次にすべきこと: (1) `web/src/lib.rs`のWASM UIにlabels/assignee/
    milestone表示・編集フォームを追加、(2) Releases(gitタグ一覧・詳細
    API、次の着手候補)、(3) Pull Request(最大の差分、diff表示+マージ、
    より大規模な作業)、(4) Webhooks(push/issueイベントでのHTTP POST)。

## HANDOFF追記(2026-07-27続き2) 実Giteaとの機能差分解消(2): Releases(gitタグ一覧)

1. **新規モジュール`src/releases.rs`**: gitタグ自体をリリース一覧の実体
   として扱う軽量実装(実Giteaのような独立エンティティ・添付ファイル
   管理は無し)。`git tag --sort=-creatordate`で新しい順に列挙し、
   各タグの`commit_sha`(`git rev-list -n 1`)・`created_at`
   (`git log -1 --format=%aI`)・`message`(annotated tagのみ、
   `git cat-file -t`で`tag`型と判定できた場合に限り
   `for-each-ref --format=%(contents)`で取得)を返す。
2. **`GET /api/repos/:name/releases`エンドポイントを新設**
   (`Need::View`権限、タグ0件のリポジトリはエラーではなく空配列)。
3. **実装中に発見・修正した実バグ**: 当初`for-each-ref
   --format=%(contents)`を無条件に使っていたが、lightweight tag
   (タグ自身が独立オブジェクトを持たず、単にコミットを指すだけの参照)
   の場合、このフォーマットは**タグが指すコミット自身のメッセージ**を
   誤って返してしまう(gitの仕様上の挙動)。自前で書いた単体テスト
   (`list_returns_annotated_and_lightweight_tags_with_expected_fields`)
   が実際にこの誤りを検出し、`git cat-file -t`でannotated
   tag(`tag`型)かlightweight tag(`commit`型)かを判定してから
   メッセージ取得の要否を分岐する形に修正した。
4. **検証**: `cargo test`**32件全green**(新規2件含む、回帰無し)。
5. **正直な開示・未実装**: (1) バイナリ添付ファイルのアップロード・
   ダウンロード、(2) WASM UI側でのリリース一覧表示、(3) 新規タグの
   作成自体はAPI経由では未対応(現状は`git push --tags`でリポジトリへ
   push する既存のgit操作のみ)。
  - 次にすべきこと: (1) `web/src/lib.rs`のWASM UIにリリース一覧表示を
    追加、(2) Pull Request(実Giteaとの最大の差分、次の優先候補)、
    (3) Webhooks。

## HANDOFF追記(2026-07-31) インストーラーの電源プロファイル選択機能(未実装、エコシステム標準方針として記録)

`open-raid-z`のCLAUDE.md(全リポジトリ共通の設計思想セクション)に、
インストーラー(`install.sh`/`install.ps1`等)実行時に以下3つの電源
プロファイルを選択させる標準方針を追記した(ユーザー指示、2026-07-31):

1. **省電力(Power-saving)**: CPU使用率・ポーリング間隔を抑えた低負荷設定。
2. **省メモリ(Low-memory)**: メモリ確保量・キャッシュサイズを抑えた設定。
3. **常時電源接続(Always-on)**: 上記の抑制を行わないフル性能設定。
   **この場合のみ**ハードウェアアクセラレータ(NPU/GPU)のサポートを
   自動検出・自動有効化する(`open-cuda`の`GpuDevice`抽象化を利用)。

**正直な開示**: このリポジトリのインストーラーへの実装はまだ未着手。
実装時は`open-raid-z/CLAUDE.md`の該当節、および先行実装予定の
`open-redmine/CLAUDE.md`を参照し、`open-cuda`側のGPU/NPUベンダー検出
ロジックを再利用すること(車輪の再発明を避ける)。
- 次にすべきこと: このリポジトリの`install.sh`/`install.ps1`に上記3
  プロファイルの選択機能を追加する。

## API 方針: REST 全廃・gRPC / Connect へ (2026-11-04)

### 日本語
- **REST は全廃する。新しい API は REST で作らない。** ブラウザや `curl` から呼ぶ API は **Connect の単純呼び出し**(`POST /<パッケージ>.<Service>/<Method>`、`content-type: application/json`、本文は JSON)、サービス間は **gRPC / gRPC-web**(RPoem の管理API `open_runo.admin.v1.Admin` と同じ流儀)。ストリーミングは、必要になってから。
- **既存の REST は、触るときに順に移す。** 移したら旧 REST の経路は消す。移行が終わるまで残るが、**新規には追加しない**。
- **JSON は RS-JSON に統一**する(読み込みは `from_str_secure` / `parse_secure` でサイズ・深さ・重複キーの上限つき、書き出しは `rust_json::fast`)。ブラウザの WASM に `prost` は入れない(サイズが増えるため)。
- **例外(自分たちの API ではなく、相手の規格が決めているもの)**: ACME、OAuth/OIDC のコールバック、第三者(GitHub など)からの Webhook、ヘルスチェック、静的ファイル配信、OTLP など。これらは規格どおりの HTTP を受ける。
- 参考実装: `RPoem`(`open_runo.admin.v1.Admin`)、`open-easy-web`(`server/src/connect.rs`、`proto/open_easy_web/admin/v1/admin.proto`)。
- ※ このリポジトリのコードが既に方針どおりかどうかは、各リポジトリの現状による。この節は方針の記録であり、コードの変更を意味しない。

### English
- **REST is being abolished. New APIs are not built as REST.** APIs called from browsers or `curl` use **Connect unary calls** (`POST /<package>.<Service>/<Method>`, `content-type: application/json`, JSON body); service-to-service calls use **gRPC / gRPC-web** (the same style as RPoem's admin API `open_runo.admin.v1.Admin`). Streaming only when it is actually needed.
- **Existing REST endpoints are migrated one by one, when they are touched.** The old REST route is removed once migrated. Until migration is finished they remain, but **no new ones are added**.
- **JSON is unified on RS-JSON**: reading with `from_str_secure` / `parse_secure` (size, depth and duplicate-key limits), writing with `rust_json::fast`. `prost` is not put into browser WASM (it would grow the binary).
- **Exceptions (shapes dictated by someone else's standard, not our own API)**: ACME, OAuth/OIDC callbacks, webhooks from third parties (e.g. GitHub), health checks, static file serving, OTLP, and so on. These accept plain HTTP as the standard requires.
- Reference implementations: `RPoem` (`open_runo.admin.v1.Admin`) and `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Note: whether the code in a given repository already follows this policy depends on that repository. This section records the policy; it does not mean the code has been changed.

### Deutsch (KI-Übersetzung, redaktionell überarbeitet; noch nicht von Muttersprachlern geprüft)
- **REST wird vollständig abgeschafft; neue APIs entstehen nicht mehr als REST.** APIs, die aus dem Browser oder per `curl` aufgerufen werden, verwenden **unäre Connect-Aufrufe** (`POST /<Paket>.<Service>/<Methode>`, `content-type: application/json`, JSON-Body). Zwischen Diensten kommen **gRPC bzw. gRPC-web** zum Einsatz, im selben Stil wie die Admin-API von RPoem (`open_runo.admin.v1.Admin`). Streaming wird erst ergänzt, wenn es tatsächlich gebraucht wird.
- **Bestehende REST-Endpunkte werden schrittweise umgestellt, und zwar immer dann, wenn man ohnehin an ihnen arbeitet.** Sobald ein Endpunkt umgestellt ist, wird die alte REST-Route entfernt. Bis zum Abschluss der Migration bleiben die übrigen bestehen, es werden aber **keine neuen mehr hinzugefügt**.
- **JSON wird einheitlich über RS-JSON verarbeitet**: Gelesen wird mit `from_str_secure` bzw. `parse_secure` (mit Obergrenzen für Größe, Verschachtelungstiefe und doppelte Schlüssel), geschrieben mit `rust_json::fast`. `prost` wird nicht in das Browser-WASM aufgenommen, da es die Datei vergrößern würde.
- **Ausnahmen (Schnittstellen, deren Form ein fremder Standard vorgibt und die nicht zu unserer eigenen API gehören)**: ACME, OAuth/OIDC-Callbacks, Webhooks von Drittanbietern (z. B. GitHub), Health-Checks, die Auslieferung statischer Dateien, OTLP und Ähnliches. Diese nehmen, wie vom jeweiligen Standard verlangt, gewöhnliches HTTP entgegen.
- Referenzimplementierungen: `RPoem` (`open_runo.admin.v1.Admin`) und `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Hinweis: Ob der Code eines einzelnen Repositorys diese Richtlinie bereits erfüllt, hängt vom jeweiligen Repository ab. Dieser Abschnitt dokumentiert lediglich die Richtlinie; er besagt nicht, dass der Code schon angepasst wurde.

### Русский (перевод выполнен с помощью ИИ и отредактирован; носителями языка пока не проверен)
- **От REST мы полностью отказываемся; новые API больше не создаются в стиле REST.** API, к которым обращаются из браузера или через `curl`, используют **унарные вызовы Connect** (`POST /<пакет>.<Service>/<Method>`, `content-type: application/json`, тело запроса — JSON). Для взаимодействия между сервисами применяются **gRPC и gRPC-web** — в том же стиле, что и административный API RPoem (`open_runo.admin.v1.Admin`). Потоковая передача данных добавляется лишь тогда, когда в ней действительно возникает необходимость.
- **Существующие REST-эндпоинты переводятся поэтапно — по мере того, как с ними приходится работать.** После перевода старый REST-маршрут удаляется. Пока миграция не завершена, оставшиеся эндпоинты сохраняются, но **новые не добавляются**.
- **Работа с JSON унифицирована на основе RS-JSON**: чтение — через `from_str_secure` или `parse_secure` (с ограничениями на размер, глубину вложенности и повторяющиеся ключи), запись — через `rust_json::fast`. `prost` в браузерный WASM не включается, поскольку это увеличило бы размер файла.
- **Исключения (интерфейсы, форму которых определяет чужой стандарт, а не наш собственный API)**: ACME, обратные вызовы OAuth/OIDC, вебхуки сторонних сервисов (например, GitHub), проверки работоспособности, раздача статических файлов, OTLP и тому подобное. Такие интерфейсы принимают обычный HTTP, как того требует соответствующий стандарт.
- Эталонные реализации: `RPoem` (`open_runo.admin.v1.Admin`) и `open-easy-web` (`server/src/connect.rs`, `proto/open_easy_web/admin/v1/admin.proto`).
- Примечание: соответствует ли код конкретного репозитория этой политике, зависит от самого репозитория. Данный раздел лишь фиксирует политику и не означает, что код уже изменён.

## API 方針の補足: 用語の整理と使い分け (2026-11-04)

### 日本語
**1つに統一するものではなく、別の層の話です。** 「REST の代わり」になるのは Connect・gRPC・GraphQL だけで、WASM は画面を作る技術です。

| 用語 | 何か | REST の代わりか |
|---|---|---|
| REST | URL と HTTP メソッドで操作を表す API の作り方 | 全廃する側 |
| **Connect** | `POST /サービス名/メソッド名` に JSON を送る形式。`curl` でもブラウザの `fetch` でも呼べる | はい(**採用**) |
| **gRPC** | 同じ「サービス/メソッド」の考え方を、バイナリ(protobuf)と HTTP/2 で行う形式。速く、ストリーミングも得意 | はい(**サービス同士に採用**) |
| gRPC-web | gRPC のブラウザ向けの変形版 | はい(必要なら) |
| GraphQL | 欲しい項目を問い合わせる形式 | 一部だけ(**問い合わせ(読み取り)専用**) |
| WASM | Rust をブラウザの中で動かす仕組み | いいえ(画面を作る技術) |

- **ブラウザの画面や `curl` から呼ぶ API は Connect**(POST、JSON を RS-JSON で読み書き)。ブラウザの WASM は素の gRPC を話せず、Connect なら `fetch` のままで、`prost` を足さずに済む(画面のサイズも増えない)。
- **サービス同士の通信(サーバー間、重い処理、ストリーミング)は gRPC。** 多くは Connect で足りるので、ストリーミングが必要になった所だけ gRPC に上げる。
- **GraphQL は、まとめて問い合わせたいときの読み取り専用。** 書き込み(操作)には使わない。
- **WASM は画面を作る技術として、そのまま使う。** 画面から呼ぶ API が Connect になっただけ。
- 外部の規格が形を決めるもの(ACME、OAuth のコールバック、第三者の Webhook、ヘルスチェック、静的ファイル、OTLP)は、規格どおりの HTTP のまま。
- **迷ったら Connect。**

### English
**These are not alternatives to unify; they sit at different layers.** Only Connect, gRPC and GraphQL can replace REST; WASM is a way to build the UI.

| Term | What it is | Replaces REST? |
|---|---|---|
| REST | API style that expresses operations through URLs and HTTP methods | The thing being abolished |
| **Connect** | `POST /Service/Method` with a JSON body; callable from `curl` and from a browser `fetch` | Yes (**adopted**) |
| **gRPC** | The same service/method idea over binary (protobuf) and HTTP/2; fast, good at streaming | Yes (**for service-to-service**) |
| gRPC-web | A browser-friendly variant of gRPC | Yes (if needed) |
| GraphQL | A query language: ask for exactly the fields you want | Partly (**read-only queries**) |
| WASM | Runs Rust inside the browser | No (a UI technology) |

- **APIs called from browser screens or `curl` use Connect** (POST, JSON read and written with RS-JSON). Browser WASM cannot speak plain gRPC; with Connect it stays a `fetch`, and `prost` is not needed (the binary does not grow).
- **Service-to-service calls (server to server, heavy work, streaming) use gRPC.** Connect is enough in most places; move a call to gRPC only where streaming is actually needed.
- **GraphQL is read-only**, for queries that gather several pieces of data. It is not used for writes (operations).
- **WASM stays as the way to build the UI.** The API it calls simply became Connect.
- Interfaces whose shape an outside standard dictates (ACME, OAuth callbacks, third-party webhooks, health checks, static files, OTLP) stay plain HTTP.
- **When in doubt, use Connect.**

### Deutsch (KI-Übersetzung, sprachlich überarbeitet; noch nicht von Muttersprachlern geprüft)
**Es geht nicht darum, eine einzige Technik auszuwählen – die Begriffe liegen auf unterschiedlichen Ebenen.** Als Ersatz für REST kommen nur Connect, gRPC und GraphQL in Frage; WASM dagegen ist eine Technik, mit der die Benutzeroberfläche gebaut wird.

| Begriff | Was ist das? | Ersatz für REST? |
|---|---|---|
| REST | Ein API-Stil, bei dem Operationen über URLs und HTTP-Methoden ausgedrückt werden | wird abgeschafft |
| **Connect** | `POST /Dienst/Methode` mit JSON im Body; aufrufbar mit `curl` ebenso wie mit `fetch` im Browser | ja (**gewählt**) |
| **gRPC** | Dasselbe Prinzip aus Dienst und Methode, aber über binäres protobuf und HTTP/2; schnell und gut für Streaming geeignet | ja (**zwischen Diensten**) |
| gRPC-web | Eine für den Browser angepasste Variante von gRPC | ja (bei Bedarf) |
| GraphQL | Abfragesprache, mit der man genau die benötigten Felder anfordert | teilweise (**nur für lesende Abfragen**) |
| WASM | Führt Rust-Code direkt im Browser aus | nein (Technik für die Oberfläche) |

- **APIs, die von Browseroberflächen oder per `curl` aufgerufen werden, verwenden Connect** (POST; JSON wird mit RS-JSON gelesen und geschrieben). WASM im Browser kann kein reines gRPC sprechen. Mit Connect bleibt es bei einem gewöhnlichen `fetch`, und `prost` ist nicht nötig – die WASM-Datei wird dadurch nicht größer.
- **Für die Kommunikation zwischen Diensten (Server zu Server, rechenintensive Aufgaben, Streaming) wird gRPC eingesetzt.** In den meisten Fällen reicht Connect aus; auf gRPC wird nur dort umgestellt, wo Streaming tatsächlich gebraucht wird.
- **GraphQL dient ausschließlich lesenden Abfragen**, wenn mehrere Informationen gebündelt abgefragt werden sollen. Für Schreibzugriffe (Operationen) wird es nicht verwendet.
- **WASM bleibt die Technik für die Oberfläche.** Geändert hat sich lediglich, dass die aufgerufene API nun auf Connect beruht.
- Schnittstellen, deren Form durch einen externen Standard festgelegt ist (ACME, OAuth-Callbacks, Webhooks von Drittanbietern, Health-Checks, statische Dateien, OTLP), bleiben gewöhnliches HTTP.
- **Im Zweifel: Connect.**

### Русский (перевод выполнен с помощью ИИ и литературно отредактирован; носителями языка пока не проверен)
**Это не варианты, из которых нужно выбрать один, а технологии разных уровней.** Заменить REST могут только Connect, gRPC и GraphQL; WASM же — это способ создания пользовательского интерфейса.

| Термин | Что это | Заменяет REST? |
|---|---|---|
| REST | Стиль построения API, при котором операции выражаются через URL и HTTP-методы | отменяется |
| **Connect** | `POST /Сервис/Метод` с телом в формате JSON; вызывается как из `curl`, так и из браузерного `fetch` | да (**выбран**) |
| **gRPC** | Тот же принцип «сервис — метод», но поверх двоичного формата protobuf и HTTP/2; работает быстро и хорошо подходит для потоковой передачи | да (**для связи между сервисами**) |
| gRPC-web | Адаптированный для браузера вариант gRPC | да (при необходимости) |
| GraphQL | Язык запросов: клиент запрашивает ровно те поля, которые ему нужны | частично (**только запросы на чтение**) |
| WASM | Позволяет выполнять код на Rust прямо в браузере | нет (технология для интерфейса) |

- **API, которые вызываются из браузерных интерфейсов или через `curl`, строятся на Connect** (POST; JSON читается и записывается через RS-JSON). Браузерный WASM не умеет работать с «чистым» gRPC. С Connect достаточно обычного `fetch`, а `prost` не требуется — размер WASM-файла не увеличивается.
- **Для обмена между сервисами (сервер — сервер, ресурсоёмкие задачи, потоковая передача) применяется gRPC.** В большинстве случаев достаточно Connect; на gRPC переходят только там, где потоковая передача действительно необходима.
- **GraphQL используется только для чтения**, когда нужно получить сразу несколько связанных данных. Для записи (операций) он не применяется.
- **WASM по-прежнему остаётся технологией для интерфейса.** Изменилось лишь то, что вызываемый им API теперь построен на Connect.
- Интерфейсы, форма которых задана внешним стандартом (ACME, обратные вызовы OAuth, вебхуки сторонних сервисов, проверки работоспособности, статические файлы, OTLP), остаются обычным HTTP.
- **Если есть сомнения — выбирайте Connect.**

## 補足: ストリーミングの対応状況 (2026-11-07)

### 日本語
- **server-streaming は対応済み**(`RPoem` の `open-runo-connect-*`、RPoem main `1570371`・`34cb595`)。Connect は `application/connect+json` のエンベロープ、gRPC / gRPC-web でも受ける。途中エラーは終端フレームで返し、件数・時間の上限、切断時の資源解放、実 TCP での `WatchEvents` 試験を通過。**VPS には未反映**。
- **使いどころ**: 変更の監視、進捗の逐次通知、長い生成の逐次返却など、サーバーから複数回返したい所。1回で済む呼び出しは従来どおり Connect の単純呼び出し。client-streaming / 双方向は、必要になってから。
- 独語・露語は未追記(日英のみ)。

### English
- **Server-streaming is supported** (`open-runo-connect-*` in RPoem, main `1570371` / `34cb595`): `application/connect+json` envelopes, also via gRPC / gRPC-web; mid-stream errors end with a terminal frame; item/time limits, resource release on disconnect, and a real-TCP `WatchEvents` test pass. **Not yet deployed to the VPS.**
- **When to use**: watching changes, progress updates, incremental results. One-shot calls stay plain Connect unary. Client-streaming / bidirectional only when needed.
- German and Russian not yet added.

## REST 全廃・Connect 移行の状況 (2026-11-07)

方針の正本は `aon-co-jp/runo` の `API-POLICY.md`。このリポジトリの要約は [`API-POLICY.md`](API-POLICY.md)。

- **移した(31本)**: 画面・外部クライアントが使う独自 API はすべて `POST /open_gitea.v1.Gitea/<Method>`(JSON、RS-JSON `parse_secure` でサイズ・深さ・重複キーを制限、エラーは `{"code","message"}`)へ。
  Repos(ListRepos/CreateRepo/GetReadme/GetReleases/ListWiki/GetWikiPage/GetTree/GetAccess/SetAccess)、Issues(ListIssues/CreateIssue/GetIssue/SetIssueStatus/UpdateIssueMetadata/CreateIssueComment)、
  Auth(RequestOtp/VerifyOtp/DemoLogin/Logout)、Groups(ListGroups/CreateGroup/DeleteGroup)、Accounts(ListAccounts/AddAccount/GetAccount/RemoveAccount/SetCreatePermission/RequestAccess/ListAccessRequests/DecideAccessRequest)、System(GetCapacity/GetPowerProfile)。
  旧 REST の経路(`/api/...`、`PUT /repos/:name`、`GET /repos`)は公開ルーターから削除済み。業務ロジック(認証・権限)は従来のハンドラを内部で共有する(`src/connect.rs` が橋渡し、対応表は `TABLE`)。
- **残した例外**: ① git smart HTTP(`info/refs`・`git-upload-pack`・`git-receive-pack`、Git の規格)、② `GET /healthz`、③ `/ui`(静的ファイル)。
  ④ **`GET /api/repos/:name/zip`・`GET /api/repos/:name/raw/*`**(2本): ブラウザが直接開く/リンクとして共有されるバイナリ配信で、`?token=` で認証する(方針の「ブラウザが直接開く GET」、副作用なし)。
- **呼び出し元も同時に変更**: WASM 画面(`web/src`、`static/open_gitea_web*` を再ビルド)、`static/index.html` のデモログイン(古い接頭辞 `/rgit` が残っていたため `/open-gitea` に修正)、
  [`RS-Sync`](https://github.com/aon-co-jp/RS-Sync) の open-gitea プロバイダ(`2aa17fb`)。open-github-backup / backup-to-discord-by-github に open-gitea の API 呼び出しは無かった。
- **試験**: `cargo test` 全37件成功(旧 REST が使えないこと、401/400/重複キー400/405/404 を新規テスト)。実サーバーを `curl` で確認。ブラウザで画面を開き、デモログインと `ListRepos`/`GetCapacity` が 200、白画面なし。
- **本番(VPS)へ反映済み(2026-11-07)**: WSL でリリースビルド(glibc 2.39)→ `/root/open-gitea` のバイナリと `static/` を入れ替え(バックアップは `/root/open-gitea-bin.bak.*`・`open-gitea-static.bak.*`、失敗時は自動ロールバック)。公開URLで `ListRepos` 200・旧 `/api/repos` 404・`/ui/` 200 を確認。VPS 上の `rs-sync` も Connect 対応版に入れ替え済み(open-gitea と同期するため)。VPS の git clone は未コミット変更(Cargo.lock)があるため `git pull` していない(バイナリとstaticのみ置換)。

## 再開用メッセージ / Resume message (2026-11-15、別アカウントで再開用 / for resuming on another account)

### 日本語
**到達点**: open-gitea の REST 全廃(Connect 化)は完了し、本番(VPS)へも反映済み(2026-11-07)。移した31本・例外(git smart HTTP・`/healthz`・`/ui`・`zip`/`raw` の GET)・試験結果は上の「REST 全廃・Connect 移行の状況」を参照。`cargo test` 全37件成功、実サーバー+ブラウザで確認済み。関連して `RS-Sync` の open-gitea プロバイダ(`2aa17fb`)も Connect 対応にして VPS の `rs-sync` を入れ替え済み。

**再開するリポジトリ**: `open-gitea`(作業用 clone は `F:\open-gitea-rest`。`F:\open-gitea` は未コミット変更があるため触らない)/ `RS-Sync`(`F:\RS-Sync-gitea`)/ メタ索引 `F:\runo`(別セッションが更新中。ここでは触らない)。

**未了・次の手**
1. **ログイン後の通し操作**: 管理者の OTP ログイン→リポジトリ作成→Issue/Wiki/アクセス設定を画面で通す(今回のブラウザ確認はデモログインまで。管理パネルはデモユーザーでは 401 が正常)。
2. **`/` が 404**: 画面は `/ui/` 配下の仕様。**2026-11-17 確認: 反映前のバイナリ(VPSのバックアップ)でも `/`=404・`/ui/`=404(新は `/ui/`=200)で、今回の変更による退行ではない**。**対応済み(2026-11-17、`ec68cb8`): `GET /` は相対リダイレクト(307)で `ui/` へ。本番反映済み(`easy-web.tokyo/open-gitea/` → `/open-gitea/ui/` が 200)。**
3. **RS-Sync の実同期**: VPS の `rs-sync` を Connect 対応版に入れ替えたが、open-gitea へ実際に同期が通る確認は未了(起動と HTTP 200 までは確認)。
4. **VPS の git clone** `/root/open-gitea` は未コミット変更(`Cargo.lock`)があり `git pull` していない。バイナリと `static/` だけ置換済み。必要なら整理を判断する。
5. 紹介ページ `webpage/index.html` は追加済み(`d71328e`)だが、`easy-web.tokyo/open-gitea` が稼働中のアプリのため VPS へは未配置(置き場所の判断待ち)。

**落とし穴**: ビルドは `F:\` 直下に `RS-JSON`・`RPoem`・`open-web-server`・`RS-SmartTCP`・`open-raid-z`・`open-cpu` が必要(パス依存)。WSL ビルドは `MSYS_NO_PATHCONV=1 wsl -d Ubuntu -- bash <script>`、VPS の glibc は 2.39。`cargo fmt --all` 禁止。VPS では**ビルドしない**。秘密(SMTP 等)は画面に出さない(`systemctl cat` は伏せて見る)。入れ替えのバックアップは VPS の `/root/open-gitea-bin.bak.*`・`/root/open-gitea-static.bak.*`・`/root/rs-sync-bin.bak.*`。

**そのまま貼り付ける再開用メッセージ**
> open-gitea の REST 全廃(Connect 化)は完了・本番反映済みです。`F:\open-gitea-rest`(open-gitea の clone)の `README.md` / `CLAUDE.md` / `PORTING.md` 末尾の「再開用メッセージ」を読み、未了(管理者ログイン後の通し操作、`/` が404の扱い、RS-Sync の open-gitea への実同期確認、VPS の clone の整理)から再開してください。`F:\runo` と `F:\open-gitea`(未コミット変更あり)は触らないこと。チャットは日本語のみ。

### English
**Where things stand**: abolishing REST in open-gitea (move to Connect) is done and deployed to production (VPS) on 2026-11-07. See "REST 全廃・Connect 移行の状況" above for the 31 migrated routes, the exceptions (git smart HTTP, `/healthz`, `/ui`, `zip`/`raw` GETs) and test results. `cargo test` passes 37/37; checked against a real server and in a browser. The `RS-Sync` open-gitea provider (`2aa17fb`) was also moved to Connect and the VPS `rs-sync` binary was swapped.

**Repositories to resume**: `open-gitea` (work clone `F:\open-gitea-rest`; do not touch `F:\open-gitea`, which has uncommitted changes) / `RS-Sync` (`F:\RS-Sync-gitea`) / the meta index `F:\runo` (another session is editing it; leave it alone).

**Open items / next steps**
1. **Authenticated end-to-end flow**: admin OTP login → create a repository → Issues / Wiki / access settings in the UI. (The browser check only covered demo login; the admin panels returning 401 for the demo user is expected.)
2. **`/` returns 404**: the UI is served under `/ui/` by design. **Checked 2026-11-17: the pre-deploy binary (VPS backup) also returns 404 for `/` (and for `/ui/`; the new one returns 200 for `/ui/`), so this is not a regression.** **Done 2026-11-17 (`ec68cb8`): `GET /` now returns a relative 307 to `ui/`; deployed (`easy-web.tokyo/open-gitea/` → `/open-gitea/ui/` returns 200).**
3. **RS-Sync real sync**: the VPS `rs-sync` was swapped to the Connect-aware build, but an actual sync into open-gitea has not been verified (only startup and HTTP 200).
4. **VPS git clone** `/root/open-gitea` has an uncommitted change (`Cargo.lock`), so `git pull` was not run; only the binary and `static/` were replaced. Decide whether to tidy it.
5. The intro page `webpage/index.html` exists (`d71328e`) but is not deployed to the VPS because `easy-web.tokyo/open-gitea` is the running app (needs a placement decision).

**Pitfalls**: the build needs `RS-JSON`, `RPoem`, `open-web-server`, `RS-SmartTCP`, `open-raid-z` and `open-cpu` next to the repo under `F:\` (path dependencies). WSL builds: `MSYS_NO_PATHCONV=1 wsl -d Ubuntu -- bash <script>`; the VPS glibc is 2.39. No `cargo fmt --all`. Never build on the VPS. Never print secrets (SMTP etc.; view `systemctl cat` with secrets hidden). Rollback backups on the VPS: `/root/open-gitea-bin.bak.*`, `/root/open-gitea-static.bak.*`, `/root/rs-sync-bin.bak.*`.

**Paste-ready resume message**
> Abolishing REST in open-gitea (move to Connect) is finished and deployed. Read the "再開用メッセージ / Resume message" section at the end of `README.md` / `CLAUDE.md` / `PORTING.md` in `F:\open-gitea-rest` (the open-gitea clone) and resume from the open items: the authenticated end-to-end flow, the `/` 404 handling, verifying a real RS-Sync → open-gitea sync, and tidying the VPS clone. Do not touch `F:\runo` or `F:\open-gitea` (uncommitted changes). Chat in Japanese only.

## 2026-11-23 現状 / Status (日本語・English)
**日本語**: 本番確認済み。`/open-gitea/` は307で `ui/` へ、`/ui/` 200、旧 `/api/repos` 404、Connect `ListRepos` 200。VPSの `open-gitea`・`rs-sync` は active、直近2日のエラー/panic 0。依存は base64 0.23 まで更新済み(`d223513`)、`docs-latest` のCIは成功。**未了**: ログイン後の管理操作の通し(所有者のメールOTPが必要)、RS-Syncから実際の同期、VPSの `/root/open-gitea` クローンの整理(分岐の可能性、`git pull` しない・要確認)、紹介ページの置き場所の判断。再開するリポジトリ: `open-gitea`・`RS-Sync`・`runo`。
**English**: Verified in production: `/open-gitea/` returns 307 to `ui/`, `/ui/` 200, old `/api/repos` 404, Connect `ListRepos` 200. VPS `open-gitea` and `rs-sync` are active with 0 errors/panics in 2 days. Dependencies are updated through base64 0.23 (`d223513`) and the `docs-latest` CI passes. **Open**: authenticated admin end-to-end (needs the owner's e-mail OTP), a real RS-Sync sync, tidying the VPS `/root/open-gitea` clone (may have diverged; do not `git pull`, ask first), and deciding where the intro page lives. Repos to resume: `open-gitea`, `RS-Sync`, `runo`.

## Versionless API の方針 / Versionless API policy (2026-11-25)
**日本語**: このリポジトリのAPIは **Versionless**(URL・パッケージ名に `v1` 等を付けず、互換性を壊さず足すだけで進化させる)。欄は足すだけ・足す欄は省略可能・知らない欄は無視・名前変更は新名を足して旧を非推奨に(期限は既定で6か月以上、使用0を確認してから削除)・enumは未知の値を許容・安全上の緊急修正は例外。既存の `.v1` は呼び出し側を壊さないよう当面残し、版なしの別名を追加して段階的に畳む。詳細・出典は [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md) 末尾。適用はこれから順に行う。
**English**: This repository's APIs are **Versionless**: no `v1` in URLs or package names; evolve by adding only, without breaking compatibility. Only add fields, new fields are optional, ignore unknown fields, rename by adding the new name and deprecating the old (default deadline 6 months or more, remove only after confirming zero use), tolerate unknown enum values, emergency security fixes are the exception. Existing `.v1` names stay for now so callers do not break; a versionless alias is added and `.v1` is retired in stages. Details and sources: the end of [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md). Rollout is step by step.

## 2026-11-26 Versionless 別名 / Versionless alias
**日本語**: Versionless API 方針に沿い、版なしの `POST /open_gitea.Gitea/<Method>` を追加しました(`.v1` は呼び出し側を壊さないため当面残し、段階的に畳みます)。本番反映は未実施。
**English**: Following the Versionless API policy, `POST /open_gitea.Gitea/<Method>` (no version) was added; `.v1` stays for now and will be retired in stages. Not yet deployed to production.

## 2026-11-26 版なし別名を本番へ反映 / Versionless alias deployed
**日本語**: `a3bceb5` を WSL Ubuntu-24.04(glibc 2.39、検査OK)でビルドし、VPS の open-gitea を入れ替えました。確認: 版なし `/open_gitea.Gitea/ListRepos` 200、`.v1` 200、旧 `/api/repos` 404、公開URL `/open-gitea/` 307・`/ui/` 200、エラーログ0。旧版は `open-gitea.before-versionless-20261126`(戻すときはこれを元の名前へ戻して再起動)。
**English**: `a3bceb5` was built in WSL Ubuntu-24.04 (glibc 2.39, check OK) and swapped into the VPS. Verified: versionless `/open_gitea.Gitea/ListRepos` 200, `.v1` 200, old `/api/repos` 404, public `/open-gitea/` 307 and `/ui/` 200, error log 0. Rollback: restore `open-gitea.before-versionless-20261126` and restart.

## 2026-11-26 `.v1` を削除・本番反映と再開用メッセージ / `.v1` removed, deployed, and resume message
**日本語**: ユーザー指示で `.v1` を猶予なしに削除し、Connect の入口は版なし `POST /open_gitea.Gitea/<Method>` だけにしました(`.v1` が404になる試験を追加、テスト全成功)。呼び出し側の RS-Sync(`src/provider.rs`)も版なしへ直し、**先に RS-Sync を、次に open-gitea を**WSL Ubuntu-24.04(glibc 2.39、検査OK)でビルドしてバックアップ付きで本番入れ替えしました(旧版 `rs-sync.before-v1del-20261126`・`open-gitea.before-v1del-20261126`)。実測: 版なし ListRepos 200、`.v1` 404、旧 `/api/repos` 404、healthz 200、`/open-gitea/ui/` 200、`rs-sync`・`rs-sync-demo`・`open-gitea` active、エラーログ0。**未了**: ログイン後の管理操作の通し(所有者のメールOTPが要る)、RS-Sync から実際の同期の確認(トークンが要る)、VPS の `/root/open-gitea` クローンの整理(分岐の可能性、`git pull` しない・要確認)、紹介ページの置き場所の判断。
**再開用メッセージ(別アカウントでそのまま貼り付け)**: 前の続きです。`open-gitea`(作業は `F:\open-gitea-rest`、`F:\open-gitea` は触らない)と `RS-Sync`(`F:\RS-Sync-gitea`)の README/CLAUDE/PORTING 末尾「2026-11-26」を読んでから、未了(上記)を確認なしで進めてください。決まり: 新しいRESTは作らない(Connectのみ・版なし)、秘密は表示しない、VPSは配備と確認だけ(ビルドは WSL `Ubuntu-24.04`+`check-glibc.sh`、バックアップ付き)、実機で確認してから完了と書く、返答は日本語のみ、`git pull` ではなく `fetch`+`merge --ff-only`。
**English**: At the user's instruction `.v1` was removed with no grace period; the only Connect entrance is the versionless `POST /open_gitea.Gitea/<Method>` (a test that `.v1` returns 404 was added; all tests pass). The caller RS-Sync (`src/provider.rs`) was switched to the versionless path too, and **RS-Sync first, then open-gitea** were built in WSL Ubuntu-24.04 (glibc 2.39, check OK) and swapped into production with backups (`rs-sync.before-v1del-20261126`, `open-gitea.before-v1del-20261126`). Measured: versionless ListRepos 200, `.v1` 404, old `/api/repos` 404, healthz 200, `/open-gitea/ui/` 200, `rs-sync`, `rs-sync-demo` and `open-gitea` active, error log 0. **Open**: authenticated admin end-to-end (needs the owner's e-mail OTP), a real RS-Sync sync (needs tokens), tidying the VPS `/root/open-gitea` clone (may have diverged; do not `git pull`, ask first), and deciding where the intro page lives.
**Resume message (paste as is on another account)**: Continuing from before. Read the "2026-11-26" section at the end of README/CLAUDE/PORTING in `open-gitea` (work in `F:\open-gitea-rest`; do not touch `F:\open-gitea`) and `RS-Sync` (`F:\RS-Sync-gitea`), then work through the open items above without asking. Rules: no new REST (Connect only, versionless), never print secrets, VPS only for deploy and verification (build in WSL `Ubuntu-24.04` + `check-glibc.sh`, with backups), verify on real systems before saying done, reply in Japanese only, use `fetch` + `merge --ff-only`, never `git pull`.


## 2026-11-26 x-tenant と呼び出し側のConnect化 / x-tenant and Connect callers
**日本語**: 版なし `ListRepos` が認証なしで200を返す件をコードで確認しました。**仕様どおりで不具合ではありません**: `list_repos`(`src/main.rs`)は、管理者なら全件、それ以外は各リポジトリのアクセス設定で閲覧が許される(`public`、またはグループトークン一致)ものだけを返します。本番で認証なしに呼ぶと、61リポジトリに対して `[]`(公開設定のものが無いため)で、フィルターが効いていることを実測しました。コード変更・本番入れ替えはしていません。
**English**: Checked in code whether versionless `ListRepos` returning 200 without auth is a bug. **It is by design**: `list_repos` (`src/main.rs`) returns everything to the admin and, otherwise, only repositories whose access config allows viewing (`public`, or a matching group token). In production an unauthenticated call returns `[]` for 61 repositories (none is public), so the filter works. No code change or deploy.

## 完成まで作り切る方針 / Finish everything policy (2026-11-27)
**日本語**: 全リポジトリで、**未確認は自動で確認し、未実施は実施し、未了は完成させる**(確認を求めず進める)。使用頻度が低いと判断される機能や、**1から作り直す大規模開発になる内容でも、やめずに最後まで開発・TEST・DEBUGする**(別の方式で済ませない、後回しにしない)。進め方: 調査(英語・日本語の検索とGitHub) → 設計 → 実装 → 実機/実データで確認 → 失敗は原因を直して再試験 → README・CLAUDE・PORTING・POLICY を日英で更新 → push。「できた」と書くのは実測した範囲だけ、確認できなかった所は「未確認」と正直に書く。例外(確認を取る): 元に戻せない削除、秘密の公開、所有者の認証・決済・実機操作が要るもの、利用者のシステム設定の変更。
**English**: In every repository, **verify what is unverified, do what is not yet done, and finish what is unfinished** automatically, without asking. Even features that look rarely used, or work that means **a large rewrite from scratch, are developed, tested and debugged to the end** (no substituting another approach, no postponing). Method: research (English and Japanese search plus GitHub) -> design -> implement -> verify on real devices or data -> fix causes and retest on failure -> update README, CLAUDE, PORTING and POLICY in Japanese and English -> push. Write "done" only for what was measured, and say "unverified" honestly for the rest. Exceptions that still need confirmation: irreversible deletions, publishing secrets, anything needing the owner's authentication, payment or real-device actions, and changes to the user's system settings.

## 2026-12-05 Windows インストーラー / Windows installer

**日本語**: リリースの CI が Windows 用 `.exe` インストーラーを作るようにしました。既存のリリースには未添付で、インストールの実機試験は未実施です。(管理者権限が必要なため)同じ AppId(製品識別子)を保つので、新しい版を入れると旧版はその場で置き換わります。アンインストールは `{app}` フォルダーごと消さず、利用者のデータと設定を残します。

**English**: The release CI now builds a Windows `.exe` installer. It is not attached to existing releases and has not been install-tested. (needs administrator rights) The AppId (product id) is stable, so installing a newer version replaces the old one in place. Uninstall no longer deletes the whole app folder, so user data and settings are kept.
