# ツールとパッケージ管理（mise）

両OSで使うCLIツール・ランタイムの共通管理と、Omarchy環境でのOSパッケージ連携の仕組みです。

## まず覚えること

1. ツール・設定の編集先は [`home/.chezmoitemplates/common/config/mise/config.toml`](https://github.com/OrzSabaku/dotfiles/blob/main/home/.chezmoitemplates/common/config/mise/config.toml) の1か所だけ
2. `chezmoi apply` や `mise install` からOSパッケージを自動導入しない
3. Omarchy標準に含まれるCLIは `mise bootstrap packages` で明示的に管理し、更新はOmarchyに任せる

## 普段のコマンド

```sh
# 共通ツールを導入する（chezmoi apply 後）
mise install <ツール名>

# OmarchyのOSパッケージ状態を確認・適用する
mise bootstrap packages status
mise bootstrap packages apply --dry-run
mise bootstrap packages apply
```

## 振り分けの仕組み

[`home/dot_config/mise/config.toml.tmpl`](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/mise/config.toml.tmpl) が生成時に環境ごとの設定を組み立てます。

| セクション | Omarchyでの扱い | Fedoraでの扱い |
| --- | --- | --- |
| `[runtimes]`（`go`・`node`・`ruby`・`typst`） | 常にmise管理 | 常にmise管理 |
| `[tools]`（Omarchy標準一覧と一致） | `[bootstrap.packages]` に `pacman:` として出力 | mise管理 |
| `[tools]`（Omarchy標準一覧にない） | mise管理 | mise管理 |

- Omarchyでは生成時に `/usr/share/omarchy/install/omarchy-base.packages` を読み込みます。手書きの除外一覧は持ちません。
- `nvim` のような仮想パッケージ名は、ローカルの `expac -Q %n %P`（Provides情報）を使って実パッケージ名へ解決します。
