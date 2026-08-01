# wk-cli

Obsidianを**ナレッジベース**として利用し、日々の作業記録から知識化・アウトプットまでをシームレスに行うための軽量なCLIツールです。
Obsidianを開くことなく、ターミナルからメモやTODOの記録、ノートの作成が可能です。

## 特徴
- 外部ライブラリ（npmパッケージ）非依存。Node.jsの標準機能のみで動作。
- メモを時系列でDailyノートに追記。
- チャットツールへの同時連携（オプション）。

---

## 1. Obsidian側の設定 (Vaultの準備)

### 1-1. フォルダ構成
Vault内に以下のディレクトリを作成してください。
（※各フォルダ名は `config.yaml` で変更可能です）

```md
Vault/
├── Daily/      (デイリーノート保存先)
├── Notes/      (ナレッジ蓄積用)
├── Templates/  (テンプレート保存先)
└── TODO.md     (TODOリスト)
```

### 1-2. テンプレートの作成

`Templates/` フォルダ配下に以下の2つのテンプレートファイルを作成します。
**※ツールは各セクションの区切り線 (`---`) の直前にテキストを追記する仕様のため、必ず `---` を入れてください。**

**① `DailyNoteTemplate.md**`

```md
## Today Focus To Do

- [ ]  
- [ ]  
- [ ]  

---
## Note

---

## Daily Report

---
## Memo

```

**② `NoteTemplate.md**`

```md
## Summary


---
## Detail


---
## References

```

---

## 2. ローカルセットアップ

### 2-1. リポジトリの配置

任意のディレクトリに `wk-cli` ディレクトリを作成し、スクリプトと設定ファイルを配置します。

### 2-2. 実行権限の付与

スクリプトに実行権限を付与します。

```bash
chmod +x ~/wk-cli/wk

```

### 2-3. 設定ファイルの作成

`~/wk-cli` ディレクトリ内に `.env` を作成し、ご自身の環境に合わせてパスを設定します。

```
VAULT=
DAILY=Daily
NOTES=Notes
TEMPLATES=Templates
CHAT_WEBHOOK_URL=
```

### 2-4. PATHを通す (fishシェルの場合)

どこからでも `wk` コマンドを実行できるように、fishシェルで以下のコマンドを**1回だけ**実行します。

```fish
fish_add_path ~/tool/wk-cli

```

※bashやzshをお使いの場合は `~/.bashrc` や `~/.zshrc` に `export PATH="$HOME/tool/wk-cli:$PATH"` を追記して `source` してください。

---

## 3. コマンドの使い方

### 📝 Memo（作業ログの記録）

サブコマンドを省略して直接テキストを渡した場合、自動的に memo として処理されます。
デイリーノートの `## Memo` セクションに、タイムスタンプ付きで作業ログを追記します。
Webhook URLが設定されている場合は、同時にチャットツールへも送信されます。
明示的にサブコマンドを指定することも可能です。

```bash
wk memo "Terraform apply開始"

```

*(結果のイメージ)*
`14:44 Terraform apply開始`

### 💬 インタラクティブモード（引数なし）

引数なしで wk 単体を実行すると、対話式のメニューが起動します


### 📓 Note（ナレッジノートの作成）

指定したディレクトリ・タイトルでノートを新規作成し、デイリーノートの `## Note` セクションにリンクを残します。

```bash
# スペース区切りの場合 (ディレクトリ名 タイトル)
wk note "Terraform OIDC"

# スラッシュ区切りの場合
wk note "Terraform/OIDC"

```

*(結果)*

* `Notes/Terraform/OIDC.md` が作成される
* デイリーノートに `- [[Terraform/OIDC]]` が追記される

### ✅ TODO（タスクの追加）

Vault直下の `TODO.md` の `## TODO` セクションにチェックボックス付きで追記します。

```bash
wk todo "IAM確認"

```

*(結果のイメージ)*
`- [ ] IAM確認`
