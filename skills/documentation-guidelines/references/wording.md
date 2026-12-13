# Wording

Each section shows wording that a reader cannot follow on its own, or that leans on negation, and how to rewrite it. Examples are given in English and Japanese; apply the same idea to any language.

## 1. Phrases that depend on missing context

The reader meets a sentence with only the artifact in hand, and often only that one sentence. A phrase whose meaning lives in the conversation, or in a distant part of the artifact, leaves the reader guessing.

| Before | After |
| --- | --- |
| Use the new approach for retries. | Retry with exponential backoff, up to five times. |
| 例の件の対策として，キャッシュを無効化する． | 古い設定が読まれる問題を防ぐため，キャッシュを無効化する． |
| Option B is enabled by default. | Strict mode is enabled by default. |
| 前述のとおり設定する． | `timeout`を30秒に設定する(「接続設定」の節を参照)． |

Look for three kinds of phrases:

- Labels coined during the work: "option B", "the second plan", 「例の件」
- Relative words with no anchor: "new", "old", "the fix", 「さっきの」
- Pointers to text the reader may never have read: "as above", 「前述のとおり」

Replace each with the thing itself, or add a link the reader can follow.

## 2. Literal translations

A word-by-word translation keeps the surface of the source and loses what it means. Read the source sentence, decide what it is telling the reader, and write that meaning in natural target-language wording.

| Source | Literal | Meaning-based |
| --- | --- | --- |
| The function returns early if the list is empty. | リストが空なら関数は早く返る． | リストが空なら，関数はそこで処理を終えて戻る． |
| Make sure the server is running. | サーバーが動いていることを確実にする． | サーバーが起動していることを確認する． |
| This PR addresses the flaky test. | このPRは不安定なテストに対処する． | このPRで，結果が安定しないテストを直す． |
| 設定ファイルを読み込めない場合はエラーにする． | In the case that the config file cannot be read, make it an error. | Fail with an error if the config file cannot be read. |
| 動作を確認済み． | Operation confirmed. | Tested on Ubuntu 24.04. |

The same applies to terms. Use the term the target-language reader already knows for the concept, even when it differs from a dictionary rendering of the source word. When the source is vague, as in the last row, find out what it refers to and write that.

## 3. Unnecessary negation

A negative sentence tells the reader what something is not, and leaves them to work out what it is. Say what it is.

| Before | After |
| --- | --- |
| The cache is not shared between processes. | Each process keeps its own cache. |
| Do not use relative paths. | Use absolute paths. |
| この値はユーザーIDとは区別される． | この値はセッションごとに発行される識別子である． |
| 空の入力でも失敗しない． | 空の入力には空のリストを返す． |
| This is not a replacement for code review. | (Delete, unless readers are known to treat it as one.) |

Keep the negation when the sentence would mean something substantially different without it:

- A prohibition with no single affirmative counterpart: "Never commit the `.env` file."
- A correction of a misunderstanding readers are likely to have: "`--force` does not skip validation."
- A limitation the reader must know: 「Windowsには対応していない．」

## Quick test

Cover everything around a sentence and read it alone. If you cannot tell what it refers to, what it means, or what is actually true, rewrite it.
