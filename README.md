# claude-memo

技術書の学習内容をマークダウンファイルに構造的に記録するためのClaude Codeプラグイン。

## 機能

- 技術書ごとにマークダウンファイルを作成
- 学習内容を日付付きで構造的に追記
- 自由形式の入力を自動で構造化（見出し、箇条書き、コードブロック等）
- 全プロジェクトで共通のメモディレクトリを使用

## インストール

```bash
claude plugin install https://github.com/kf/claude-memo.git
```

または、ローカルからインストール：

```bash
git clone https://github.com/kf/claude-memo.git
claude plugin install ./claude-memo
```

## 初回設定

プラグインをインストール後、初回実行時に技術書メモの保存先ディレクトリを設定します。

設定は `~/.claude/memo-config.json` に保存され、全プロジェクトで共有されます。

```json
{
  "bookDir": "/Users/username/Documents/tech-books"
}
```

## 使い方

任意のディレクトリで以下のコマンドを実行：

```bash
/memo
```

対話形式で以下の操作ができます：

1. 保存先ディレクトリの確認・変更
2. 既存の技術書ファイルを選択、または新規作成
3. 学んだ内容を入力
4. 自動で構造化されてファイルに追記

## メモの構造例

```markdown
# Clean Architecture

## 学習メモ

### 2026-02-07

#### 依存関係逆転の原則

- 高レベルモジュールは低レベルモジュールに依存してはならない
- 両方とも抽象に依存すべき
- 抽象は詳細に依存してはならない

\`\`\`python
# 例：抽象に依存する設計
class DataRepository(ABC):
    @abstractmethod
    def save(self, data): pass

class MySQLRepository(DataRepository):
    def save(self, data):
        # MySQL固有の実装
        pass
\`\`\`
```

## ライセンス

MIT
