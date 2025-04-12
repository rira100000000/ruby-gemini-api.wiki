# Ruby-Gemini

Google の Gemini API のための Ruby クライアントライブラリです。このgemは、Gemini の生成 AI 機能を操作するためのシンプルで直感的なインターフェースを提供し、他の AI クライアントライブラリと同様のパターンに従っています。

このプロジェクトは [ruby-openai](https://github.com/alexrudall/ruby-openai) に触発されており、Gemini の AI モデルを使用する Ruby 開発者に親しみやすく一貫性のある体験を提供することを目指しています。

## 機能

- Gemini モデルによるテキスト生成
- 会話履歴を持つチャット機能
- リアルタイムテキスト生成のためのストリーミングレスポンス
- 音声文字起こし機能
- チャットアプリケーション用のスレッドとメッセージ管理
- AI タスク実行のための Runs 管理
- 生成されたコンテンツへの簡単なアクセスのための便利な Response オブジェクト

## インストール

アプリケーションの Gemfile に次の行を追加します：

```ruby
gem 'ruby-gemini'
```

そして、次を実行します：

```bash
$ bundle install
```

または、自分でインストールする場合は次のようにします：

```bash
$ gem install ruby-gemini
```

## クイックスタート

### テキスト生成

```ruby
require 'gemini'

# API キーでクライアントを初期化
client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# テキストを生成
response = client.generate_content(
  "Rubyプログラミング言語の主な特徴は何ですか？",
  model: "gemini-2.0-flash-lite"
)

# Response オブジェクトを使用して生成されたコンテンツにアクセス
if response.valid?
  puts response.text
else
  puts "エラー: #{response.error}"
end
```

### ストリーミングテキスト生成

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# リアルタイムでレスポンスをストリーミング
client.generate_content_stream(
  "Rubyが大好きなプログラマーの話を教えてください",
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
  { role: "user", parts: [{ text: "こんにちは、Rubyを学びたいと思っています。" }] },
  { role: "model", parts: [{ text: "それは素晴らしいですね！Rubyは動的でインタプリタ型の言語で..." }] },
  { role: "user", parts: [{ text: "Rubyと他の言語との違いは何ですか？" }] }
]

# 会話履歴を使用してレスポンスを取得
response = client.chat(parameters: {
  model: "gemini-2.0-flash-lite",
  contents: contents
})

# Response オブジェクトを使用してレスポンスを処理
if response.success?
  puts response.text
else
  puts "エラー: #{response.error}"
end

# その他のレスポンス情報にもアクセス可能
puts "終了理由: #{response.finish_reason}"
puts "トークン使用量: #{response.total_tokens}"
```

### システム指示の使用

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# モデルの動作を指定するためのシステム指示
system_instruction = "あなたは簡潔なコード例を提供するRubyプログラミングの専門家です。"

# チャットでシステム指示を使用
response = client.chat(parameters: {
  model: "gemini-2.0-flash-lite",
  system_instruction: { parts: [{ text: system_instruction }] },
  contents: [{ role: "user", parts: [{ text: "Rubyで簡単なWebサーバーを書くにはどうすればいいですか？" }] }]
})

# レスポンスにアクセス
puts response.text

# 安全上の理由でレスポンスがブロックされたかどうかを確認
if response.safety_blocked?
  puts "レスポンスは安全上の考慮によりブロックされました"
end
```

### 画像認識

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# 画像ファイルを分析（注：直接アップロードの場合、ファイルサイズ制限は20MB）
response = client.generate_content(
  [
    { type: "text", text: "この画像に写っているものを説明してください" },
    { type: "image_file", image_file: { file_path: "path/to/image.jpg" } }
  ],
  model: "gemini-2.0-flash"
)

# Response オブジェクトを使用して説明にアクセス
if response.success?
  puts response.text
else
  puts "画像分析に失敗しました: #{response.error}"
end
```

20MB以上の画像ファイルの場合は、`files.upload`メソッドを使用する必要があります：

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# 大きな画像ファイルをアップロード
file = File.open("path/to/large_image.jpg", "rb")
upload_result = client.files.upload(file: file)
# レスポンスからファイルURIと名前を取得
file_uri = upload_result["file"]["uri"]
file_name = upload_result["file"]["name"]

# ファイルURIを使用して画像分析
response = client.generate_content(
  [
    { text: "この画像を詳細に説明してください" },
    { file_data: { mime_type: "image/jpeg", file_uri: file_uri } }
  ],
  model: "gemini-2.0-flash"
)

# Response オブジェクトを使用してレスポンスを処理
if response.success?
  puts response.text
else
  puts "画像分析に失敗しました: #{response.error}"
end

# 必要に応じてファイルを削除
client.files.delete(name: file_name)
```

より多くの例については、gemに含まれる`demo/vision_demo_ja.rb`と`demo/file_vision_demo_ja.rb`ファイルをご確認ください。

### 画像生成

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# Gemini 2.0を使用して画像を生成
response = client.images.generate(
  parameters: {
    prompt: "夕日に照らされた海と帆船の風景",
    model: "gemini-2.0-flash-exp-image-generation",
    size: "16:9"
  }
)

# 生成された画像を保存
if response.success? && !response.images.empty?
  filepath = "generated_image.png"
  response.save_image(filepath)
  puts "画像を保存しました: #{filepath}"
else
  puts "画像生成に失敗しました: #{response.error}"
end
```

Imagen 3モデルも利用可能です（注意：この機能はまだ完全にテストされていません）：

```ruby
# Imagen 3を使用して複数の画像を生成
response = client.images.generate(
  parameters: {
    prompt: "空飛ぶ車と高層ビルのある未来都市",
    model: "imagen-3.0-generate-002",
    size: "1:1",
    n: 4  # 4枚の画像を生成
  }
)

# すべての生成画像を保存
if response.success? && !response.images.empty?
  filepaths = response.images.map.with_index { |_, i| "imagen_#{i+1}.png" }
  saved_files = response.save_images(filepaths)
  saved_files.each { |f| puts "画像を保存しました: #{f}" if f }
end
```

完全な例については、gemに含まれる`demo/image_generation_demo_ja.rb`ファイルを参照してください。

### 音声文字起こし

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# 音声ファイルの文字起こし（注：直接アップロードの場合、ファイルサイズ制限は20MB）
response = client.audio.transcribe(
  parameters: {
    model: "gemini-1.5-flash",
    file: File.open("audio_file.mp3", "rb"),
    language: "ja",
    content_text: "この音声を文字起こししてください"
  }
)

# Response オブジェクトにより文字起こし結果への簡単なアクセスが可能
if response.success?
  puts response.text
else
  puts "文字起こしに失敗しました: #{response.error}"
end
```

20MB以上の音声ファイルの場合は、`files.upload`メソッドを使用する必要があります：

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

# 大きな音声ファイルをアップロード
file = File.open("path/to/audio.mp3", "rb")
upload_result = client.files.upload(file: file)
# レスポンスからファイルURIと名前を取得
file_uri = upload_result["file"]["uri"]
file_name = upload_result["file"]["name"]

# ファイルIDを使用して文字起こし
response = client.audio.transcribe(
  parameters: {
    model: "gemini-1.5-flash",
    file_uri: file_uri,
    language: "ja"
  }
)

# レスポンスが成功したかを確認し、文字起こし結果を取得
if response.success?
  puts response.text
else
  puts "文字起こしに失敗しました: #{response.error}"
end

# 必要に応じてファイルを削除
client.files.delete(name: file_name)
```

より多くの例については、gemに含まれる`demo/file_audio_demo_ja.rb`ファイルをご確認ください。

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

# スレッドでRunを実行
run = client.runs.create(thread_id: thread_id)

# スレッド内のすべてのメッセージを取得
messages = client.messages.list(thread_id: thread_id)
puts "\nスレッド内のすべてのメッセージ:"
messages["data"].each do |msg|
  role = msg["role"]
  content = msg["content"].map { |c| c["text"]["value"] }.join("\n")
  puts "#{role.upcase}: #{content}"
end
```

### Responseオブジェクトの活用

Responseオブジェクトは、APIレスポンスを操作するための便利なメソッドを提供します：

```ruby
require 'gemini'

client = Gemini::Client.new(ENV['GEMINI_API_KEY'])

response = client.generate_content(
  "Rubyプログラミング言語について教えてください",
  model: "gemini-2.0-flash-lite"
)

# 基本的なレスポンス情報
puts "有効なレスポンス？ #{response.valid?}"
puts "成功？ #{response.success?}"

# テキストコンテンツにアクセス
puts "テキスト: #{response.text}"
puts "フォーマット済みテキスト: #{response.formatted_text}"

# 個々のテキストパーツを取得
puts "テキストパーツ数: #{response.text_parts.size}"
response.text_parts.each_with_index do |part, i|
  puts "パート #{i+1}: #{part[0..30]}..." # 各パートの先頭部分を表示
end

# 最初の候補にアクセス
puts "最初の候補のロール: #{response.role}"

# トークン使用情報
puts "プロンプトトークン: #{response.prompt_tokens}"
puts "生成トークン: #{response.completion_tokens}"
puts "合計トークン: #{response.total_tokens}"

# 安全性情報
puts "終了理由: #{response.finish_reason}"
puts "安全性によりブロックされた？ #{response.safety_blocked?}"

# 高度なニーズのための生データアクセス
puts "生レスポンスデータあり？ #{!response.raw_data.nil?}"
```

### 設定

クライアントをカスタムオプションで設定：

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

- `demo/demo_ja.rb` - 基本的なテキスト生成とチャット
- `demo/stream_demo_ja.rb` - ストリーミングテキスト生成
- `demo/audio_demo_ja.rb` - 音声文字起こし
- `demo/vision_demo_ja.rb` - 画像認識
- `demo/image_generation_demo.rb` - 画像生成
- `demo/file_vision_demo_ja.rb` - 大きな画像ファイルを使用した画像認識
- `demo/file_audio_demo_ja.rb` - 大きな音声ファイルを使用した音声文字起こし

デモの実行方法：

```bash
# 基本的なチャットデモ
ruby demo/demo_ja.rb

# ストリーミングチャットデモ
ruby demo/stream_demo_ja.rb

# 音声文字起こし
ruby demo/audio_demo_ja.rb path/to/audio/file.mp3

# 20MB以上の音声ファイルの文字起こし
ruby demo/file_audio_demo_ja.rb path/to/audio/file.mp3

# 画像認識
ruby demo/vision_demo_ja.rb path/to/image/file.jpg

# 大きな画像ファイルを使用した画像認識
ruby demo/file_vision_demo_ja.rb path/to/image/file.jpg

# 画像生成
ruby demo/image_generation_demo_ja.rb

```

## モデル

このライブラリは、さまざまなGeminiモデルをサポートしています：

- `gemini-2.0-flash-lite`
- `gemini-2.0-flash`
- `gemini-2.0-pro`
- `gemini-1.5-flash`

## 必要条件

- Ruby 3.0以上
- Faraday 2.0以上
- Google Gemini APIキー

## 貢献

1. フォークする
2. 機能ブランチを作成する（`git checkout -b my-new-feature`）
3. 変更をコミットする（`git commit -am 'Add some feature'`）
4. ブランチにプッシュする（`git push origin my-new-feature`）
5. 新しいプルリクエストを作成する

## ライセンス

このgemは[[MITライセンス](https://opensource.org/licenses/MIT)](https://opensource.org/licenses/MIT)の下でオープンソースとして利用可能です。