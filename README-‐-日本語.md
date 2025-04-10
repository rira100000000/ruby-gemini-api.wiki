# Ruby-Gemini

GoogleのGemini API用Rubyクライアントライブラリです。このgemは、Geminiの生成AI機能と対話するためのシンプルで直感的なインターフェースを提供し、他のAIクライアントライブラリと同様のパターンに従っています。

このプロジェクトは[ruby-openai](https://github.com/alexrudall/ruby-openai)に触発されており、GeminiのAIモデルを扱うRuby開発者に、使い慣れた一貫性のある体験を提供することを目指しています。

## 特徴

- Geminiモデルによるテキスト生成
- 会話履歴を含むチャット機能
- リアルタイムテキスト生成のためのストリーミングレスポンス
- 音声文字起こし機能
- チャットアプリケーション用のスレッドとメッセージ管理
- AIタスク実行のためのRuns管理

## インストール

アプリケーションのGemfileに以下の行を追加します：

```ruby
gem 'ruby-gemini'
```

そして以下を実行します：

```bash
$ bundle install
```

または自分でインストールします：

```bash
$ gem install ruby-gemini
```

## クイックスタート

### テキスト生成

```ruby
require 'gemini'

# APIキーでクライアントを初期化
client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# テキストを生成
response = client.generate_content(
  "Rubyプログラミング言語の主な特徴は何ですか？",
  model: "gemini-2.0-flash-lite"
)

# 生成されたコンテンツにアクセス
if response["candidates"] && !response["candidates"].empty?
  text = response["candidates"][0]["content"]["parts"][0]["text"]
  puts text
end
```

### ストリーミングテキスト生成

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# レスポンスをリアルタイムでストリーミング
client.generate_content_stream(
  "Rubyが大好きなプログラマーについての物語を教えて",
  model: "gemini-2.0-flash-lite"
) do |chunk|
  print chunk
  $stdout.flush
end
```

### チャット会話

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# 会話コンテンツを作成
contents = [
  { role: "user", parts: [{ text: "こんにちは、Rubyについて学ぶことに興味があります。" }] },
  { role: "model", parts: [{ text: "素晴らしいですね！Rubyは動的で解釈型の言語で..." }] },
  { role: "user", parts: [{ text: "Rubyが他の言語と異なる点は何ですか？" }] }
]

# 会話履歴を含むレスポンスを取得
response = client.chat(parameters: {
  model: "gemini-2.0-flash-lite",
  contents: contents
})

# レスポンスを処理
if response["candidates"] && !response["candidates"].empty?
  puts response["candidates"][0]["content"]["parts"][0]["text"]
end
```

### システム指示の使用

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# モデルの動作に関するシステム指示を設定
system_instruction = "あなたは簡潔なコード例を提供するRubyプログラミングの専門家です。"

# チャットでシステム指示を使用
response = client.chat(parameters: {
  model: "gemini-2.0-flash-lite",
  system_instruction: { parts: [{ text: system_instruction }] },
  contents: [{ role: "user", parts: [{ text: "Rubyで簡単なWebサーバーを書くにはどうすればいいですか？" }] }]
})

puts response["candidates"][0]["content"]["parts"][0]["text"]
```

### 音声文字起こし

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# 音声ファイルを文字起こし（注：直接アップロードの場合、ファイルサイズ制限は20MB）
response = client.audio.transcribe(
  parameters: {
    model: "gemini-1.5-flash",
    file: File.open("audio_file.mp3", "rb"),
    language: "ja",
    content_text: "この音声クリップを文字起こししてください"
  }
)

puts response["text"]
```

20MBを超える音声ファイルの場合、`files.upload`メソッドを使用する必要があります：

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# 大きな音声ファイルをアップロード
file = File.open("path/to/audio.mp3", "rb")
upload_result = client.files.upload(file: file)
# レスポンスからファイルURIと名前を取得
file_uri = upload_result["file"]["uri"]
file_name = upload_result["file"]["name"]

# ファイルURIを使用して文字起こしを行う
response = client.audio.transcribe(
  parameters: {
    model: "gemini-1.5-flash",
    file_uri: file_uri,
    language: "ja"
  }
)

puts response["text"]

# 必要に応じて、使用後にファイルを削除
client.files.delete(name: file_name)
```

より詳細な例については、gemに含まれている`demo/file_audio_demo.rb`ファイルを参照してください。

## 高度な使用法

### スレッドとメッセージ

このライブラリは、他のAIプラットフォームと同様のスレッドとメッセージの概念をサポートしています：

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# 新しいスレッドを作成
thread = client.threads.create(parameters: { model: "gemini-2.0-flash-lite" })
thread_id = thread["id"]

# スレッドにメッセージを追加
message = client.messages.create(
  thread_id: thread_id,
  parameters: {
    role: "user",
    content: "Ruby on Railsについて教えてください"
  }
)

# スレッドでランを実行
run = client.runs.create(thread_id: thread_id)

# スレッド内の全メッセージを取得
messages = client.messages.list(thread_id: thread_id)
puts "\nスレッド内の全メッセージ:"
messages["data"].each do |msg|
  role = msg["role"]
  content = msg["content"].map { |c| c["text"]["value"] }.join("\n")
  puts "#{role.upcase}: #{content}"
end
```

### 設定

カスタムオプションでクライアントを設定します：

```ruby
require 'gemini'

# グローバル設定
Gemini.configure do |config|
  config.api_key = ENV['GEMINI_API_KEY']
  config.uri_base = "https://generativelanguage.googleapis.com/v1beta"
  config.request_timeout = 60
  config.log_errors = true
end

# またはクライアントごとの設定
client = Gemini::Client.new(
  ENV['GEMINI_API_KEY'],
  {
    uri_base: "https://generativelanguage.googleapis.com/v1beta",
    request_timeout: 60,
    log_errors: true
  }
)

# カスタムヘッダーを追加
client.add_headers({"X-Custom-Header" => "value"})
```

## デモアプリケーション

このgemには、その機能を示すいくつかのデモアプリケーションが含まれています：

- `demo/demo.rb` - 基本的なテキスト生成とチャット
- `demo/stream_demo.rb` - ストリーミングテキスト生成
- `demo/audio_demo.rb` - 音声文字起こし

デモの実行方法：

各種demoファイルの`_ja`を取ると英語版デモが起動します。
例: `ruby demo/demo.rb`

```bash
# 基本的なチャットデモ
ruby demo/demo_ja.rb

# ストリーミングチャットデモ
ruby demo/stream_demo_ja.rb

# 音声文字起こし
ruby demo/audio_demo_ja.rb path/to/audio/file.mp3

# 音声ファイルが20MBを超える場合
ruby demo/file_audio_demo_ja.rb path/to/audio/file.mp3
```

## モデル

このライブラリは、さまざまなGeminiモデルをサポートしています：

- `gemini-2.0-flash-lite`
- `gemini-2.0-flash`
- `gemini-2.0-pro`
- `gemini-1.5-flash`

## 要件

- Ruby 3.0以上
- Faraday 2.0以上
- Google Gemini APIキー

## 貢献

1. フォークする
2. フィーチャーブランチを作成する（`git checkout -b my-new-feature`）
3. 変更をコミットする（`git commit -am 'Add some feature'`）
4. ブランチにプッシュする（`git push origin my-new-feature`）
5. 新しいプルリクエストを作成する

## ライセンス

このgemは[[MITライセンス](https://opensource.org/licenses/MIT)](https://opensource.org/licenses/MIT)の条件に基づくオープンソースとして利用できます。