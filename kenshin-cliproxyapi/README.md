# CLI Proxy API for Umbrel

[公式 Docker イメージ](https://help.router-for.me/docker/docker.html) を使う非公式パッケージです。リクエストは設定した外部の AI サービスに送信されます。各サービスの利用条件と料金を確認してください。

## 初回設定

1. Umbrel で CLI Proxy API のアプリ用パスワードを確認し、アプリを開きます。初回は管理画面をダウンロードするため、表示されない場合は少し待って再読み込みしてください。
2. 管理画面の管理キーにアプリ用パスワードを入力します。接続先 URL を求められた場合は `http://umbrel.local:8317` を指定します。ホスト名が異なる場合は読み替えてください。
3. 管理画面で利用する AI サービスの API キーを登録するか、OAuth でログインします。認証後に localhost への接続が失敗した場合は、ブラウザのアドレスバーからリダイレクト先 URL 全体をコピーし、管理画面のコールバック欄に貼り付けてください。
4. 管理画面の API キー一覧から、初回起動時に生成されたクライアント用キーをコピーします。OpenAI 互換クライアントの API キーに設定し、ベース URL を `http://umbrel.local:8317/v1` にします。

## 接続確認

同じネットワークの端末で、環境変数 `CLI_PROXY_API_KEY` にクライアント用キーを設定して実行します。

```sh
curl -fsS http://umbrel.local:8317/v1/models \
  -H "Authorization: Bearer ${CLI_PROXY_API_KEY}"
```

接続先を登録する前は空の一覧が返ります。401 が返る場合は、クライアント用キーを確認してください。

[公式の Compose 手順](https://help.router-for.me/docker/docker-compose.html) と同様に、umbrelOS の「設定」→「詳細設定」→「ターミナル」で CLI Proxy API の server を選び、ログインすることもできます。Codex のデバイス認証を使う例です。

```sh
/CLIProxyAPI/CLIProxyAPI -config /data/config.yaml -no-browser --codex-device-login
```

## 公開範囲とデータ

- 公開ポートは 8317 のみです。OAuth 用の追加ポートは公開しません。Umbrel のログインを省略するため、管理キーとクライアント用キーを秘密にし、API キーをすべて削除しないでください。HTTP 通信は暗号化されないため、信頼できる LAN 内でのみ使用してください。
- 作業ディレクトリを `/data` に変更し、設定と API キー（`config.yaml`）、認証情報（`auths/`）、プラグイン（`plugins/`）をアプリの `data/` に保存します。バックアップ時はアプリを停止し、ディレクトリ全体を安全に保管してください。
- 初回起動時と旧版からの更新時に動作ログのファイル保存を有効にします。標準の保存先は `/data/auths/logs/main.log` です。合計サイズの上限は既存の正の設定値を維持し、それ以外は 100 MB に設定します。上限を超えると古いログから削除されます。以後は管理画面での変更が保持されます。リクエスト・応答本文の記録は初期設定では無効です。
