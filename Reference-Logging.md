<!-- solo:managed -->
# ログ

`wtsh` は自分のメッセージを標準エラー出力に、1 行ずつ出します。形式は `レベル モジュール名: メッセージ` です。

```
INFO wtsh.cleanup: removed /path/to/repo/.wtsh/fix-login
WARNING wtsh.cleanup: kept /path/to/repo/.wtsh/fix-login on wtsh/fix-login: it has uncommitted work
ERROR wtsh.cli: not inside a git working tree
```

## レベルの指定

サブコマンドの後ろに、`-v` か `-q` を付けます (`wtsh run -v -- bash`)。`wtsh -v run ...` のようにサブコマンドの前には付けられません。

| 指定 | 出るメッセージ |
|---|---|
| `-v` | DEBUG 以上 (git の呼び出しなど、詳しい経過) |
| なし | INFO 以上 (worktree の場所と branch、実行する準備コマンドなど) |
| `-q` | WARNING 以上 |
| `-qq` | ERROR だけ |

環境変数 `WTSH_LOG_LEVEL` (`debug`、`info`、`warning`、`error`。大文字小文字は区別しない) でも指定できます。`-v` や `-q` があれば、そちらが優先されます (`-v` と `-q` を同時に指定して差し引きが 0 になったときは、環境変数を使います)。

- 値が不正なときは、警告を出し、`info` で続けます。
- `WTSH_LOG_LEVEL` は、実行するコマンドにも渡ります。入れ子の `wtsh` が同じ出し方をします。`-v` と `-q` は引き継ぎません。

## 対象外のもの

次のものは、レベルに関係なく、いつもどおりに出ます。

- コマンドと準備コマンドの出力
- `wtsh list` の表と JSON (標準出力)
- 後片付けの y/N の質問

残した worktree を知らせる `kept ...` と `resume with ...` は WARNING なので、`-qq` では出ません。
