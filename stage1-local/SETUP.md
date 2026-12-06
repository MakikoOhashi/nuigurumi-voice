# 第1段セットアップ手順（ローカル版）

## 0. 前提

- ATOM Echo S3R（購入済み）と USB-C ケーブル
- Mac（サーバーを動かす。Docker か Python 環境）
- 既存の Gemini API キー
- 自宅 Wi-Fi（デバイスと Mac が同じネットワークにいること）

## 1. ファームウェアを焼く

1. Xiaozhi 公式の Web フラッシャー（xiaozhi.me のデバイス書き込みページ）か GitHub Releases のビルド済みファームから、ボード種別 **atom-echos3r** 用を選ぶ
2. USB-C で Mac と接続して書き込む
3. 起動後、デバイスが設定用 Wi-Fi を出すので、スマホ/PC からつないで自宅 Wi-Fi の SSID とパスワードを入れる

## 2. サーバーを Mac で起動する

最小構成（Docker）:

```bash
git clone https://github.com/xinnan-tech/xiaozhi-esp32-server.git
cd xiaozhi-esp32-server/main/xiaozhi-server
# ASR モデル（SenseVoiceSmall の model.pt、約900MB）を
# リポジトリの Deployment 手順に従って models/SenseVoiceSmall/ に配置
mkdir -p data
# このリポの stage1-local/config.template.yaml を data/.config.yaml にコピーし、
# API キーと Mac の LAN IP を埋める
docker compose up -d   # 手順の詳細は上流リポジトリの docs を正とする
```

起動ログに WebSocket アドレス（ws://<LAN IP>:8000/xiaozhi/v1/）と OTA アドレス（http://<LAN IP>:8003/xiaozhi/ota/）が出る。

## 3. デバイスを自前サーバーに向ける

1. デバイスを再起動して設定モードに入る（または起動直後の設定 Wi-Fi から設定ページを開く）
2. 「詳細設定」タブで OTA URL に `http://<MacのLAN IP>:8003/xiaozhi/ota/` を入れて保存
3. 再起動すると自前サーバーに接続しにいく。サーバーログにデバイスの接続が出れば成功

## 4. 動作確認

- ウェイクワード or ボタンで話しかけて、日本語で返事が返れば第1段完了
- 詰まった所・応答速度の体感を `../stage2-workers/comparison.md` の比較メモに残す（第2段の材料）
