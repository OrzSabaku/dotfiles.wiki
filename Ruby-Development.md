# Rubyスクリプトの開発

開発用gemはGemfileで管理します。Ruby版のスクリプト自体は標準ライブラリだけで動きます。

```sh
bundle install
bundle exec rake test
bundle exec rubocop --cache false
```

テストはMinitestです。仮ホームとダミーコマンドを使い、実環境へのパッケージ導入・ログインシェル変更・プラグイン取得は行いません。
配置テストにはchezmoi、Zshプラグインの検証にはZshとSheldonが必要です。
不足するツールがある場合は該当テストがskipされるため、結果のskip件数も確認します。

RuboCopはShopifyの規約を基にします。SolargraphはGemfileと`.solargraph.yml`を使います。
`.bundle/`はローカル専用で、Git管理には含めません。

## Linux x86_64用バイナリ

Spinelのビルドは[GitHub Actions](https://github.com/OrzSabaku/dotfiles/actions/workflows/native-scripts.yml)で行います。
対象は現在のOmarchy端末向けのLinux x86_64です。他のOS・CPUには対応していません。
Spinelは実機で検証した`c1d162f68eb5d38fbc869f63c5615897b82b6243`に固定し、Ubuntu 24.04でビルドします。
Rubyでのテスト・RuboCop・生成したバイナリでのテストが成功した場合だけ配布ファイルを保存します。

Spinelは必要なコンパイラー・通常版ランタイム・tmpdirだけをビルドし、
固定リビジョン・Ubuntuの版・CPU・Cコンパイラーの版をキーにキャッシュします。
完全一致するキャッシュがある回は取得・ビルドを省略します。ビルド直後に保存するため、
後段のテストが失敗しても次の実行で再利用できます。Rubyのgemとmiseのツールは各セットアップActionのキャッシュを使います。

手動実行ではActionsの成果物を14日間保存します。`scripts-v*`タグで実行した場合はGitHub Releaseにも添付します。
ローカルのビルドタスクや、chezmoi適用時のダウンロード・インストール処理は設けません。

### 取得と配置

Actions画面の「Run workflow」から実行するか、CLIで起動します。

```sh
gh workflow run native-scripts.yml --repo OrzSabaku/dotfiles --ref main
gh run list --repo OrzSabaku/dotfiles --workflow native-scripts.yml
gh run download <run-id> --repo OrzSabaku/dotfiles --name dotfiles-scripts-linux-x86_64
sha256sum -c dotfiles-scripts-linux-x86_64.tar.gz.sha256
```

アーカイブには`setup-zsh`・`update-zsh-plugins`・`nvim-experiment`の3本が入ります。
既存の同名ファイルと競合しない配置先を選び、3本を同じディレクトリに展開してください。

```sh
mkdir -p ~/.local/bin/dotfiles-native
tar -xzf dotfiles-scripts-linux-x86_64.tar.gz -C ~/.local/bin/dotfiles-native
~/.local/bin/dotfiles-native/nvim-experiment
```

利用には、chezmoiで初期化済みのdotfilesチェックアウトと各コマンドの外部ツールが必要です。
設定・検証スクリプトの場所は実行時にchezmoiのworking treeから取得します。
ネイティブ版`setup-zsh`は同じディレクトリの`update-zsh-plugins`を呼ぶため、更新処理もRubyには戻りません。

### 検証の範囲

通常のテストはRuby版を実行します。CIではビルド後に次のコマンドも実行します。

```sh
bundle exec ruby -Itests tests/native_test.rb
```

プラグイン更新の成功・失敗時のキャッシュ保持、引数の引き継ぎ、バイナリ移動後のパス解決などを確認します。
実際のパッケージ導入やログインシェル変更は行いません。Ubuntu上ではOmarchy専用のセットアップテストはskipされます。

SpinelではCRubyと同じAPIがすべて使えるとは限りません。今回の対象では`Open3.pipeline`が使えなかったため、
標準の`Open3.capture2`で生成内容を取得して構文検証へ渡しています。環境変数をHashで渡す`exec`も避けています。
