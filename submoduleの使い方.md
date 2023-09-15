# submoduleの追加

```console
$ git submodule -b master https://github.com/Riliumph/dotfiles.wiki.git wiki
```

コマンド実行後、`.gitmodules`ファイルが作成される。  

```console
$ cat .gitmodules 
[submodule "wiki"]
        path = wiki
        url = https://github.com/Riliumph/dotfiles.wiki.git
        branch = master
```

確認すると、対象のパス（ディレクトリ）とリポジトリのURL、ブランチ名が管理されている。

## ブランチを指定しない場合

```console
$ git submodule https://github.com/Riliumph/dotfiles.wiki.git wiki
$ cat .gitmodules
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
