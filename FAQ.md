# FAQ

NEXAのよくある質問です。実例は [Recipes](Recipes) を、詳しい仕様は [Official docs](https://nexa-new-language.github.io/) を見てください。解決しないときは [Discussions](https://github.com/NEXA-New-Language/nexa/discussions) のQ&Aへどうぞ。日本語OK！

## Q1. どうやってインストールしますか？

[Releases](https://github.com/NEXA-New-Language/nexa/releases) から、5つのターゲット向けバイナリを配布しています。

- Linux x86_64: `nexa-1.7.0-x86_64-linux.tar.gz`
- Linux ARM64: `nexa-1.7.0-aarch64-linux.tar.gz`
- Windows x86_64: `nexa-1.7.0-x86_64-windows.zip`
- Mac Intel: `nexa-1.7.0-x86_64-macos.tar.gz`
- Mac Apple Silicon: `nexa-1.7.0-aarch64-macos.tar.gz`

macOS / Linuxでは、インストーラースクリプト `install.sh` が使えます（`~/.local/bin` に入ります。PATHが通っていない場合は追加してください）。

```sh
curl -fsSL https://raw.githubusercontent.com/NEXA-New-Language/nexa/main/install.sh | sh
```

Windowsではzipを展開し、`nexa.exe` のあるフォルダをPATHに追加してください。インストール後は `nexa --version` で確認できます。

## Q2. 対応OSは何ですか？

CLIは Linux（ARM64 / x86_64）、Windows（x86_64）、Mac（Intel / Apple Silicon）に対応しています。宣言的UIのアプリは Windows x86_64、Apple Silicon Mac、Linux（x86_64/ARM）に対応しています（Intel MacはUI対象外です）。最新の対応状況は [Official docs](https://nexa-new-language.github.io/) で確認してください。

## Q3. HTTPを使うには何が必要ですか？

`curl` コマンドが必要です。NEXAのHTTP機能（`http_get` / `http_post`、ヘッダー付きの `http_get_headers(url, headers)` / `http_post_headers(url, body, headers)`）は、内部でシステムの `curl` を呼び出します。`curl` がPATHにない環境ではHTTPリクエストは失敗します。失敗時は空文字列が返るので、戻り値が `""` でないか確認してください。使い方は [Recipes](Recipes) の「HTTP + JSON」を見てください。

## Q4. パッケージはどう使いますか？

`git` が必要です。パッケージはgit依存として取得され、ロックファイルにコミットSHAが固定されます。

```sh
nexa add math        # パッケージインデックスから追加
nexa search math     # パッケージを探す
nexa add --git <url> # git URLから直接追加
```

追加したパッケージは、そのパッケージが提供するimport名で読み込みます（詳しくは各パッケージのREADMEを見てください）。

## Q5. 空配列 `[]` はどう使いますか？

そのまま書けます。要素の型は、後で追加する値から推論されます。

```nexa
action main() {
    var xs = []
    append(xs, 1)
    append(xs, 2)
    print(len(xs)) // 2
}
```

`append` はその場で追加します（再代入不要）。UIのstateでも `state todos = []` のように使えます（[Recipes](Recipes) のTODOアプリ参照）。

## Q6. エラーが出たらどうすればいいですか？

まず `nexa check main.nexa` で、実行せずに構文・型のチェックをしてください。エラーメッセージには場所と理由が表示されます。それでも分からないときは、NEXAのバージョン（`nexa --version`）、OS、コード、エラーメッセージ全文を添えて、[Discussions](https://github.com/NEXA-New-Language/nexa/discussions) のQ&Aで質問してください。日本語OK！

---

[Home](Home) / [Recipes](Recipes) / [Official docs](https://nexa-new-language.github.io/)