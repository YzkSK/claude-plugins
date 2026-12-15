---
name: issue
description: Use when checking or creating the Issue for a piece of work before starting it, or when asked to open an Issue. 作業の前に対応する Issue を確認・作成するとき、Issue を立ててと頼まれたときに使う。
---

# Issue の確認と作成

## 既存の Issue を探す

- 番号を渡されていれば `gh issue view` で読む。
- なければ `gh issue list --state open --limit 1000` で開いている Issue から同じ内容のものを探す(`--limit` がないと30件しか出ない)。見つかったが同じか確信がなければユーザーに聞く。

## なければ作る

本文案を作る。

- `.github/ISSUE_TEMPLATE/` にテンプレートがあれば必ずそれを使い、題名の付け方やラベルもそれに従う。当てはまらない項目は消す。
- テンプレートがなければ次の形を使う。リポジトリにテンプレートのファイルは追加しない。

| 種類 | 題名 | 項目 |
|---|---|---|
| 機能 | `[Feature] 〇〇` | 「やりたいこと / 解決したい課題」「提案内容」「受け入れ条件」(箇条書き)「補足」 |
| バグ | `[Bug] 〇〇` | 「概要」「再現手順」「期待する動作」「実際の動作」「環境」「補足」 |

- 一つの Issue には一つの要望か不具合だけを書く。
- トークンや個人情報は書かない。

## 立てる

題名と本文の全文をユーザーに見せ、はっきり OK をもらってから `gh issue create` で立てる。本文は `--body-file` で渡す。

最後に番号と URL を伝える。
