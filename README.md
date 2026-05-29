# 🌿 Nature Voice

動植物の「声」をAIで翻訳するWebアプリ。センサーデータをシミュレートし、埋め込みAIルールで状態を解釈。詳細はClaude（claude.ai）に直接聞ける。

## デモ

👉 https://[あなたのGitHubユーザー名].github.io/nature-voice/

## 機能

- センサーデータのリアルタイムシミュレーション（水分・電気信号・ストレス）
- 埋め込みAIルールによる自動解釈
- 「Claudeに詳しく聞く」ボタンでclaude.aiに現在のデータを引き渡し
- PWA対応 → スマホのホーム画面に追加してアプリとして起動
- オフライン動作（Service Worker）

## スマホから使う方法

### iOS（Safari）
1. Safariでデモページを開く
2. 下の共有ボタン → 「ホーム画面に追加」
3. ホーム画面のアイコンからアプリとして起動

### Android（Chrome）
1. Chromeでデモページを開く
2. メニュー → 「ホーム画面に追加」 または自動バナーをタップ
3. ホーム画面のアイコンからアプリとして起動

### iOSショートカット（さらに便利に）
「ショートカット」アプリで以下を作成するとSiriやホーム画面1タップで起動できる：

1. ショートカットアプリを開く
2. 「+」→「Webページを開く」アクションを追加
3. URLに `https://[ユーザー名].github.io/nature-voice/` を入力
4. ショートカット名を「Nature Voice」に設定
5. ホーム画面ウィジェットに追加

## GitHub Pagesへのデプロイ

```bash
# 1. リポジトリを作成（名前: nature-voice）
git init
git add .
git commit -m "first commit"
git remote add origin https://github.com/[ユーザー名]/nature-voice.git
git push -u origin main

# 2. GitHub Pages を有効化
# Settings → Pages → Source: main branch / root
```

数分後に `https://[ユーザー名].github.io/nature-voice/` で公開される。

## AIルール（src内に定義）

| 条件 | 判定 |
|------|------|
| 水分 < 30% | 水が必要 |
| 電気信号 > 70mV | ストレス状態 |
| 急激な変化 | 危険アラート |
| 隣接信号パターン一致 | 植物間交信 |

## 今後の拡張アイデア

- [ ] 実際のセンサー（ESP32 + BLE）と接続
- [ ] 記録した時系列データをローカル保存
- [ ] 植物の種類別ルールセット
- [ ] Claude APIで完全自動解釈（オプション）

## 技術スタック

- HTML / CSS / Vanilla JS（依存ゼロ）
- PWA（manifest + Service Worker）
- Claude.ai URL連携（`https://claude.ai/new?q=...`）
