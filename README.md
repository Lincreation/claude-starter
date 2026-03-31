# Claude Code スターターキット

## セットアップ手順

### 1. 事前準備（ターミナルで実行）
```bash
xcode-select --install
```
ポップアップが出たら「インストール」をクリック（数分かかります）

### 2. Claude Codeアプリをインストール
- https://claude.ai/download からダウンロード
- 招待リンク（1週間無料）: https://claude.ai/referral/_TElsuHn1g
- インストール後、**Option キーを素早く2回押す** で起動できます

### 3. Chrome拡張をインストール
- Chrome ウェブストアで「Claude Code」を検索 → インストール
- これでClaude CodeからChromeのブラウザ操作が可能になります

### 4. このリポジトリをクローン
```bash
cd ~/Desktop
git clone https://github.com/Lincreation/claude-starter.git
cd claude-starter
```

### 5. Claude Codeを起動
- **Option × 2回** で Claude Code を起動
- このフォルダを開いた状態で使い始めましょう

### 6. Chrome拡張をインストール
- Chrome ウェブストアで「Claude Code」を検索 → インストール
- これでClaude CodeからChromeのブラウザ操作が可能になります

### 7. 初期設定（Claude Codeアプリ内）
- **Option キー × 2回** でClaude Codeを起動
- 設定 → Privacy → 「Help improve Claude」を **OFF** にする
- 設定 → Desktop control → **ON** にする（ブラウザ操作に必要）
- モデル選択 → 最新のClaude（Sonnet/Opus）を選ぶ

## このキットに含まれる設定
- **CLAUDE.md**: 日本語対応・基本ルール
- **.claude/settings.json**: 承認プロンプトを最小限にする権限設定
  - Bash、ファイル操作、ブラウザ操作 → すべて自動許可
  - 危険なコマンド（sudo、rm -rf /）のみブロック
