# AIツール・部分更新設定

OpenCode 1.x と、Codex・Amp・Pi・Discord の設定管理・編集方法です。

## まず覚えること

1. AI設定の対象切り替えは `chezmoi init` 時の `apps.ai`（`~/.config/chezmoi/chezmoi.toml`）で行う
2. `modify_` テンプレートの対象は `chezmoi re-add` せず、管理元の原本を直接編集する（`re-add` すると部分更新テンプレートが上書きされ、ローカルの認証情報や状態まで取り込んでしまうため）
3. OpenCode 1.x は新しい端末から起動する（miseが環境変数を渡すため）

## 管理方式の違い

認証情報・信頼設定・ウィンドウ状態など、環境ごとに書き換わる値を保護するため、ツールに応じて2つの方式を使い分けています。

| 対象 | 方式 | 管理元の原本 | ローカル状態の扱い |
| --- | --- | --- | --- |
| OpenCode 1.x | 専有ファイル＋環境変数オーバーレイ | `home/dot_config/dotfiles/opencode/` | 既存設定ファイルには触れず残す |
| Codex | `modify_` テンプレート | `home/dot_codex/modify_private_config.toml` | 指定キー以外を保持 |
| Amp | `modify_` テンプレート | `home/dot_config/private_amp/modify_private_settings.json` | 指定キー以外を保持 |
| Pi | `modify_` テンプレート | `home/dot_pi/agent/modify_private_mcp.json` | 指定キー以外を保持 |
| Discord（`apps.ai` 外） | `modify_` テンプレート | `home/dot_config/discord/modify_settings.json` | 指定キー以外を保持 |

## OpenCode 1.x

[`home/dot_config/mise/conf.d/opencode.toml.tmpl`](https://github.com/OrzSabaku/dotfiles/blob/main/home/dot_config/mise/conf.d/opencode.toml.tmpl) が環境変数 `OPENCODE_CONFIG`・`OPENCODE_TUI_CONFIG` を設定し、`~/.config/dotfiles/opencode/` の設定を標準マージで重ねます。

- 設定反映後は、miseの環境を引き継ぐ新しい端末から起動してください。
- 優先順位は次のとおりです（右ほど優先）。
  - 既存のグローバル設定 ＜ 管理設定（`~/.config/dotfiles/opencode/`） ＜ プロジェクト設定
- 既存のユーザー設定や認証情報ファイルは編集しません。

## `modify_` テンプレートの運用

`modify_*` テンプレートは標準入力から既存設定を読み込み、好みの項目だけを `setValueAtPath` で書き換えます。

- 認証情報、信頼設定、ウィンドウ状態、HerdrやAtuinが各ツール向けに生成する連携設定は既存ファイルに残ります（AtuinのMCP連携など管理対象に含めた項目を除く）。
- 設定を追加・変更したい場合は、`chezmoi re-add` を使わず管理元の `modify_*` ファイルを編集し、`chezmoi diff` → `chezmoi apply` で反映してください。
