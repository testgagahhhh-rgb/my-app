# zenn プロジェクト

## 概要

WSL2 Ubuntu 上で動作する JavaScript サンプルプロジェクトです。
Zenn 記事執筆の練習・検証用として使用しています。

## 主な機能

- `helloworld()` 関数による "hello world" のコンソール出力
- Node.js または ブラウザの開発者ツールで動作確認が可能

## 起動方法

### Node.js で実行

```bash
node main.js
```

### ブラウザで確認（WSL2 環境）

```bash
# VS Code で開く
code main.js

# ブラウザで開く
powershell.exe -Command "Start-Process '\\wsl.localhost\Ubuntu\home\masato\projects\claude-practice\zenn\main.js'"
```

## ファイル構成

| ファイル | 説明 |
|---|---|
| `main.js` | メインスクリプト |
| `CLAUDE.md` | Claude Code 向けプロジェクト設定 |
| `.claude/settings.json` | Claude Code パーミッション設定 |
