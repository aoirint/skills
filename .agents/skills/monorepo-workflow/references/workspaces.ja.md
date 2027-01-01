# ワークスペース構成と例

## タスク入口を選ぶ

表は公開 mise タスク名の例。利用者が単独で呼ぶ操作に入口を設ける。
`check` はワークスペースで必須の Lint とテストを実行する。ルートの `dev`、`build`、`preview`、
`deploy` はワークスペース全体の操作がある場合に使う。アプリを一つだけ届ける構成も含む。

| ワークスペース | 構成 | ワークスペースの入口 | パッケージの入口 |
| --- | --- | --- | --- |
| pnpm | Web アプリ一つと共通パッケージ | 製品全体の `dev`、`check`、`build`、`preview`、`deploy` | ライブラリ単独の `shared:test` |
| pnpm | 主 Web アプリと独立したワーカー | 両方を起動する `dev`、両方を検証する `check` | 個別操作の `web:preview`、`worker:deploy` |
| pnpm | 一括ビルドの対象が決まっている複数アプリ | 定めた対象の `check`、`build` | アプリ単独の `web:dev`、`admin:deploy` |
| uv | API アプリ一つと共通プロジェクト | 製品全体の `dev`、`check`、`build`、`preview`、`deploy` | ライブラリ単独の `shared:test` |
| uv | 主 API と独立したワーカー | 両方を起動する `dev`、両方を検証する `check` | 個別操作の `api:dev`、`worker:deploy` |
| uv | 一括ビルドの対象が決まっている複数サービス | 定めた対象の `check`、`build` | サービス単独の `api:dev`、`worker:deploy` |

集約する対象と前提の順序を明示する。一括デプロイでは、公開するグループと途中失敗時の再実行単位を
決める。主アプリでも、単独の操作にはパッケージ名を付ける。パッケージ名の重複を解消する方法と
サフィックスの位置は `mise-workflow` に従う。

## パッケージと設定を選ぶ

- **pnpm。** ルートの `pnpm-lock.yaml` を使う。パッケージ選択には
  `pnpm --filter @example/web --fail-if-no-match run preview` のように正確なマニフェスト名を指定する。
  スクリプトが使うパッケージと作業ディレクトリを確認する。
- **uv。** ルートの `uv.lock` を使い、`uv run --locked --package api …` のように
  `[project].name` を指定する。パッケージ選択で決まるのは環境。メンバー基準の相対パスが必要なら、
  `uv --directory apps/api run --locked --package api <command>` のように作業ディレクトリも指定する。
  環境とパスは実際のコマンドで確認する。

## 共通ルールを置き、固有の差分を絞る

- **TypeScript と Biome。** 共通の TypeScript 設定はルートの `tsconfig.json` を既定にする。
  厳格な型検査を使い、コンパイラ設定と対象ファイルは設定ファイルに書く。異なるプロジェクト設定が必要な
  メンバーは共通設定を継承する。mise では `tsc --project tsconfig.json` のように設定を選ぶだけにする。
  Node.js で直接実行する `.mts` には、採用版の Node.js が推奨する TypeScript 設定を適用する。
  Biome はルートの `biome.json` を既定とし、固定した版の推奨ルールと共通の整形設定を使う。
  対象を絞ったルール差分はルートの overrides に置き、CI はファイルを書き換えない検査を使う。
- **Next.js。** アプリ側の `tsconfig.json` にフレームワークの推奨オプション、プラグイン、
  生成型の参照を置き、共通設定を継承する。採用版が `next typegen` に対応する場合は、
  単独の型検査の前に必要な型を生成する。固定した Biome 版が対応する場合は、
  `next: "recommended"` をルートの overrides で対象アプリに絞る。生成ファイルは通常のソース Lint の対象外にする。
- **uv。** Ruff、mypy、pytest の共通設定はルートの `pyproject.toml` に置き、
  `python-quality-check` に従う。メンバー固有の Ruff 設定は `extend`、
  mypy の差分はルートのモジュール別上書きを使う。mise はロック済みの検証コマンドを呼ぶ。
  ツールのルールと対象ファイルは設定ファイルに書く。

[pnpm のフィルター][pnpm]、[uv ワークスペース][uv]、[Node.js の TypeScript 設定][node]、
[Next.js の型生成][next]、[Biome の設定][biome]、[Biome のドメイン][domains]、
[Ruff の設定][ruff]、[mypy の設定][mypy]を参照する。

[pnpm]: https://pnpm.io/filtering
[uv]: https://docs.astral.sh/uv/concepts/projects/workspaces/
[node]: https://nodejs.org/api/typescript.html
[next]: https://nextjs.org/docs/app/api-reference/cli/next#next-typegen-options
[biome]: https://biomejs.dev/reference/configuration/
[domains]: https://biomejs.dev/linter/domains/
[ruff]: https://docs.astral.sh/ruff/configuration/
[mypy]: https://mypy.readthedocs.io/en/stable/config_file.html
