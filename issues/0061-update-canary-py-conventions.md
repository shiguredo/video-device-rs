# canary.py のタグ種別・ブランチ検証と規約違反を修正する

- Priority: Low
- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/update-canary-py-conventions
- Polished: 2026-12-06

## 目的

`canary.py` に、タグ付け・ブランチ検証と規約に関する問題がある。

1. `git tag` に `-a` を付けておらず軽量タグを作る。既存のリリースタグ（例: 過去のバージョンタグ）は注釈付きタグであり、canary タグだけ種別が異なる
2. `git push` を現在のブランチに対して無条件に実行する。develop 以外のブランチで実行すると、意図しないブランチとタグが公開される
3. 関数のコメントが実態と合っていない（`git_commit_version` の上に「git コミット、タグ、プッシュを実行」と書かれている、`git_operations_after_build` はビルドを行わない）
4. `count=1,  # 最初の1つだけを更新` と `return  # ユーザーが確認をキャンセルした場合、処理を中断` の末尾コメントは shiguredo-python の「末尾コメントを利用しないこと」に違反。さらに「最初の1つ」の全角・半角間に半角スペースが無い
5. `raise ValueError("Failed to extract the new version after the update.")` はエラーメッセージ末尾のピリオドが規約違反
6. `Optional[str]` はサポート対象 Python（3.12〜3.14）では `str | None` が適切

## 優先度根拠

- Low。リリース補助スクリプトの品質問題であり、通常の開発フローには影響しない
- 誤ったブランチからの push は実害がありうる
- `/review-code` の指摘として確認済み

## 現状

```python
subprocess.run(["git", "tag", new_version], check=True)
subprocess.run(["git", "push"], check=True)
subprocess.run(["git", "push", "origin", new_version], check=True)
```

`git rev-parse --abbrev-ref HEAD` などによるブランチ検証は無い。

## 設計方針

- `git tag -a -m <new_version> <new_version>` に統一する。`-m` にはバージョン文字列を渡す（既存の注釈付きタグと同じ）
- dry-run のタグ付け表示を実際のコマンド全体（`git tag -a -m <new_version> <new_version>`）に合わせる
- `git rev-parse --abbrev-ref HEAD` で現在のブランチ名を取得し、`develop` であることを `main` の `argparse` の後、バージョン更新の前に検証する。異なる場合はバージョン更新・cargo update・コミット・タグ作成・プッシュを行わずに中断する。検証に失敗した場合は、実際のブランチ名と期待する develop を含むエラーメッセージを英語で stderr に出力し（末尾にピリオドを付けない）、終了コード 1 で終了する。`--dry-run` でも同じ検証を行う
- 関数コメントを実態に合わせ、`git_operations_after_build` を実態に合う名前に変更する
- `count=1` の 2 箇所と `main` の `return` 行にある末尾コメントを直前の行に移し、全角半角の間へ半角スペースを入れる
- エラーメッセージの末尾ピリオドを削除する
- `Optional[str]` を `str | None` に統一し、未使用になる `from typing import Optional` を削除する

## 完了条件

- canary タグが注釈付きタグになる
- develop 以外のブランチで実行すると、バージョン更新・cargo update・コミット・タグ作成・プッシュを行わず、実際のブランチ名と develop を含む英語のエラーメッセージ（末尾にピリオドを付けない）を stderr に表示して終了コード 1 で終了する（`--dry-run` でも同じ）
- 本 issue が挙げた規約違反（関数コメントと `git_operations_after_build` の名前、末尾コメント（`count=1` の 2 箇所と `main` の `return` 行）、エラーメッセージ末尾のピリオド、`Optional[str]`、未使用の `from typing import Optional`）が解消している
- `python3 -m py_compile canary.py` が通る
- `--dry-run` で動作確認ができ、タグ付けの表示が `git tag -a -m <new_version> <new_version>` になっている

## 解決方法

{完了時に記入}
