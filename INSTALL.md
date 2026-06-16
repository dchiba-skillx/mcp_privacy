# インストールガイド

Privacy Guard MCP を Claude Code 環境にセットアップする手順をまとめます。

**おすすめ**: 下の「方法A: Claude Code にインストールを任せる」を使うと、コピペ1回で大半が自動で完了します。

> ⚠️ **重要**: インストール完了後、**必ず [SECURITY_SETUP.md](./SECURITY_SETUP.md) を読んで設定してください**。
> Privacy Guard MCP は単体では防御として機能しません。settings.json での強制設定とセットで初めて「機密データがAIに渡らない」状態が成立します。

---

## 方法A: Claude Code にインストールを任せる（推奨・5〜10分）

以下のプロンプトをまるごとコピーして、Claude Code（VS Code拡張 or CLI）に貼り付けてください。
Claude Code が前提確認 → clone → 仮想環境作成 → 依存インストール → テスト → MCP登録までを安全に実行します。

### コピペ用プロンプト

````text
shift-ai-inc/aibuddy-chiba リポジトリの tool/mcp_privacy をローカルにセットアップして、
Claude Code のMCPサーバーとして登録してください。以下の手順で安全に進めてください。

## 前提確認
1. python3.12 がインストールされているか確認 (`python3.12 --version`)
   - 入っていなければ macOSなら `brew install python@3.12` を案内して止まってください
   - Windowsなら https://www.python.org/downloads/ を案内して止まってください

## セットアップ
2. 任意のディレクトリ（例: ~/dev/）に移動して clone
   - `git clone https://github.com/shift-ai-inc/aibuddy-chiba.git`
3. `aibuddy-chiba/tool/mcp_privacy` に移動
4. `python3.12 -m venv .venv-312` で仮想環境作成
5. `source .venv-312/bin/activate` してから `pip install -e ".[dev]"`
6. `pytest` を実行し、97テスト全件 passed を確認

## Claude Code 登録
7. `~/.claude.json` をバックアップ（`cp ~/.claude.json ~/.claude.json.bak`）
8. `~/.claude.json` の `mcpServers` セクションに以下を追加してください。
   既存の他MCPサーバー設定は絶対に消さないこと。
   `<ABSOLUTE_PATH>` は `pwd` の結果（mcp_privacyディレクトリの絶対パス）に置換してください。

   {
     "privacy-guard-mcp": {
       "command": "<ABSOLUTE_PATH>/.venv-312/bin/python",
       "args": ["-m", "privacy_guard_mcp.server"],
       "cwd": "<ABSOLUTE_PATH>"
     }
   }

9. 編集後、JSON構文が壊れていないか `python3 -m json.tool ~/.claude.json > /dev/null` で確認
10. 私に「Claude Code を再起動してください」と案内してください

## 注意
- 既存の ~/.claude.json の他のMCP設定を絶対に削除しないこと
- 各ステップで失敗したら即停止して報告
- Python 3.12が無い場合は brewインストールを促して止まる
````

### 完了後の確認

1. Claude Code を再起動
2. チャットで `/mcp` を実行し、`privacy-guard-mcp` が **`connected`** になっていれば成功
3. 試しに「`pg_check_rules` でマスキングルールを確認して」と話しかけてみる

---

## 方法B: 手動でインストール（自分でコマンドを叩きたい人向け）

### 1. リポジトリをclone

```bash
git clone https://github.com/shift-ai-inc/aibuddy-chiba.git
cd aibuddy-chiba/tool/mcp_privacy
```

### 2. Python仮想環境とインストール

Python 3.11以上が必要（推奨: 3.12）。

```bash
python3.12 -m venv .venv-312
source .venv-312/bin/activate     # Windows: .venv-312\Scripts\activate
pip install -e ".[dev]"
```

### 3. 動作確認

```bash
pytest
# → 97 passed と表示されればOK
```

### 4. Claude Code への登録

`~/.claude.json` を開き、`mcpServers` セクションに以下を追加します。
**`<ABSOLUTE_PATH>` は `pwd` で表示される絶対パスに置き換えてください**。

```json
{
  "mcpServers": {
    "privacy-guard-mcp": {
      "command": "<ABSOLUTE_PATH>/.venv-312/bin/python",
      "args": ["-m", "privacy_guard_mcp.server"],
      "cwd": "<ABSOLUTE_PATH>"
    }
  }
}
```

### 5. 環境変数（Google Workspace連携を使う場合のみ）

```bash
cp .env.example .env
# .env を編集して GWS関連の設定を入れる
```

### 6. Claude Code を再起動

再起動後、チャットで `/mcp` を実行して `privacy-guard-mcp` が `connected` になっていることを確認してください。

---

## トラブルシューティング

| 症状 | 対処 |
|------|------|
| `python3.12: command not found` | macOS: `brew install python@3.12` / Windows: 公式インストーラ |
| `pip install` で失敗 | 仮想環境を有効化しているか確認（プロンプトに `(.venv-312)` が出ているか） |
| pytest で fail が出る | Python バージョンが 3.11 未満の可能性。`.venv-312` を作り直す |
| `/mcp` で `connected` にならない | `~/.claude.json` の絶対パスが正しいか・JSON構文が壊れていないか確認 |
| `~/.claude.json` の場所がわからない | macOS/Linux: `~/.claude.json` / Windows: `%USERPROFILE%\.claude.json` |

詰まったら `~/.claude.json.bak`（バックアップ）から復元できます:

```bash
cp ~/.claude.json.bak ~/.claude.json
```

---

## 動作確認の例

セットアップ完了後、Claude Code のチャットで試してみてください:

```
pg_mask_text で「山田太郎 090-1234-5678 yamada@example.com」をマスクして
```

期待される出力:

```
担当: [MASKED_NAME_xxxxxxxx]
電話: [MASKED_PHONE_xxxxxxxx]
メール: [MASKED_EMAIL_xxxxxxxx]
```

このようにマスクされて返ってくれば正常動作しています。
