# nuigurumi-voice

ベイマックスのぬいぐるみに ATOM Echo S3R（M5Stack）を仕込んで、Gemini と音声で話せるようにする個人プロジェクト。

## 構成

```
ベイマックス（ATOM Echo S3R） ──WebSocket──▶ 音声サーバー ──▶ Gemini API
   マイク＋スピーカー              音声認識／読み上げ／人格プロンプト
```

- デバイス側ファームウェアは Xiaozhi（小智）のビルド済みファーム（atom-echos3r 対応）を使う。中身は作らない
- 頭脳は Gemini API。API キーはサーバー側の設定にだけ置き、ファームには埋め込まない

## 二段構えの計画

### 第1段：ローカル版（まず「喋った」を取る）— ✅ 2026-12-07 完了

日本語でベイマックスとして会話できるところまで到達。詰まった所は `stage1-local/SETUP.md` の「詰まった所」に記録。

- サーバーはオープンソースの [xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)（Python）を Mac で動かす
- LLM は同サーバー標準搭載の Gemini アダプタ（type: gemini）を使う
- 音声認識はローカルの SenseVoice（日本語対応）、読み上げは Edge TTS の日本語音声
- 設定の雛形と手順は `stage1-local/`

### 第2段：Cloudflare Workers 版（作り直し）

- Xiaozhi プロトコル（WebSocket 音声ストリーミング＋OTA 応答）を Workers + Durable Objects で自作する
- 音声認識は Workers AI の Whisper に置き換え、頭脳は Gemini のまま
- ローカル版と比較して、応答速度・詰まった所・コストを `stage2-workers/` に記録する

## セキュリティ

- 実際の API キーを書いた設定ファイル（`data/.config.yaml` の実物）はこのリポにコミットしない（.gitignore 済み）
- リポに置くのはキーのプレースホルダ入りの雛形だけ
