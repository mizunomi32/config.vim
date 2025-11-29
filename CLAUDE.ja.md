# CLAUDE.md

このファイルは、このリポジトリで作業する際にClaude Code (claude.ai/code) にガイダンスを提供します。

## 概要

これはLazyVimベースのNeovim設定です。LazyVimは、lazy.nvim上に構築されたフレームワークで、スペックベースのカスタマイズシステムと合理的なデフォルト設定を提供します。

## よく使うコマンド

### プラグイン管理
- `:Lazy` - lazy.nvim UIを開いてプラグインを管理
- `:Lazy update` - すべてのプラグインを更新
- `:Lazy sync` - 不足しているプラグインをインストールし、既存のものを更新
- `:Lazy clean` - 未使用のプラグインを削除
- `:Lazy check` - プラグインの更新を確認
- `:Lazy restore` - lazy-lock.jsonのバージョンにプラグインを復元

### コードフォーマット
- Luaファイルのフォーマット: styluaを使用（stylua.tomlで2スペースインデント、120カラム幅に設定）
- フォーマットは通常LazyVimで`<leader>cf`にバインドされています
- Masonで管理されるフォーマッターは`:Mason`で利用可能

### LSPとツール管理
- `:Mason` - Mason UIを開いてLSPサーバー、リンター、フォーマッターを管理
- `:LspInfo` - 現在のバッファのLSPサーバーステータスを表示
- `:checkhealth` - Neovimとプラグインのヘルスチェックを実行

### 開発とテスト
- 設定ファイル修正後は、Neovimを再起動するか`:source $MYVIMRC`を使用
- 新しいプラグイン設定をテストするには、`lua/plugins/`に追加して`:Lazy sync`を実行
- Luaエラーの確認: `:messages`または`:checkhealth`

## アーキテクチャ

### 初期化フロー
1. `init.lua`（エントリーポイント）→ `config.lazy`を読み込み
2. `config/lazy.lua`がlazy.nvimをブートストラップ（存在しない場合は自動クローン）
3. lazy.nvimがプラグインスペックを処理:
   - LazyVimコア（`LazyVim/LazyVim`）を読み込み
   - `lua/plugins/`からすべてのファイルを自動インポート
4. 設定モジュールの読み込み:
   - `config/options.lua`（即座に）
   - `config/keymaps.lua`（VeryLazyイベント時）
   - `config/autocmds.lua`（VeryLazyイベント時）

### プラグイン仕様システム

**重要な概念**: `lua/plugins/`内のすべてのファイルは、プラグイン仕様として自動的に読み込まれます。各ファイルは、プラグイン仕様を含むLuaテーブル（またはテーブルの配列）を返す必要があります。

**構造例**:
```lua
return {
  -- 新しいプラグインを追加
  { "author/plugin-name" },

  -- LazyVimプラグイン設定を上書き
  {
    "plugin/name",
    opts = { setting = value },
  },

  -- 関数で設定を拡張
  {
    "plugin/name",
    opts = function(_, opts)
      -- optsテーブルを変更
      table.insert(opts.list, "new-item")
    end,
  },
}
```

**重要**: `lua/plugins/example.lua`ファイルは、早期リターン（`if true then return {} end`）によって無効化されています。これはドキュメント専用です。

### 設定拡張パターン

この設定はLazyVimのデフォルトを置き換えるのではなく、拡張します:
- `config/options.lua` - エディタオプションを追加（LazyVimのデフォルトを拡張）
- `config/keymaps.lua` - キーバインディングを追加（LazyVimのデフォルトを拡張）
- `config/autocmds.lua` - 自動コマンドを追加（LazyVimのデフォルトを拡張）

LazyVimの自動コマンドを上書きするには、`lazyvim_`プレフィックスを付けて無効化します。

### 遅延読み込み戦略

- **LazyVimプラグイン**: デフォルトで遅延読み込み
- **カスタムプラグイン**: 別途設定しない限り起動時に読み込み（config/lazy.luaの`defaults.lazy = false`を参照）
- **VeryLazyイベント**: キーマップ/自動コマンドに使用され、起動パフォーマンスを向上

### ツール統合アーキテクチャ

3つの主要システムが連携:
1. **Mason**（`williamboman/mason.nvim`）: LSPサーバー、フォーマッター、リンターをインストール
2. **nvim-lspconfig**: 言語サーバーを設定
3. **Treesitter**: シンタックスハイライトとパースを提供

**言語サポート追加のパターン**:
```lua
-- lua/plugins/mylang.luaに記述
return {
  -- lspconfigでLSPをインストール
  {
    "neovim/nvim-lspconfig",
    opts = {
      servers = {
        mylang_ls = {
          -- LSP設定をここに
        },
      },
    },
  },

  -- パーサーがインストールされていることを確認
  {
    "nvim-treesitter/nvim-treesitter",
    opts = function(_, opts)
      vim.list_extend(opts.ensure_installed, { "mylang" })
    end,
  },

  -- ツールがインストールされていることを確認
  {
    "williamboman/mason.nvim",
    opts = {
      ensure_installed = { "mylang-formatter" },
    },
  },
}
```

### 状態ファイル

- `lazy-lock.json` - プラグインのバージョンを特定のコミットにロック（バージョン管理すること）
- `lazyvim.json` - LazyVimメタデータと有効化されたextrasを追跡
- `.neoconf.json` - 言語サーバーのNeoconf設定

## ファイル修正ガイドライン

### プラグイン追加時
- `lua/plugins/`に新しいファイルを作成（例: `lua/plugins/git.lua`）
- プラグイン仕様を含むテーブルを返す
- `:Lazy sync`を実行してインストール

### options/keymaps/autocmds修正時
- `lua/config/`内のファイルを編集
- optionsは即座に読み込まれ、keymaps/autocmdsはVeryLazy時に読み込まれます
- ファイルをソースするかNeovimを再起動して適用

### 言語サポート追加時
- 利用可能な場合はLazyVim extrasをインポート: `{ import = "lazyvim.plugins.extras.lang.typescript" }`
- そうでない場合は3システムパターンを使用（Mason + LSPConfig + Treesitter）

### フォーマット基準
- Luaファイルはstylua.toml設定に従う必要があります（2スペース、120カラム）
- 設定ルートから`stylua .`を実行してすべてのLuaファイルをフォーマット

## パフォーマンスに関する考慮事項

- パフォーマンスのため組み込みプラグインを無効化（`config/lazy.lua`参照）: gzip、tar、zip、tohtml、tutor
- バージョン固定を無効化（`version = false`）。多くのプラグインの安定版リリースが古いため
- プラグイン更新は自動的にチェックされますが、通知は無効化（`checker.notify = false`）
