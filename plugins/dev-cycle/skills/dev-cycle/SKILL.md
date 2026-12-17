---
name: dev-cycle
description: Use when asked to work on an Issue, add a feature, or fix a bug and carry it from implementation through to pull requests. Not for investigation or questions only. Issue や機能追加・バグ修正を頼まれ、実装から PR まで進めるときに使う。調査や質問だけのときは使わない。
---

# 開発の進行

Issue の確認から PR を出すまでを、機能ごとに進める。機能一つが PR 一つになる。

## 手順

1. **Issue を確認する**: `dev-cycle:issue` を使う。
2. **方針を決める**: メインのセッションが、変更するファイル・設計・テスト方針と、機能の分け方を決める。機能は、`dev-cycle:pull-request` の「PR」にある行数の目安に収まる大きさに分ける。前の機能に依存するものがあれば順番も決める。画面を追加・変更するときは `dev-cycle:screen-design` に従う。状態ごとの画面デザインを作ったときは、ユーザーの OK をもらってから 3. に進む。ユーザーが Figma などのデザインを渡していれば、作らずにそれを使う。
3. **機能ごとに次を繰り返す**:
   1. ブランチを切る: `dev-cycle:pull-request` の「ブランチ」
   2. 実装: Agent ツール(`model: sonnet`)に任せる。渡すものは次のとおり。
      - 2. で決めた方針をそのまま
      - Issue の要件
      - 画面デザイン(作って OK をもらったもの、またはユーザーから渡された Figma など)があれば、そのリンクかファイルの場所と、それに合わせて画面の状態をすべて作ること。リンクを読めないときに備え、状態の一覧、各状態になる条件、配色・フォント・余白の決まりも文で渡す
      - 最初に `code-quality:readable-implementation` を Skill ツールで読むこと
      - その機能のテストも一緒に書き、テスト・型チェック・lint を実行して結果を報告すること
      - コミットはしないこと
   3. レビュー: `dev-cycle:review`
   4. 1. で切ったブランチのまま、コミットして PR を出す: `dev-cycle:pull-request` の「コミット」と「PR」
4. **報告して止まる**: 出した PR の一覧、マージする順番、残っている問題を報告する。マージはユーザーが行う。リリースは扱わない。

## 決まり

- 数行で済む修正はメインが直接書いてよい。ほかの手順は省かない。
- プロジェクトの CLAUDE.md などに違う決まりがあれば、そちらを優先する。
- `code-quality:readable-implementation` が入っていなければ、その旨を伝えて、なしで進める。
- 各手順の始まりと終わりに、進み具合をユーザーに一言伝える。
- Issue にない問題を見つけたら、直さず報告する。
