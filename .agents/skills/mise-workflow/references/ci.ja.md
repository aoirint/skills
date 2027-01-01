# mise を使う CI

ローカル開発向けに文書化したタスクを、CI の入口にも使う。標準の GitHub Actions 検証ジョブでは、
mise と管理ツールを準備し、`mise run sync` でプロジェクト依存をインストールし、`mise run check` を実行する。

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    with:
      persist-credentials: false

  - name: Setup mise
    uses: jdx/mise-action@c722c743dbd892aaee8cd40b27c07c71f159aa28 # v5.7.0
    with:
      version: "2026.12.22"

  - name: Install Dependencies
    run: mise run sync

  - name: Check
    run: mise run check
```

アクションの `version` 入力にはリポジトリの `min_version` を指定する。検証ジョブのリポジトリ権限は読み取り専用とする。

Setup mise は `mise.toml` と `mise.lock` に従い、リポジトリの標準ツールをインストールする。
アクションはリポジトリのロックファイルを見つけると、ロックを強制してインストールする。
既定のインストール済みツールのキャッシュを使い、ツール一覧はリポジトリの設定で管理する。
特殊な操作に追加ツールが必要なら、その操作の定義に宣言し、必要なジョブだけを調整する。

Install Dependencies は、パッケージマネージャーのロックからプロジェクト依存を復元する。
依存のダウンロードにキャッシュの価値がある場合は、パッケージマネージャーのキャッシュを使う。
成果物を公開するジョブでは、アクションのリリース向けガイダンスに従い、インストール済みツールのキャッシュを無効にする。

入力とキャッシュの挙動は [mise-action の文書](https://github.com/jdx/mise-action/tree/v5.7.0) を参照する。
