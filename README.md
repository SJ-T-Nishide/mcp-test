# mcp-test

このリポジトリは、MCP (Model Context Protocol) の動作確認を行うためのテスト用リポジトリです。

現状は `.mcp.json` を使って、Codex CLI を MCP サーバーとして Claude Code から利用できるようにする構成を確認することを目的としています。

`.mcp.json` では、`codex` という名前で Codex MCP サーバーが登録されています。

## 開発手順

### 前提

以下がインストール済みであることを確認してください。

- Node.js / npm
- Codex CLI
- Claude Code

このリポジトリの `.mcp.json` には、Codex を MCP サーバーとして起動する設定が含まれています。

```json
{
  "mcpServers": {
    "codex": {
      "command": "/home/tnish/.nvm/versions/node/v24.15.0/bin/codex",
      "args": [
        "mcp-server"
      ]
    }
  }
}
```

### Claude Code から MCP サーバーを確認する

1. このリポジトリのディレクトリへ移動します。

   ```bash
   cd /home/tnish/projects/mcp-test
   ```

2. Claude Code を起動します。

   ```bash
   claude
   ```

3. Claude Code 内で `/mcp` を実行し、MCP サーバーの接続状況を確認します。

   ```text
   /mcp
   ```

4. `codex` サーバーが表示され、接続済みまたは利用可能な状態になっていることを確認します。

### 動作確認のサンプル

Claude Code から Codex MCP サーバーを呼び出すように依頼します。例えば、Claude Code に次のように入力します。

```text
Codex MCP サーバーを使って、このリポジトリの構成を確認してください。
```

または、より具体的に次のように依頼します。

```text
Codex MCP サーバーに依頼して、.mcp.json の内容を確認し、このリポジトリで何が設定されているか説明してください。
```

Codex 側でリポジトリのファイルを読み取り、`.mcp.json` に登録された MCP サーバー設定について説明できれば、基本的な接続確認は完了です。

### 変更をコミットする基本的な git フロー

変更内容を確認します。

```bash
git status
git diff
```

必要なファイルをステージします。

```bash
git add README.md
```

コミットを作成します。

```bash
git commit -m "Add README for MCP test repository"
```

コミット後に状態を確認します。

```bash
git status
```
