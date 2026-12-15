# Gitの個人設定と署名

共有設定は `~/.config/git/config`（chezmoi管理）です。
名前・メール・署名鍵・認証ヘルパーは `~/.config/git/config.private` から読み込みます。
このファイルは chezmoi の age 暗号化で管理し（[chezmoiのage暗号化と個人Git設定の共有](Chezmoi-Encryption)）、暗号化が有効な環境では `chezmoi apply` で復号配置されます。両ファイルとも権限600にします。
署名の検証先 `~/.config/git/allowed_signers` は非管理です。

## 新しい環境で用意するもの

age 暗号化の設定と新しいマシンの追加手順は [chezmoiのage暗号化と個人Git設定の共有](Chezmoi-Encryption) を参照してください。
SSH秘密鍵そのものは別途用意し、dotfilesへコピーしません。

```sh
git config --file ~/.config/git/config.private user.name YOUR_PUBLIC_ALIAS
git config --file ~/.config/git/config.private user.email YOUR_GITHUB_NOREPLY_EMAIL
git config --file ~/.config/git/config.private user.signingkey ~/.ssh/id_ed25519
```

`git config --global` はリンクされた共有原本を書き換えるため、個人情報の保存には使いません。
GitHub CLIの認証ヘルパーを設定し直す場合も、書き込み先を指定します。

```sh
GIT_CONFIG_GLOBAL="$HOME/.config/git/config.private" gh auth setup-git
```

手動で作成・変更した場合は、`chezmoi add --encrypt ~/.config/git/config.private` で暗号化管理下へ戻します。

## SSH署名を検証する

`allowed_signers` に `メールアドレス 鍵種別 公開鍵本体` の形式で登録し、
`config.private` の `gpg.ssh.allowedSignersFile` で指定します。
通常の `git commit` は自動で署名します。検証は `git verify-commit <コミット>` です。
鍵や作者情報が未設定なら署名は失敗します。無署名へ自動で切り替えません。

GitHubでVerifiedと表示するには、公開鍵を署名用として登録します。
認証用の登録とは用途が異なります。登録済みなら重複追加しません。

```sh
gh ssh-key add ~/.ssh/id_ed25519.pub --type signing --title "Git commit signing"
```

登録方法は[GitHubの説明](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key)を参照します。
名前・メールの変更は以後のコミットに適用します。
公開前には、過去の履歴にある作者情報も確認します。
