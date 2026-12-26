# Supermemory Local for Umbrel

[Supermemory Local](https://supermemory.ai/docs/self-hosting/docker) の公式 Docker イメージを使った非公式パッケージです。最大 10,000 件の文書を保存できます。

## 初回設定

1. Umbrel のアプリストアから Ollama と Supermemory をインストールします。
2. umbrelOS の「設定」→「詳細設定」→「ターミナル」で Ollama を開き、`ollama pull qwen3:4b-instruct` を実行します。数 GB の空き容量が必要です。取得後は `ollama list` でモデル名を確認できます。
3. 同じターミナルのアプリ選択で Supermemory を開き、`cat /data/api-key` を実行します。
4. Umbrel から Supermemory を開き、**Memory** タブに手順 3 のキーを入力します。テキストを登録し、処理完了後に検索してください。初回は多言語モデルのダウンロードに時間がかかります。

## 接続と保存先

- 画面は Umbrel の認証プロキシ経由でポート 6767 に公開されます。Umbrel 内の同じ Docker ネットワークから SDK を使う場合、ベース URL は `http://kenshin-supermemory_server_1:6767` です。認証には手順 3 のキーを使います。
- テキストの抽出には Ollama、検索用の埋め込みには `Xenova/multilingual-e5-small`（384 次元）を使用します。テレメトリは無効です。Web ページや PDF の取り込みに必要な外部 API キーは設定していません。
- 信頼できるネットワーク内で使用してください。Ollama 自体の API は認証なしで利用できます。
- アプリの `data/` には文書、API キー、暗号化用の鍵、モデルキャッシュが含まれます。バックアップ時はアプリを停止し、ディレクトリ全体を安全な場所に保存してください。
