# mise を使う CI

ローカルと CI で同じ mise タスクを使う。次の例では、ツールの準備、プロジェクトの依存関係のインストール、
検証を別のステップにする。

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    with:
      persist-credentials: false

  - name: Setup mise
    uses: jdx/mise-action@c722c743dbd892aaee8cd40b27c07c71f159aa28 # v5.7.0
    with:
      version: "2026.12.17"

  - name: Install Dependencies
    run: mise run sync

  - name: Check
    run: mise run check
```

アクションの `version` 入力にはリポジトリの `min_version` を指定する。検証ジョブのリポジトリ権限は読み取り専用とする。

Setup mise は `mise.toml` に宣言したツールを `mise.lock` からインストールする。
アクションはロックファイルを検出すると、ロックを強制する。検証ワークフローでは既定のツールキャッシュを使う。
特定の操作で使う追加ツールは、そのタスクの定義に宣言する。

Install Dependencies はパッケージマネージャーのロックを使う。検証ワークフローでは、
パッケージマネージャーのダウンロードキャッシュを使う。成果物を公開するワークフローではキャッシュを使わず、
ツールと依存関係をインストールする。Setup mise に `cache: false` を指定する。

入力とキャッシュの挙動は [mise-action の文書](https://github.com/jdx/mise-action/tree/c722c743dbd892aaee8cd40b27c07c71f159aa28) を参照する。
