<!-- solo:managed -->
# wtsh

任意のコマンド (AI エージェントなど) を、使い捨ての git worktree の中で実行する CLI です。終了後は、作業を失わないように worktree を後片付けします。

```sh
wtsh run -- bash                 # .wtsh/ の下に新しい worktree を作る。変更がなければ、終了後に削除する
wtsh run -n fix-login -- claude  # 名前つき。同じ名前でもう一度実行すると再開する
wtsh list                        # wtsh が管理している worktree の一覧
wtsh remove fix-login            # 削除する
```

インストールと簡単な使い方は [README](https://github.com/wtnb75/wtsh#readme) にあります。詳しい内容は次のページにあります。

## 使い方

- [Usage-Commands](https://github.com/wtnb75/wtsh/wiki/Usage-Commands): `run`、`list`、`remove` のオプション、`list` の状態、終了コード

## リファレンス

- [Reference-Config](https://github.com/wtnb75/wtsh/wiki/Reference-Config): `.wtsh.toml` (`copy`、`setup`、`before`、`after`、`teardown`)、`.worktreeinclude`、環境変数
- [Reference-Logging](https://github.com/wtnb75/wtsh/wiki/Reference-Logging): `-v`、`-q`、`WTSH_LOG_LEVEL`

## 内部の仕組み

- [Internals-Cleanup](https://github.com/wtnb75/wtsh/wiki/Internals-Cleanup): 終了時の後片付けの判定と、既知の制約
- [Internals-State](https://github.com/wtnb75/wtsh/wiki/Internals-State): 記録、ロック、目印、壊れた worktree の扱い

対象は Linux と macOS、Python 3.11 以上です (実行時の依存ライブラリはありません)。
