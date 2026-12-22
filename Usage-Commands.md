<!-- solo:managed -->
# コマンド

`wtsh` には `run`、`list`、`remove` の 3 つのコマンドがあります。どれも `-v` と `-q` を受け付けます ([Reference-Logging](https://github.com/wtnb75/wtsh/wiki/Reference-Logging))。

## `wtsh run`

```
wtsh run [-v|-q] [-n NAME] [--from REF] [-b BRANCH] [-w PATH] -- CMD [ARG ...]
```

worktree を用意し、その中で `CMD` を実行し、終了後に後片付けします ([Internals-Cleanup](https://github.com/wtnb75/wtsh/wiki/Internals-Cleanup))。最初の `--` より後ろは、すべてコマンドとその引数です。

| オプション | 動作 |
|---|---|
| なし | 現在の HEAD から、自動の名前で新しい worktree を作る |
| `-n NAME` | `wtsh/NAME` の branch で worktree を作る。同じ名前がすでにあれば再開する |
| `--from REF` | 新しい branch の起点を指定する |
| `-b BRANCH` | 既存の branch の worktree を作る。branch がなければ作る |
| `-w PATH` | 同じリポジトリの既存の worktree で実行するだけ。後片付けはしない |

- worktree の場所は `<メイン worktree のルート>/.wtsh/<名前>/` です。サブディレクトリや、wtsh が作った worktree の中から実行しても同じです。`.git/info/exclude` に `/.wtsh/` が追加されます (`.gitignore` は変更しません)。
- コマンドは、呼び出し元と同じ相対位置のディレクトリで実行します。新しい worktree にそのディレクトリがなければ、worktree のルートで実行します。
- `-w` は他のオプションと併用できません。`-w` では `before` と `after` を実行せず、`.wtsh.toml` も読みません。
- `-n` と `-b` は併用できます。`-b` だけのときの名前は、branch 名の使えない文字を `-` に置き換えたものです (`feature/x` は `feature-x`)。
- `--from` は、すでにある名前や既存の branch と併用するとエラーです。再開のときに、記録と違う `-b` を指定してもエラーです。
- `-b` の branch が別の worktree で checkout 済みなら、エラーで `-n <名前>` (wtsh の管理下) か `-w <パス>` を案内します。
- 名前に使える文字は英数字と `.`、`_`、`-` です (先頭は `-` 不可、`wtsh/<名前>` が branch 名として有効なもの)。自動の名前は `YYYYMMDD-HHMMSS-xxxx` (`xxxx` は乱数) です。大文字小文字だけが違う名前は、すでにあるものと同じとみなしてエラーにします。
- `-b` で remote にだけある branch を指定すると、現在の HEAD から新しく作ります。worktree の作成に成功したあとに、`--from origin/<branch>` を案内する 1 行を出します。
- 同じ名前の準備が別の `run` で進んでいるときは、準備の終わりを待ちます (Ctrl-C で中断できます)。後片付け中の名前や `-w` は、待たずに `busy` のエラーです。

### シグナル

- `SIGTERM` と `SIGHUP` は子プロセスに転送します。終了後は質問せずに後片付けします (未コミットの変更があれば残します)。
- `SIGINT` と `SIGQUIT` は、端末の前面で動いているときは端末が子にも届けるので、wtsh は転送しません。端末がないとき、またはフォアグラウンドでないときは転送します。
- 端末の設定は、コマンドの前に保存し、終了後に戻します (コマンドが raw モードのまま終了しても、質問に答えられます)。

### 終了コード

| 値 | 意味 |
|---|---|
| コマンドの値 | コマンドが終了した値 |
| 128 + 番号 | コマンドがシグナルで終了した値 |
| 127 | コマンドが見つからない |
| 125 | wtsh 自身のエラー (使い方の誤り、リポジトリ外、`.wtsh.toml` の誤り、準備の失敗など) |
| 130 | 準備中に Ctrl-C で中断された |

## `wtsh list`

```
wtsh list [--format {table,json}]
```

wtsh が管理している worktree を、名前、branch、状態、パスの順に一覧します。`--format json` は、`name`、`branch`、`state`、`path` を持つオブジェクトの配列を標準出力に出します。パスがないときは `null` です (表は `-`)。一覧は `-q` でも標準出力に出ます。

| 状態 | 意味 |
|---|---|
| `running` | コマンドが実行中 (wtsh が強制終了された後も、子が動いている間は `running`) |
| `dirty` | 未コミットの変更がある |
| `committed` | コミットがあり、変更はない |
| `clean` | 変更もコミットもない |
| `branch-only` | worktree は削除済みで、branch が残っている |
| `missing` | 記録した branch も worktree も見つからない |
| `broken` | 作成の途中で wtsh が強制終了された (目印がない、または準備が終わっていない)。`wtsh remove` で片付ける ([Internals-State](https://github.com/wtnb75/wtsh/wiki/Internals-State)) |

## `wtsh remove`

```
wtsh remove NAME [NAME ...] [-f] [-D]
```

名前ごとに処理し、失敗しても次に進みます。1 つでも失敗すれば終了コードは 125 です。

- worktree を削除します。コミットのある branch は残します。
- 未コミットの変更があれば y/N を聞きます。`-f` は聞かずに削除します。端末がなく `-f` もなければ、削除せずにエラーです。
- `-D` は、wtsh が作った branch を、コミットがあっても削除します。`-b` で指定した既存の branch は削除しません。
- 実行中のものは削除しません (`-f` でも同じ)。
- detached HEAD の間に作ったコミットが、どの branch・tag・remote からも届かない worktree は、`-f` がなければ削除しません (コミットの hash を表示します)。
- `branch-only` と `missing` は、記録を削除します (branch は `-D` のときだけ削除)。
- 作成の途中で強制終了された worktree (`broken`) も、`remove` で消せます。記録がなければ、branch は `-D` を付け、かつ名前が `wtsh/<名前>` のときだけ削除します。
- worktree を削除する直前に、`.wtsh.toml` の `teardown` を実行します ([Reference-Config](https://github.com/wtnb75/wtsh/wiki/Reference-Config))。
