# ChromeのPrompt APIを利用したローカルAIチャットアプリ

Chrome内蔵のGemini NanoをPrompt API経由で利用する、単一HTMLファイルのチャットアプリです。

## お試し(ここからでもAIはローカル動作します)

https://silica.github.io/LocalChat/

## Requirements

- PC版Google Chrome
- Prompt API

## 使い方

- index.htmlをChromeで開くだけ
- 会話は端末内で処理され、モデルがダウンロード済みならオフラインでも動作

## 機能

### 応答の自動読み上げ(Web Speech API)

- ヘッダーの「読み上げ」ボタンでON/OFFを切り替え（設定は保存されます）
- AIのストリーミング応答に合わせて、文単位で順次読み上げます
- コードブロックは読み上げ対象から除外
- 各AIメッセージの「読み上げ」ボタンで個別に再生／停止できます

### 画像・音声認識対応

- 音声入力はGPUが必須

### 複数のセッションの切り替え

- サイドバーで会話の作成・切り替え・削除
- 任意のAI応答からの「分岐」で会話を複製
