# Fedoraの設定・パッケージ

Fedora環境で追加のリポジトリ・パッケージを導入し、GNOMEやGTKの設定を反映する手順です。

## まず覚えること

1. パッケージとリポジトリの導入は `chezmoi apply` からは行わず、`setup-packages.rb.tmpl` を手動で実行する
2. GNOMEの設定は `home/.chezmoitemplates/fedora/gnome.ini` に書いたキーだけを `dconf load` で反映する
3. 拡張機能やアプリ本体は別途導入する

## 追加リポジトリとパッケージの導入

DNF5 とその `config-manager`・COPR プラグインが必要です。
一覧とリポジトリ定義は [`home/.chezmoidata/fedora.yaml`](https://github.com/OrzSabaku/dotfiles/blob/main/home/.chezmoidata/fedora.yaml) に置いています。

1. テンプレートを展開してスクリプトを書き出します。
   ```sh
   chezmoi execute-template < home/.chezmoitemplates/fedora/setup-packages.rb.tmpl > /tmp/setup-packages.rb
   ```
2. 実行内容を確認します。
   ```sh
   ruby /tmp/setup-packages.rb
   ```
3. 問題がなければ `--apply` で導入します（DNFの確認プロンプトが表示されます）。
   ```sh
   ruby /tmp/setup-packages.rb --apply
   ```

既存のベンダーリポジトリは上書きしません。署名鍵（`gpgkey`）が未確定、または指定されたローカルの鍵ファイルが存在しないリポジトリがある場合は、`--apply` は変更を行わず停止します（公式手順で鍵を用意してから再実行します）。

## GNOME・デスクトップ設定

- **GNOME設定**: [`home/.chezmoitemplates/fedora/gnome.ini`](https://github.com/OrzSabaku/dotfiles/blob/main/home/.chezmoitemplates/fedora/gnome.ini) を変更したあとの `chezmoi apply` で、記載したキーだけを `dconf load /` で反映します（記載していないローカル設定は残ります）。
- **GTK文字倍率・Evince設定**: 自動反映しないため、必要なときに別途読み込みます。
  ```sh
  dconf load / < ~/.config/dotfiles/desktop.dconf
  ```
