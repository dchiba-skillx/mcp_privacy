# 🛡️ Privacy Guard MCP

個人情報・機密情報を自動マスキングするMCPサーバー。

Claude Codeがファイル・Google Workspace等を読み取る際に、個人情報が含まれていてもAIに安全に渡せるようにマスキングします。

## 特徴

- **フェイルクローズ設計**: マスキング失敗時はエラーを返す。生データを素通りさせない
- **元データ不変**: 入力ファイルへの書き込みは一切行わない（読み取り専用）
- **揮発メモリ**: マスキングマップはセッション中のメモリのみ。ディスクへの書き出しなし
- **10カテゴリ対応**: 氏名・メール・電話・住所・マイナンバー・APIキー・パスワード・クレジットカード・企業名

## 対応ファイル形式

| ツール | 対象 |
|--------|------|
| `pg_read_file` | テキスト / CSV / Markdown |
| `pg_read_excel` | Excel (.xlsx / .xls) |
| `pg_read_pdf` | PDF |
| `pg_gws_read` | Google Sheets / Docs |
| `pg_mask_text` | テキスト直接入力 |
| `pg_check_rules` | マスキングルール確認 |
| `pg_session_info` | セッション情報確認 |

> 💡 **詳細なインストール手順は [INSTALL.md](./INSTALL.md) を参照**。Claude Code に貼り付けるだけでセットアップが進む「方法A」も用意しています。

## クイックスタート（5分セットアップ）

```bash
# 1. リポジトリをclone（任意の場所でOK）
git clone https://github.com/shift-ai-inc/aibuddy-chiba.git
cd aibuddy-chiba/tool/mcp_privacy

# 2. Python仮想環境とインストール（Python 3.11以上が必要・推奨3.12）
python3.12 -m venv .venv-312
source .venv-312/bin/activate     # Windows: .venv-312\Scripts\activate
pip install -e ".[dev]"

# 3. 動作確認（97テストが全件通過すればOK）
pytest

# 4. 環境変数（Google Workspace連携を使う場合のみ）
cp .env.example .env
```

## Claude Codeへの登録

`~/.claude.json` の `mcpServers` セクションに以下を追加します。
**`/絶対/パス/to/aibuddy-chiba/tool/mcp_privacy` の部分は、cloneした実際のパスに書き換えてください**（`pwd` で確認できます）。

```json
{
  "mcpServers": {
    "privacy-guard-mcp": {
      "command": "/絶対/パス/to/aibuddy-chiba/tool/mcp_privacy/.venv-312/bin/python",
      "args": ["-m", "privacy_guard_mcp.server"],
      "cwd": "/絶対/パス/to/aibuddy-chiba/tool/mcp_privacy"
    }
  }
}
```

Claude Codeを再起動すると `pg_*` ツールが使えるようになります。

### 動作確認

Claude Codeのチャットで `/mcp` を実行し、`privacy-guard-mcp` が `connected` になっていれば成功です。

## 使い方

Claude Codeのチャットで以下のように使います:

```
# ファイル読み取り（個人情報は自動マスキング）
pg_read_file でこのCSVを読んで: /path/to/data.csv

# Excelファイル
pg_read_excel で /path/to/report.xlsx を読んで

# テキスト直接マスキング
pg_mask_text で「山田太郎 090-1234-5678」をマスクして

# Google Sheets（gwscliインストール済みの場合）
pg_gws_read でこのスプレッドシートを読んで: https://docs.google.com/spreadsheets/d/xxx
```

## テスト

```bash
source .venv-312/bin/activate
pytest tests/ -v
# または簡略版: pytest
```

97テスト全件が `passed` になればOK。

## Google Workspace連携（オプション）

`pg_gws_read` を使うには `gws`（gwscli）のインストールが必要です:

```bash
npm install -g @googleworkspace/cli
```

コマンドのパスは `.env` の `PRIVACY_GUARD_GWS_COMMAND` で変更可能です。

## マスキング例

入力:
```
担当: 山田 太郎
メール: yamada@example.com
電話: 090-1234-5678
```

出力:
```
担当: [MASKED_NAME_abc12345]
メール: [MASKED_EMAIL_def67890]
電話: [MASKED_PHONE_ghi11223]
```

## ライセンス

MIT
