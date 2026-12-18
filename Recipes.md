# Recipes

NEXAの実例集です。基本的な疑問は [FAQ](FAQ) を、詳しい仕様は [Official docs](https://nexa-new-language.github.io/) を見てください。

## 1. 素数カウンタ

100万以下の素数の個数を数えます。2は最初から数えておき、奇数だけを試し割りで調べます。コメント込み17行で、結果は `78498` です。

```nexa
// 100万以下の素数を数える
// 2は最初から数え、奇数だけを調べる
fn main() {
    var count = 1
    var n = 3
    while n <= 1000000 {
        var prime = true
        var d = 3
        while d * d <= n {
            if n % d == 0 { prime = false }
            d = d + 2
        }
        if prime { count = count + 1 }
        n = n + 2
    }
    print(count) // 78498
}
```

```sh
nexa run primes.nexa
# 78498
```

ポイント: 約数は `d * d <= n` の範囲だけ調べれば十分です。偶数は2以外すべて合成数なので、調べるのは奇数だけです。

## 2. HTTP + JSON

`http_get` でAPIを叩き、`json_get_string` でJSONの文字列フィールドを取り出します。HTTPにはシステムの `curl` が必要です（[FAQ](FAQ) 参照）。失敗時は空文字列が返るので、必ず確認してください。

```nexa
fn main() {
    var body = http_get("https://api.github.com/repos/NEXA-New-Language/nexa")
    if body == "" {
        print("リクエストに失敗しました。curlが入っているか確認してください")
        return
    }
    var name = json_get_string(body, "full_name")
    var description = json_get_string(body, "description")
    print(name)
    print(description)
}
```

認証が必要なAPIでは、`http_get_headers(url, headers)` でヘッダーを渡します（POSTの場合は `http_post_headers(url, body, headers)`）。認証ヘッダーは `Authorization` を使うのが推奨です。

```nexa
var headers = {"Authorization": "Bearer <token>", "User-Agent": "nexa"}
var body = http_get_headers("https://api.example.com/me", headers)
```

トークンはソースコードに直接書いてコミットしないでください。

## 3. TODOアプリの考え方

宣言的UIの基本形です。考え方は3つです。

- **UI state**: 入力中のテキストとTODO一覧を `state` で持ちます。stateが変わると画面が自動で再描画されます。
- **ForEach**: 一覧の各要素を `ForEach(todos) { item in ... }` で描画します。
- **保存と読み込み**: `save_text` / `load_text` で、1行1件のテキストファイルとして保存します。

```nexa
state text = ""
state todos = []

fn save_todos() {
    save_text("todos.txt", join(todos, "\n"))
}

fn load_todos() {
    var saved = load_text("todos.txt")
    if saved != "" { todos = split(saved, "\n") }
}

ui {
    VStack {
        Text("TODO")
        TextField(text)
        Button("追加") {
            if text != "" {
                append(todos, text)
                text = ""
                save_todos()
            }
        }
        ForEach(todos) { item in
            HStack {
                Text(item)
                Button("削除") {
                    todos = remove(todos, item)
                    save_todos()
                }
            }
        }
        on_appear { load_todos() }
    }
}
```

ポイント:

- `append(todos, ...)` はその場で追加します（再代入不要）。stateが変わると画面が再描画されます。
- 保存は `join(todos, "\n")` で改行区切りのテキストにし、読み込みは `split(..., "\n")` で配列に戻します。ファイルが無い／空のときは `load_text` が空文字列を返すので、その場合は何もしません。
- `remove(todos, item)` は最初に一致した要素を消します。同名のTODOが複数ある場合は注意してください。
- UIアプリは Windows と Apple Silicon Mac を中心に対応しています（[FAQ](FAQ) 参照）。

---

[Home](Home) / [FAQ](FAQ) / [Official docs](https://nexa-new-language.github.io/) / [Discussions](https://github.com/NEXA-New-Language/nexa/discussions)
