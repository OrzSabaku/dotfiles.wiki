# Omarchyの設定・プラグイン

## ワークスペースの共有

[Shared workspaces](https://github.com/OrzSabaku/omarchy-shared-workspaces)で、
全モニターに共通の一覧を表示し、Super+Tabでモニターをまたいで巡回します。
実行コードは `~/.config/omarchy/plugins/sabaku.workspaces/` の独立したGitリポジトリで管理します。

新しい環境では、Hyprland設定を読み込む前に導入します。
同じIDの手元コピーがある場合は、公開版READMEの手順で退避・削除してから導入します。

```sh
omarchy plugin add https://github.com/OrzSabaku/omarchy-shared-workspaces.git --enable
```

dotfilesの `hyprland.lua` がプラグインのLua処理とキー割り当てを読み込みます。
バー専用なので、`shell.json` の `plugins` 配列には追加しません。

更新後はHyprlandも再読み込みします。

```sh
omarchy plugin update sabaku.workspaces
hyprctl reload
hyprctl configerrors
```

削除時は、先に `hyprland.lua` の `shared_workspaces` を使う2行を削除して再読み込みし、
標準ウィジェットへ戻してからプラグインを削除します。

```sh
omarchy plugin enable omarchy.workspaces
omarchy plugin remove sabaku.workspaces
```
