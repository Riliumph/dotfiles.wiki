# git submoduleのコマンドの種類

## 初期化

`.gitmodules`に書かれたサブモジュールを`.git/config`に登録してgit管理する。

```console
$ git submodule init <path>
```

> すべてやるコマンドではないので、一つ一つ行う必要がある点に注意。

## submoduleの追加

`.gitmodules`に新しいサブモジュールを追加する。

> `init`も同時に行われる。

```console
$ git submodule <repository URL> <path>
$ git submodule -b master https://github.com/Riliumph/dotfiles.wiki.git wiki
```

コマンド実行後、`.gitmodules`ファイルに内容が記載される。  

```console
$ cat .gitmodules
[submodule "wiki"]
        path = wiki
        url = https://github.com/Riliumph/dotfiles.wiki.git
        branch = master
```

確認すると、対象のパス（ディレクトリ）とリポジトリのURL、ブランチ名が管理されている。

### ブランチを指定しない場合

```console
$ git submodule https://github.com/Riliumph/dotfiles.wiki.git wiki
```

ブランチを指定しなかった場合、ブランチのパラメータは存在しない。

```console
$ cat .gitmodules
[submodule "wiki"]
        path = wiki
        url = https://github.com/Riliumph/dotfiles.wiki.git
```

Githubのページでは、サブモジュールのディレクトリは`bash@<commit-id>`と表示されている。  
submoduleはあくまでディレクトリに対し、submoduleに登録したタイミングでの最新コミットを割り当てる挙動を取る。  
そのため、ブランチを指定しなかった場合、submodule側が更新されても状態を追従することができない。

## submoduleの更新

`.git/config`に登録されたサブモジュールをチェックアウトする。

```console
$ git submodule update --remote
```

## submoduleの削除

複数の手順で構成される。  

- `.gitmodules`からサブモジュールを削除する
- 実際のファイルを削除する
- git管理から削除する

```console
$ git submodule deinit -f wiki
$ git rm -f wiki
$ rm -rf .git/modules/wiki
```

## 参考

- [7.11 Git のさまざまなツール - サブモジュール](https://git-scm.com/book/ja/v2/Git-%E3%81%AE%E3%81%95%E3%81%BE%E3%81%96%E3%81%BE%E3%81%AA%E3%83%84%E3%83%BC%E3%83%AB-%E3%82%B5%E3%83%96%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB)
