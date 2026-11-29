# AVF の権限要求が無期限にブロックする

- Priority: High
- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-avf-authorization-wait-timeout
- Polished: 2026-11-30

## 目的

macOS の AVFoundation バックエンドで、カメラ権限が未決定のときに
`VideoCapture::new` / `new_avf` が無期限にブロックする経路をなくす。
TCC の完了ハンドラが呼ばれない、または応答が返らない環境
（GUI セッションのない SSH / launchd、画面ロック中など）では、
利用側のスレッドが復帰できない。

## 優先度根拠

- High。ハングはエラーと違って利用者が検知・回復できず、プロセス全体を
  止めうる。`VideoCapture::new` は公開 API の入口であり、通常の利用から到達する
- `/review-code` 相当の監査で、権限待ちにタイムアウトが無いことを確認した

## 現状

`src/video_avf.m` の `video_avf_session_create` は、権限が
`AVAuthorizationStatusNotDetermined` のとき `requestAccessForMediaType` を呼び、
`dispatch_semaphore_wait` で完了を待つ。待ち時間は `DISPATCH_TIME_FOREVER` で、
タイムアウトもログも無い。

```c
dispatch_semaphore_wait(sema, DISPATCH_TIME_FOREVER);
```

`AVAuthorizationStatusDenied` / `AVAuthorizationStatusRestricted` の場合は
待機せずに NULL を返す。`src/capture_ffi.rs` の `FfiCaptureImpl::new` は
`session_create` の戻り値が NULL なら `Error::SessionCreateFailed` を返し、
`src/capture.rs` の `VideoCapture::new` / `new_avf` はその結果をそのまま返す。
C 側が戻らなければ、これらの API も戻らない。

`README.md` の「macOS のカメラ権限」と
`skills/shiguredo-video-device/SKILL.md` の macOS の権限の記述は
「応答があるまで戻らない」としており、タイムアウトに触れていない。
`src/capture.rs` の `new` / `new_avf` の rustdoc には権限待ち自体が書かれておらず、
`issues/0062-doc-public-api-backend-differences.md` でも未記載として扱われている。

## 設計方針

- `src/video_avf.m` の `AVAuthorizationStatusNotDetermined` の分岐に、待機時間の
  定数を 1 箇所だけ置く。
  `static const int64_t VIDEO_AVF_AUTHORIZATION_TIMEOUT_NS = 30LL * NSEC_PER_SEC;`
  とし、`dispatch_semaphore_wait` には
  `dispatch_time(DISPATCH_TIME_NOW, VIDEO_AVF_AUTHORIZATION_TIMEOUT_NS)` を渡す。
  30 秒は、ダイアログに気づいて応答するには十分に長く、TCC の応答が返らない
  環境でハングし続けない長さとして選ぶ。定数のコメントにこの根拠を書く
- `dispatch_semaphore_wait` の戻り値が 0 以外なら、`granted` を読まずに NULL を返す。
  タイムアウト時は完了ハンドラがまだ `granted` を書いている可能性があり、
  読むとデータ競合になるため。戻り値が 0 の場合だけ `granted` を確認し、
  NO なら NULL を返す
- タイムアウト後に完了ハンドラが遅れて呼ばれても、完了ハンドラのブロックが
  `sema` と `granted` を捕捉して保持するため安全である。タイムアウト時は
  英語のログを 1 回 `NSLog` で出す
- 権限拒否・制限・タイムアウトのいずれも NULL を返し、成功扱いにしない。
  Rust 側の写像は変更しない。0052 実装前は `Error::SessionCreateFailed`、
  0052 実装後は `Error::DeviceAccessDenied` になる。`DeviceAccessDenied` への
  写像自体は `issues/0052-bug-ffi-error-mapping.md` の範囲とし、本 issue では扱わない
- `src/capture.rs` の `new` / `new_avf` の rustdoc に、macOS では権限未決定時に
  OS のダイアログが出て約 30 秒ブロックし、応答が無い場合はエラーを返すことを書く
  （0052 実装前は `Error::SessionCreateFailed`、実装後は
  `Error::DeviceAccessDenied`）。`README.md` と
  `skills/shiguredo-video-device/SKILL.md` の同じ記述も更新する
- `CHANGES.md` の `## develop` に `[FIX]` エントリを追加する

## 変更対象

- `src/video_avf.m`: タイムアウト定数、`dispatch_semaphore_wait` の待機時間、
  タイムアウト時のログ
- `src/capture.rs`: `VideoCapture::new` / `new_avf` の rustdoc
- `README.md`: macOS のカメラ権限の記述
- `skills/shiguredo-video-device/SKILL.md`: macOS の権限の記述（2 箇所）
- `CHANGES.md`: `## develop` に `[FIX]` エントリ

## 完了条件

- TCC の応答が返らない状況でも `VideoCapture::new` / `new_avf` が 30 秒程度で
  エラーを返す（0052 実装前は `Error::SessionCreateFailed`、実装後は
  `Error::DeviceAccessDenied`）
- 権限拒否・制限・タイムアウトのいずれでも成功扱いにならない
- `VideoCapture::new` / `new_avf` の rustdoc、`README.md`、
  `skills/shiguredo-video-device/SKILL.md` に、権限未決定時のブロッキング、
  最大待ち時間（約 30 秒）、タイムアウト時のエラーが明記されている
- タイムアウト時に英語のログが 1 回出る
- macOS で `cargo build --workspace` /
  `cargo clippy --workspace --all-targets -- -D warnings` /
  `cargo test --workspace` が通る
- `CHANGES.md` の `## develop` に `[FIX]` エントリが追加されている

## 確認方法

- macOS 実機で `cargo run --example camera_preview` を実行し、権限ダイアログを
  30 秒以上放置してエラーで終了することを確認する（0052 実装前は
  `Error::SessionCreateFailed`、実装後は `Error::DeviceAccessDenied`）。
  次に同じ example を実行してダイアログで許可し、キャプチャが開始することを
  確認する
- GUI セッションのない SSH から同じ example を実行し、30 秒程度で
  エラーが返ることを確認する。TCC の状態が未決定の環境が必要
- タイムアウト経路は C 側の待機であり、CI の macOS では再現しにくいため、
  実機で確認する

## スコープ外

- C API のエラーコード出力引数の導入（`issues/0049-bug-avf-device-selection.md` /
  `issues/0052-bug-ffi-error-mapping.md`）は本 issue では行わない。導入済みの
  場合は、タイムアウト経路でも `AVAuthorizationStatusDenied` /
  `AVAuthorizationStatusRestricted` 経路と同じエラーコードを設定する
- 権限拒否を `Error::DeviceAccessDenied` に写像する変更は
  `issues/0052-bug-ffi-error-mapping.md` で扱う
- `startRunning` のブロッキングや、公開 API 全体のバックエンド差の rustdoc は
  `issues/0062-doc-public-api-backend-differences.md` で扱う。本 issue では
  `new` / `new_avf` の権限待ちの記述だけを更新する
- 権限ダイアログの表示や TCC の状態管理自体は OS の責務であり、本 issue では
  変更しない

## 解決方法

{完了時に記入}
