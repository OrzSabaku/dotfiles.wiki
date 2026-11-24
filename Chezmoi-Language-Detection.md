# chezmoi原本の言語判定

chezmoi原本のGitHub上の言語判定は、`.gitattributes`で明示する。
`chezmoi:modify-template`を含むファイルは個別に列挙し、追加時に追記する。

## 拡張子だけでは判定できない

`modify_settings.json`などの原本は、配置先と同じ拡張子でもGoテンプレートを含む。
Neovimでは`chezmoi:modify-template`を検出して、通常のJSON/TOMLと区別する。
Gitの属性指定はパスに基づくため、同じ内容判定を`.gitattributes`には書けない。
Linguistにも、リポジトリごとに独自の内容判定を追加する設定はない。

## modelineや自動生成は採用しない

LinguistはVim・Emacsのmodelineによる言語指定に対応している。
ただし、chezmoiの宣言に加えて言語指定をファイル内に持つと、管理箇所が移るだけで混乱も招く。
言語判定だけを目的としたシェバンの追加も見送る。

CIでマーカーを検索し、`.gitattributes`を生成することはできる。
GitHubの表示へ反映するには、生成結果のコミット・送信まで運用する必要がある。
少数の指定のために生成処理と自動コミットの保守を増やすことになるため、当面は手書きを続ける。

## 追記漏れが問題になったら

将来の案として、マーカー付きファイルの属性が未指定ならCIを失敗させる確認だけを検討する。
この方法なら、属性の修正は人が行い、自動コミットは不要になる。現時点では導入しない。

## 参考

- [Gitの属性指定](https://git-scm.com/docs/gitattributes)
- [Linguistの属性指定とmodeline](https://github.com/github-linguist/linguist/blob/main/docs/overrides.md)
- [Linguistの内容判定規則](https://github.com/github-linguist/linguist/blob/main/lib/linguist/heuristics.yml)
