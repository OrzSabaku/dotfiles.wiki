# Neovim（Ruby・テンプレート整形）

普段の `nvim`（LazyVim）でのRuby開発と、chezmoiテンプレート編集の案内です。

## Rubyを書く

Ruby Extraを有効にし、言語サーバーにSolargraphを使います。
補完・定義への移動・診断はSolargraph、保存時の整形はRuboCopが担当します。
Ruby LSPとRuboCopの単独LSPはRuby Extraが無効にし、診断の重複を避けます。

### 起動と確認

プロジェクトのディレクトリで起動します。Rubyの選択が不安定ならmiseを明示します。

```sh
mise exec -- nvim script.rb
```

`:Mason` で `solargraph` と `rubocop` の導入状態、Rubyファイルを開いて `:LspInfo` で `solargraph` の接続を確認します。設定変更後はNeovimを起動し直します。
補完の手動表示は挿入モードで `Ctrl+Space`、整形は `Space c f` です。

### 静的解析

Solargraphの型チェックはプロジェクトごとの `.solargraph.yml` で有効にします。
このリポジトリでは次のreporterを使います。別のプロジェクトでも必要に応じて設定します。
既存の設定がある場合はreporterを追加します。

```yaml
reporters:
  - rubocop
  - typecheck:strict
```

`strict` は引数の数とメソッド呼び出しを検査しますが、推論できないコードにも警告が出ます。
必要な箇所にYARDの `@param`・`@return` で型を補います。動的に定義されるメソッドや外部ライブラリの型まで完全に検査できるわけではありません。

参照: [Solargraphの型チェック](https://solargraph.org/guides/type-checking)、[LazyVimのRuby Extra](https://www.lazyvim.org/extras/lang/ruby)

## chezmoiテンプレートの整形

`*.tmpl` や `.chezmoitemplates/` 内の断片、`chezmoi:modify-template` を含む `modify_*` 原本は、Go template構文として色分け・診断します。

1. **編集時の注意**: テンプレートの空白は展開結果に影響するため、保存時の自動整形と自動 `apply` は無効にしています。
2. **整形する**: `Space c f` で明示的に実行します（対象形式に合わせて Taplo・Biome・shfmt などのCLIが必要です）。
3. **展開結果を確認する**: エディタの診断はテンプレート構文が対象です。展開後の設定そのものは `chezmoi diff` で確認します。

GitHub上の言語判定ルールは [chezmoi原本の言語判定](Chezmoi-Language-Detection) を参照してください。
