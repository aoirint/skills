# コンテナビルドとリリース

## Bake でパッケージのイメージをビルドする

1. マルチステージ `Dockerfile` と `.dockerignore` をリポジトリルートに置く。ロック済みビルドに必要な
   マニフェスト、ロック、ソース、利用する場合の `VERSION` はコンテキストに含める。資格情報、
   無関係なキャッシュや生成物は除外する。`.gitignore` とは別にコンテキストの境界を検証する。
2. イメージを作るパッケージごとに名前付きの実行用ステージを作り、ルートの `docker-bake.hcl` に
   対応する Bake ターゲットを一つ定義する。イメージ名は `<repo>/<package>` とする。
   スコープ付きのマニフェスト名には、重複しないイメージ名を対応づける。共通の Bake 設定は継承し、
   入力とプラットフォームが同じ Dockerfile ステージを再利用する。
3. 原則として、対象イメージのグループを一つの CI ジョブ、一つの BuildKit ビルダー、一度の Bake 呼び出しで
   ビルドする。共通処理を同じステージに置き、ターゲット間で再利用できるようにする。
   プラットフォーム、ストレージ容量、権限、リリースの境界で必要な場合にジョブを分ける。
   通常のビルドターゲットにレジストリへの push 出力を設定しない。
4. `docker buildx bake --print <group-or-target>` で、解決されたコンテキスト、ステージ、イメージ名、
   タグ、出力先を確認する。同じターゲットに対してレビュー済みビルダーの検査を行い、
   `docker-quality-check` で生成したイメージを確認する。公開は許可されたリリースワークフローで行う。

パッケージのイメージが二つある場合の例。

```hcl
variable "REPO" {
  default = "repo"
}

variable "TAG" {
  default = "local"
}

group "default" {
  targets = ["web", "worker"]
}

target "_workspace" {
  context    = "."
  dockerfile = "Dockerfile"
}

target "web" {
  inherits = ["_workspace"]
  target   = "web"
  tags     = ["${REPO}/web:${TAG}"]
}

target "worker" {
  inherits = ["_workspace"]
  target   = "worker"
  tags     = ["${REPO}/worker:${TAG}"]
}
```

## リポジトリの版を公開用の版に反映する

- ルートの `VERSION` に SemVer を一行だけ記録する。安定版 `X.Y.Z` と、対応するプレリリース形式を受け付ける。
  パース、統合ブランチでの起動、読み取り専用のリリース計画、通常 `v<VERSION>` とする単一の
  不変タグは `github-actions-quality-check` の `version-file-releases.md` に従う。
  読み取り専用の計画で厳密な SemVer 構文と、公開先で扱える変換であることを検証する。
  ビルドメタデータは既定の公開形式に含めない。
- 公開 Python パッケージを含むリリースには、次の曖昧さのない SemVer の範囲を使う。
  プレリリースには連番を明示する。他の識別子を使う場合は、互換性のある変換をプロジェクトで定義・検証する。

  | VERSION | pnpm のパッケージ版とイメージタグ | Python のパッケージ版 |
  | --- | --- | --- |
  | `2.4.0` | `2.4.0` | `2.4.0` |
  | `2.4.0-alpha.1` | `2.4.0-alpha.1` | `2.4.0a1` |
  | `2.4.0-beta.2` | `2.4.0-beta.2` | `2.4.0b2` |
  | `2.4.0-rc.3` | `2.4.0-rc.3` | `2.4.0rc3` |

- 変更のないワークツリーからリリース準備を始める。対象マニフェストだけに `VERSION` から導いた固定値を反映する。
  pnpm の例は、固定した版に組み込みの `version` コマンドがあり、フィルターとオプションに対応する場合に使う。
  それ以外は、選択した各 `package.json` の `version` を構造化編集で更新する。下の pnpm コマンドは、
  一括更新で予定した差分を許容し、コミットとタグの自動作成を無効にする。
  uv コマンドは、ロック更新と同期を一括更新の完了まで延期する。

  ```shell
  pnpm --filter @example/web --fail-if-no-match version 2.4.0-rc.3 --no-git-tag-version --no-git-checks
  uv version --package api --frozen 2.4.0rc3
  ```

- 反映後に対象のルートロックを一度更新し、意図した内部依存の変更も反映する。
  差分を確認し、ロック済みの手順を再現する。`.mise` などの付随する非公開メンバーはリリース対象外にする。
- 統合コミットで、マニフェストと成果物の版をリリース計画と照合する。ビルドの前提とは別に公開対象と
  公開先を記録する。一度ビルドした対象成果物を公開して検証し、検証後に同じコミットへの Git タグ一つと
  リリースを作成する。安定版・プレリリースの公開先は `VERSION` から選ぶ。成果物のダイジェストを記録し、
  再試行時は一致する公開済み成果物を確認して再利用する。競合や既存タグは VERSION 起点の規約に従う。

[Bake の設定][bake]、[Buildx Bake の CLI][cli]、[Semantic Versioning][semver]、
[Python パッケージの版仕様][pep440]、[pnpm のパッケージ版更新][pnpm-version]、[uv のパッケージ版更新][uv]を参照する。

[bake]: https://docs.docker.com/build/bake/reference/
[cli]: https://docs.docker.com/reference/cli/docker/buildx/bake/
[semver]: https://semver.org/
[pep440]: https://packaging.python.org/en/latest/specifications/version-specifiers/
[pnpm-version]: https://pnpm.io/cli/version
[uv]: https://docs.astral.sh/uv/guides/package/
