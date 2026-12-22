<!-- solo:managed -->
# 終了時の後片付け

コマンドが終わると、`wtsh` は worktree を削除するか残すかを判定します。作業 (未コミットの変更、コミット) を黙って失わないことが目的です。

## 前提

- `-w` では行いません。
- 同じ worktree で別の `run` が実行中なら行いません。最後に終了した `run` が行います (最後が `-w` なら、変更がなくても残ります)。
- `after` はこの判定の前に、`teardown` は削除の直前に実行します ([Reference-Config](https://github.com/wtnb75/wtsh/wiki/Reference-Config))。
- git はすべてメイン worktree を cwd にして呼びます (呼び出し元が削除する worktree の中にいてもよいように)。ディレクトリを直接消すことはしません。`git worktree remove` が失敗したら (submodule、lock など) 残して理由を表示します。

## 判定

上から順に判定します。

1. **失われるコミットがある**: worktree を残し、コミットの hash を示して警告します。失われるコミットとは、HEAD の reflog で detached の間に `commit` で作られ (amend や rebase は対象外)、どの branch・tag・remote からも届かないものです。現在 detached の HEAD 自身がどの branch にもない場合も同じ扱いです。コミットを branch などから届くようにすれば、次の終了時に削除できます。
2. **未コミットの変更、または rebase や merge などの途中**: y/N を聞きます (既定は N)。質問は標準エラー出力に出し、標準入力から読みます。どちらかが端末でないとき、EOF のとき、Ctrl-C のときは残します。y なら worktree を削除し、branch は 3 の規則で扱います (コミットは残ります)。
3. **変更なし**: worktree を削除します。branch は、wtsh が作ったもので、起点より先のコミットがなければ削除します。それ以外は残します。

- 「未コミットの変更」は `git status --porcelain --untracked-files=all` の出力があることです。
- 「起点より先のコミットがない」は、branch の先端が起点コミットの祖先であることです。再開した場合も、起点は branch を作った時点のものです。
- 残したときは、パス、branch、再開するコマンド (`wtsh run -n <名前> -- <cmd>`) を表示します。

## branch の追跡

- branch 名ではなく worktree を基準に追跡するので、`git worktree move` の後も追えます。
- `git branch -m` による改名: 記録した branch がなく、現在の branch の reflog に改名の記録があれば、改名後の branch を同じものとして扱います。
- `git switch` で別の branch に移ったとき: 移った先は消しません。記録した branch には 3 の規則を当てます。
- worktree を削除して branch を残すときは、最後の branch 名を記録します。worktree の削除後に改名された branch は追わないので、`-n` での再開はエラーになり、`-b` を案内します。
- `wtsh` を使わずに worktree を消した場合も、branch があれば `-n` で再開できます。

## 既知の制約

- `.gitignore` 対象のファイルは、後片付けで確認なしに消えます。
- worktree がリポジトリ内にあるため、元の作業ツリーで検索やテストをすると `.wtsh/` の中まで拾うことがあります。親ディレクトリの設定を探すツールは、元のリポジトリの設定を読むことがあります。
- 元の作業ツリーでの `git clean -ff` に `-x` を付けると、`.wtsh/` の worktree も消えます。
- detached HEAD でのコミットの検出は、reflog の `commit:` だけを見ます。detached の間の amend や rebase で作ったコミットは検出しません。
- `wtsh` が強制終了されても、子が動いている間はロックが残るので、別の `wtsh remove` は止まります。ただし、子より長く生きる孫プロセス (常駐プロセスなど) がロックを持つ間も、`wtsh` 自身の後片付けは、排他ロックを取れてしまい、動いているプロセスの下で worktree を削除することがあります (対応しないと決めた制約です)。
- `.wtsh.toml` の `setup` などはそのまま実行されます。信頼できないリポジトリでは使わないでください。
