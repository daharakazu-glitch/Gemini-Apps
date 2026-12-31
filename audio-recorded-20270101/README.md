# 収録済み英語音声（2027年1月版）

対象：`happy-speaking.html` と `irregular-verbs.html`

英語のお手本は米国英語のAI合成音声です。Kokoro-82M v1.0（af_heart）を用いて、固定の学習内容を事前に合成し、MP3形式で保存しています。音声を再生するだけならAIサービスへの認証や外部AIへの送信は不要です。音声認識は小学生向けアプリ内で任意に許可した場合だけ利用します。

HTMLを自分の環境に複製する場合は、この `audio-recorded-20270101/` フォルダをHTMLと同じ階層に置いてください。英語の文章・単語を変更した場合、対応する音声も追加する必要があります。

- モデル: [hexgrad/Kokoro-82M v1.0](https://huggingface.co/hexgrad/Kokoro-82M)
- モデルライセンス: Apache-2.0
- 合成ライブラリ: [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx)
- Voice: af_heart（米国英語）、モノラル MP3 24 kHz / 48 kbps

合成された音声のみを配信し、モデルやAPIキーはこのリポジトリに含めていません。
