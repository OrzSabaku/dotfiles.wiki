# chezmoiのage暗号化と個人Git設定の共有

個人Git設定 `~/.config/git/config.private`（名前・メール・署名鍵のパス・認証ヘルパー）を age で暗号化し，chezmoi 管理下でマシン間共有します．配置後のファイルは平文（権限600）で，暗号化が守るのは repo / リモート保管時です．

## 仕組み

- **recipient**：暗号化先の公開鍵リストです．`~/.config/chezmoi/recipients.txt`（chezmoi 管理ファイル，1行に1鍵）で指定します．公開情報なので repo に含めて問題ありません
- **identity**：復号用の秘密鍵 `~/.config/chezmoi/key.txt` です．repo の外に置き，マシンごとに異なります．パスワードマネージャ等へバックアップします
- ファイル本文はランダムなファイル鍵で1回だけ暗号化され，その鍵が recipient ごとに包まれて1つの `.age` ファイルに入ります．ファイル数は増えず，サイズだけ recipient 数に応じて増えます（ハイブリッド鍵で1人あたり約2KB）
- 鍵は耐量子ハイブリッド（ML-KEM-768 + X25519，公開鍵は `age1pq1...`，秘密鍵は `AGE-SECRET-KEY-PQ-1...`）を推奨します．`chezmoi age-keygen` の現在の既定はこの形式です．git 履歴に残る blob は後から掘り返されうるため，最初からハイブリッドに揃えます．recipient を混ぜると一番弱い包みが全体の弱点になるので，従来型 recipient は残しません
- `age` コマンドが無くても chezmoi 内蔵 age が使われます（`chezmoi doctor` の `age-command` が info になるのは正常です）．パスフレーズは使わず，秘密鍵ファイル自体を権限600で守ります

## 初回セットアップ

```sh
# 1. 鍵ペアを生成（identity はこのマシンにだけ残し，バックアップも取る）
chezmoi age-keygen --output=~/.config/chezmoi/key.txt

# 2. 表示された公開鍵を ~/.config/chezmoi/recipients.txt へ1行追記し，chezmoi 管理下に置く
# 3. chezmoi.toml に encryption = "age" と [age]（identity / recipientsFile）を設定する
#    （repo の .chezmoi.toml.tmpl が chezmoi init 時に生成します）

# 4. 個人Git設定を暗号化して管理下に置く
chezmoi add --encrypt ~/.config/git/config.private

# 5. 確認：差分が無く，コミット対象が .age ファイルと公開鍵一覧だけであること
chezmoi diff
git status
```

従来型（X25519）鍵からハイブリッド鍵へ回転する場合は，既存の暗号化ファイルが無いことを確認してから，旧鍵を repo の外へバックアップし，新鍵を `key.txt` へ置き，recipients を新鍵に置き換えます．切り替え後は `chezmoi decrypt` 等で疎通を確認します．

## 新しいマシンを追加する

順序が重要です（`chezmoi init` より先に鍵を作ること）．

1. 新マシンで `chezmoi age-keygen --output=~/.config/chezmoi/key.txt` を実行し，公開鍵を控えます
2. 既存マシンで `recipients.txt` へ公開鍵を追記し，`chezmoi apply` で配置します
3. 既存マシンで `chezmoi edit ~/.config/git/config.private` を実行して再暗号化し，commit / push します
4. 新マシンで repo を pull し，`chezmoi init`（encryption 有効で設定を生成）→ `chezmoi apply` します
5. `git config --get user.name` 等で反映を確認し，署名付き commit ができることを確認します

## 日常運用

- 編集は `chezmoi edit ~/.config/git/config.private` で行います．配置先の平文を直接編集しないでください（編集後は `chezmoi apply ~/.config/git/config.private` で再配置します）
- 暗号化を無効化した環境（init で encryption を無効）では対象ファイルは適用されず，既存の平文ファイルも消えません．鍵が無い新規環境でも apply は失敗しません
- マシンを廃止する場合は recipients から外して再暗号化し，対象マシン側の平文ファイルは手動で削除します
- 秘密鍵を1台分失っても，他の identity が残っていれば再暗号化で復旧できます．全台分を失った場合は `config.private` を作り直します

## テストでの扱い

- テストは既定で暗号化を無効化して初期化するため，本番の暗号化ファイルは仮ホームへ適用されません
- 暗号化の専用テストは，その場で生成したテスト鍵で fixture を暗号化した一時ソースを使い，復号結果と権限600を確認します．本番の recipient や鍵はテストに使いません

## repo 更新後の既存マシンでの作業

既存の `config.private` は，暗号化を有効にすると共有設定で置き換わることがあります．切り替える前に，リポジトリ外へ権限 `600` で控えを保存します．

```sh
(
    set -e
    umask 077
    state="${XDG_STATE_HOME:-$HOME/.local/state}/chezmoi"
    mkdir -p "$state"
    backup=$(mktemp -d "$state/git-backup.XXXXXXXX")
    install -m 600 ~/.config/git/config.private "$backup/config.private"
    echo "$backup/config.private"
)
```

1. バックアップ先を確認してから，repo を pull します．
2. 暗号化は既定で無効です．鍵を準備したら `chezmoi init --prompt` を実行し，`Enable chezmoi age encryption` に `yes` と答えます．環境やアプリの選択も再度確認されます．
3. `chezmoi diff ~/.config/git/config.private` で差分を確認します．差分には平文が含まれるため，共有しないでください．残したい設定があれば適用を止め，共有する内容を `chezmoi edit ~/.config/git/config.private` で反映します．差分に問題がなければ `chezmoi apply` を実行します．
4. `git config` の反映と署名を確認します

## 対象外

- SSH 秘密鍵そのものは暗号化対象外です．同じ鍵ペアを同じパスに別途安全にコピーしておくか，マシンごとに鍵を用意する場合は `user.signingkey` の値がマシンで異なるため，`config.private` 全体の共有とは別に設計が必要です
- `~/.config/git/allowed_signers` も非管理のままです（権限600）
