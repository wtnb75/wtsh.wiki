<!-- solo:managed -->
# 設定 (`.wtsh.toml`) と環境変数

## `.wtsh.toml`

`wtsh` を実行した worktree のルートに置きます。ファイルがなければ、何も設定しないのと同じです。キーは次の 5 つで、どれも文字列の配列です。未知のキーや、配列でない値は、worktree を作る前にエラー (終了コード 125) になります。

```toml
copy     = [".env", ".env.local"]  # リポジトリのルートからの相対パスか glob
setup    = ["pnpm install"]        # 新しい worktree を作ったときだけ、順に実行する
before   = ["./scripts/check"]     # 毎回の run で、コマンドの前に実行する
after    = ["./scripts/collect"]   # コマンドの後、後片付けの前に実行する
teardown = ["./scripts/release"]   # worktree を削除する直前に実行する
```

### `copy` と `.worktreeinclude`

新しく worktree を作ったとき (`branch-only` からの再開を含む) だけ、準備コマンドの前にファイルをコピーします。

- `copy` は、`wtsh` を実行した worktree を基準にした glob です。一致するものがなければ何もしません。ディレクトリは再帰してコピーし、シンボリックリンクはリンクのままコピーします。
- 空のパターン、絶対パス、`..` を含むパス、`**` を要素の一部に含むパス (`**a` など。`**/a` のように要素全体が `**` なら可) はエラーです。
- すでにあるファイルは上書きしません。`.git` と `.wtsh` の中はコピーしません。コピー元かコピー先がリポジトリの外を指すときは、エラーにします。
- `.worktreeinclude` があれば、そのパターン (gitignore の書式) に一致し、かつ git に無視されているファイルもコピーします。
- `.gitignore` にないファイルをコピーすると、未コミットの変更とみなされ、後片付けのたびに確認されます。

### 実行するコマンド

`setup`、`before`、`after`、`teardown` のコマンドは、`sh -c` で、worktree のルートを cwd にして、配列の順に実行します。同じ key の中で 1 つが失敗すると、残りは実行しません。

| キー | いつ | 失敗したとき |
|---|---|---|
| `setup` | worktree を新しく作ったときだけ (再開では実行しない)。コピーの後 | worktree と今回作った branch を削除して、エラー終了する |
| `before` | 管理下の worktree の毎回の `run`。`setup` の後、コマンドの前 | 警告を出し、コマンドは実行する |
| `after` | 毎回の `run`。コマンドの後、後片付けの判定の前。コマンドが失敗しても、`SIGTERM` や `SIGHUP` で止まっても実行する | 警告を出す。`wtsh run` の終了コードはコマンドの値のまま |
| `teardown` | wtsh が、記録のある worktree を実際に削除する直前。`run` の後片付けと `wtsh remove` の両方 | 警告を出し、削除は続ける |

- `after` が worktree に作った変更は、後片付けの判定に含まれます (変更が残れば、worktree は残ります)。
- `teardown` は、worktree を残すとき、`remove` が拒否するとき、`branch-only` の記録を消すとき、記録のない壊れた worktree を消すときは実行しません。`wtsh remove` の `teardown` は、`remove` を実行した場所の `.wtsh.toml` を読みます。`teardown` は repo 全体の排他を持たずに実行するので、その中から `wtsh` を呼んでも止まりません。
- `-w` (管理外の worktree) では、`before` も `after` も実行せず、`.wtsh.toml` も読みません。
- 準備コマンドは `wtsh` とは別のプロセスグループで実行し、端末のフォアグラウンドを渡します (端末から読めるようにするため。終了後は `wtsh` に戻します)。そのため Ctrl-C は準備コマンドのグループに届きます。準備コマンドが SIGINT で死ぬか、終了コード 130 で終わった場合は、中断として扱い、130 で終了します。
- 準備を中断する (SIGINT / SIGTERM / SIGHUP) ときは、グループ全体 (孫プロセスを含む) に SIGTERM を送り、3 秒たっても残っていれば SIGKILL を送ります。この猶予時間は設定できません。

> **注意**: これらのコマンドは、`wtsh` を実行した人の権限でそのまま実行されます。`.wtsh.toml` を書ける人は、任意のコマンドを実行できます。信頼できないリポジトリでは使わないでください。

## 環境変数

### コマンドと準備コマンドに渡す変数

| 変数 | 値 |
|---|---|
| `WTSH_NAME` | worktree の名前 (`-w` で管理外の worktree を使うときは設定しない) |
| `WTSH_PATH` | worktree のパス |
| `WTSH_ROOT` | `wtsh` を実行した worktree のルート |
| `WTSH_BRANCH` | 現在の branch (detached HEAD のときは設定しない) |
| `WTSH_EXIT_CODE` | コマンドの終了コード (`after` にだけ渡す) |
| `WTSH_LOG_LEVEL` | ログのレベル。入れ子の `wtsh` が同じ出し方をするように、そのまま引き継ぐ ([Reference-Logging](https://github.com/wtnb75/wtsh/wiki/Reference-Logging)) |

### 取り除く変数

- 継承した `WTSH_*` は、`WTSH_LOG_LEVEL` 以外を取り除いてから、上の値を設定します。入れ子の `wtsh` は、親の `WTSH_*` を引き継ぎません。
- git のリポジトリ固有の環境変数 (`git rev-parse --local-env-vars` の一覧。`GIT_DIR`、`GIT_WORK_TREE`、`GIT_INDEX_FILE` など) を、`wtsh` の git の呼び出しと、コマンド・準備コマンドの環境から取り除きます。利用者の `git -c` を引き継ぐ `GIT_CONFIG_PARAMETERS` と `GIT_CONFIG_COUNT` は残します。
