# Omarchyの設定・プラグイン

Omarchy標準を読み込み、個人設定を追加します。配置対象は [chezmoiの条件設定](https://github.com/OrzSabaku/dotfiles/blob/main/home/.chezmoiignore)で選びます。
`/usr/share/omarchy/`と生成テーマはそのまま使います。

## よく触る場所

| 設定 | ファイル |
| --- | --- |
| 画面の配置・倍率 | [.config/hypr/monitors.lua](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/hypr/monitors.lua) |
| キーボード・マウス | [.config/hypr/input.lua](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/hypr/input.lua) |
| ショートカット | [.config/hypr/bindings.lua](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/hypr/bindings.lua) |
| 枠・余白・アニメーション | [.config/hypr/looknfeel.lua](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/hypr/looknfeel.lua) |
| バー・プラグインの有効化状態 | [.config/omarchy/shell.json](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/omarchy/private_shell.json) |
| Ghosttyの共通操作 | [共通のdotfiles.conf](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/ghostty/dotfiles.conf.tmpl) |
| 日本語入力・候補表示 | [共通のFcitx5設定](https://github.com/OrzSabaku/dotfiles/tree/main/home/dot_config/fcitx5/) |

外部画面は上、内蔵画面は下。倍率を考慮した論理座標で中央を揃えています。

## 変更したら

`chezmoi diff` → `chezmoi apply` で反映してから確認します。

- Hyprlandは `hyprctl reload` → `hyprctl configerrors` で確認します。
- Ghosttyは `ghostty +validate-config` で検証します。
- シェル設定は新しい端末で確認します。
- CLIツールと `[bootstrap.packages]` の連携は [ツールとパッケージ管理（mise）](Tools-and-Packages) を参照してください。

## GTK・Evinceの表示設定

[.config/dotfiles/desktop.dconf](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/dotfiles/desktop.dconf) に文字倍率やEvinceの表示設定を置いています（テーマはOmarchy管理のため含めていません）。
`chezmoi apply` からは自動反映しないため、必要なときに別途読み込みます。

```sh
dconf load / < ~/.config/dotfiles/desktop.dconf
```

通知・アイドルのプラグイン本体は別リポジトリで管理します。
更新後は、ロックされていないデスクトップ端末で `omarchy restart shell` が必要です。

Fcitx5の管理範囲・再読み込みは[Fcitx5の設定](https://github.com/OrzSabaku/dotfiles/wiki/Input-Method)を参照してください。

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
