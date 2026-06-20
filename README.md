# openspec-test

openspecのテスト用のリポジトリです。

---

## OpenSpec チュートリアル

### OpenSpec とは

AI（Claude Codeなど）と一緒に開発する際、要件がチャット履歴にしか存在しないと予測不能な結果になりがちです。OpenSpec は「仕様ファイル」を中心に据えることで、**人間とAIが実装前に合意できる**軽量フレームワークです。

- 公式リポジトリ: https://github.com/Fission-AI/openspec

---

### ステップ 1: インストール

Node.js 20.19.0 以上が必要です。

```bash
npm install -g @fission-ai/openspec@latest
```

---

### ステップ 2: プロジェクトの初期化

```bash
cd your-project
openspec init
```

`openspec/` ディレクトリが作成され、AIへの指示ファイルが生成されます。

---

### ステップ 3: 機能を提案する

AIに向けてコマンドを打ちます：

```
/opsx:propose "ユーザー認証機能を追加したい"
```

AIが以下を自動生成します：

```
openspec/changes/ユーザー認証機能/
  ├── proposal.md   ← なぜ作るか・何を変えるか
  ├── specs/        ← 要件とシナリオ
  ├── design.md     ← 技術的アプローチ
  └── tasks.md      ← 実装チェックリスト
```

---

### ステップ 4: 仕様を確認・修正する

生成されたファイルを読んで、AIと合意できているか確認します。
納得いかない部分はファイルを直接編集してOKです（フェーズゲートなし）。

---

### ステップ 5: 実装する

```
/opsx:apply
```

AIが `tasks.md` のタスクを順番に実装していきます。

---

### ステップ 6: アーカイブする

```
/opsx:archive
```

完了した変更を `openspec/changes/archive/` に移動し、仕様を更新します。

---

### 基本的な流れのまとめ

```
propose → (仕様確認・修正) → apply → archive
```

---

### 次のステップ

拡張ワークフロー（`/opsx:verify`、`/opsx:new` など）を使いたい場合：

```bash
openspec config profile
openspec update
```

詳細は[公式ドキュメント](https://github.com/Fission-AI/openspec/blob/main/docs/getting-started.md)を参照してください。
