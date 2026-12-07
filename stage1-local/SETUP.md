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

## 5. 実績（2026-12-07 完了）

- conda 環境（Python 3.10）で `python app.py` 起動。SenseVoiceSmall は modelscope から取得
- デバイス（atom-echos3r、FW 2.6.0）が自前サーバーへ OTA 取得→WebSocket 接続→日本語の音声認識（FunASR）→Gemini 応答→EdgeTTS 再生まで成立
- 起動し直し手順：`main/xiaozhi-server` で conda 環境を有効化→`ipconfig getifaddr en0` で IP を確認（変わっていれば data/.config.yaml の IP を書き換え）→`python app.py`→デバイスを抜き挿し

## 6. 詰まった所（2026-12-07 実測）

- **OTA URL の保存が反映されない**：macOS の接続アシスタント（キャプティブ画面）で Advanced タブを保存しても値が残らないことがある。実ブラウザ（Chrome）で `http://192.168.4.1` を開いて保存し、再読み込みで値が残ることを確認する
- **設定モードに入れない**：接続先 Wi-Fi（テザリング）が生きていると通常モードに入ってしまう。テザリング OFF で電源を入れ直すと設定モードに留まる。前面ボタン3回クリックでも入れる
- **iPhone テザリングは ESP32 から見えにくい**：「設定＞インターネット共有」の画面を開いている間が最も見つけやすい
- **起動順序**：デバイスは起動時に OTA を取りに行く。サーバー（Mac）が先に正しい IP で待ち受けていないと取得に失敗し、公式サーバーにつないで Verification code を要求してくる（＝自前サーバーに来ていないサイン）
- **Gemini の道具スキーマエラー**：`Unknown field for Schema: minimum`。Intent を `nointent` にして回避（config.template.yaml 参照）
- **Gemini の timeout 引数エラー**：`GenerativeModel.generate_content() got an unexpected keyword argument 'timeout'`。上流 `core/providers/llm/gemini/gemini.py` の `timeout=self.timeout,` を `request_options={"timeout": self.timeout},` に書き換える（google.generativeai の版違い。上流を更新したら再確認）
- **返答が中国語になる**：TTS の `language` 未設定が原因（SETUP の config 参照）。EdgeTTS の日本語音声が中国語文を漢字読みして「われすけてき」みたいになる
- **YAML の全角スペース**：日本語入力のまま字下げすると全角スペースが混ざって読み込みエラーになる
