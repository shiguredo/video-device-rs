# AVF のセッション実行時エラー・中断・デバイス切断が検知できない

- Priority: Medium
- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-avf-runtime-error-observability
- Polished: 2026-12-06

## 目的

`src/video_avf.m` は `AVCaptureSessionRuntimeErrorNotification` と `AVCaptureSessionWasInterruptedNotification` を購読していない。キャプチャ開始後に実行時エラー、システムによる中断、カメラの切断が起きると、`captureOutput` が呼ばれなくなる。AVFoundation はこれらの状態変化を通知するが、`src/video_avf.m` は購読していないため、Rust 側の `FfiCaptureImpl::running` は `true` のままになる。利用者が `start()` を呼んでも `FfiCaptureImpl::start` は C を呼ばずに `Ok(())` を返し、`stop()` は `()` を返すだけで停止理由を伝えず、コールバックも呼ばれない。利用者からは「フレームが止まった」ことしか分からない。

## 優先度根拠

- Medium。キャプチャ開始後の障害が一切観測できず、アプリケーション側で復帰処理が書けない
- macOS の実キャプチャは CI で実行されない。`.github/workflows/ci.yml` の device-test ジョブは macOS で `VIDEO_DEVICE_DEVICE_TEST` を設定せず、`tests/test_capture.rs` のキャプチャテストはスキップされる。この経路は自動検証もされていない
- `/review-code` の重要指摘として確認済み

## 現状

- `src/video_avf.m` 内に `NSNotificationCenter` の使用箇所が無く、`AVCaptureSessionRuntimeErrorNotification` と `AVCaptureSessionWasInterruptedNotification` を購読していない
- `struct VideoSession` は `session` / `input` / `output` / `delegate` / `queue` だけを保持し、通知の observer を保持していない
- `video_avf_session_start` は `startRunning` の直後に `session.running` を確認するだけで、開始後の状態変化を監視していない。`startRunning` 自体の失敗はこの確認で検出できるが、開始後の実行時エラー・中断・切断は検出できない
- `src/capture_ffi.rs` の `FfiCaptureImpl::start` は `self.running` が真なら C の `video_avf_session_start` を呼ばずに `Ok(())` を返す
- `video_avf_session_destroy` は通知の observer を解除する処理を持たない

## 設計方針

- `struct VideoSession` に、`atomic_int faulted` を保持する専用の ObjC オブジェクト（例: `VideoSessionObserver`）と、通知 observer の token を保持する `id` フィールドを runtime error 用と interruption 用に 2 つ追加する。専用オブジェクトは `struct VideoSession` への参照を持たない。`faulted` は専用オブジェクトの `init` で `atomic_init` する。`atomic_int` / `atomic_init` / `atomic_store` / `atomic_load` を使うため、`src/video_avf.m` に `<stdatomic.h>` を include する
- `video_avf_session_create` の成功直前（全フィールドを設定し、0049 / 0052 が実装済みなら成功時の `error_code` も設定した後）に、`object:session->session`、`queue:nil` で `AVCaptureSessionRuntimeErrorNotification` と `AVCaptureSessionWasInterruptedNotification` の observer をそれぞれ登録する。ブロックは専用の ObjC オブジェクトを捕捉し、`atomic_store` で `faulted` を立てる。runtime error では `userInfo[AVCaptureSessionErrorKey]` の error code / description、interruption では `AVCaptureSessionInterruptionReasonKey` を英語の文言で `NSLog` する。`localizedDescription` は OS の言語で返りうるため、そのまま含めてよい。ブロックは `struct VideoSession` を捕捉しない。observer の登録を最後の成功処理にすれば、登録後の失敗経路は無いため解除は不要
- `video_avf_session_start` は、`session->delegate.callback` / `userData` と delegate を設定する前に `faulted` を確認し、真なら負の値（-2）を返す。`video_avf_session_stop` では `faulted` を解除しない（新しい `VideoCapture` を作り直すまで再 `start` 不能とする）
- `video_avf_session_destroy` では、start していない場合も含めて 2 つの observer を `removeObserver:` で解除し、token と専用オブジェクトを nil にしてから既存の破棄処理を行う
- `video_avf_session_faulted` を追加し、`src/video_avf.h` に「faulted なら 1、そうでなければ 0、`session` が NULL なら 0」と宣言する。実装は `atomic_load` で `faulted` を読む
- `src/capture_ffi.rs` の `CaptureOps` に faulted 照会関数を追加する。field の型は `Option<unsafe extern "C" fn(session: *mut ffi::VideoSession) -> i32>` とし、1 のときだけ faulted と判定する。AVF は `Some(video_avf_session_faulted)`、PipeWire は `None` にする。`issues/0044-bug-v4l2-capture-thread-and-enumeration-observability.md` が実装済みで V4L2 の faulted 照会関数が既にある場合は、その field と V4L2 の `Some` を維持し、AVF の `Some` を追加するだけにする（V4L2 を `None` に戻さない）。0044 が未実装なら V4L2 は `None` にする
- `FfiCaptureImpl::start` は `self.running` の早期 return より前に faulted を照会し、真なら `Error::CaptureFaulted` を返す。C の `session_start` が負の値を返した場合も faulted を再照会し、真なら `Error::CaptureFaulted` を返す（0044 と同じ扱い）。`self.running` はどちらの経路でも変更しない（`stop()` / `Drop` が C の `session_stop` を呼んで delegate 解除と queue の drain を行うため）
- 非同期のエラーコールバックや新しい公開 API は追加しない。`Error::CaptureFaulted` の doc / `Display`、`VideoCapture::start` / `stop` の doc、`src/lib.rs` の crate doc、README、`skills/shiguredo-video-device/SKILL.md` を AVF の実行時エラー・中断・切断にも対応した表現に更新する。`stop()` では faulted が解除されないことと、faulted 後は新しい `VideoCapture` を作り直す必要があることを明記する
- `AVCaptureSessionInterruptionEndedNotification` は購読しない。中断終了後の自動再開には依存せず、faulted は `stop()` では解除しない

## 変更対象

- `src/video_avf.m`: `faulted` 状態、通知 observer の登録・解除、runtime error / interruption の処理、`<stdatomic.h>` の include
- `src/video_avf.h`: `video_avf_session_faulted` の宣言（faulted なら 1、そうでなければ 0、`session` が NULL なら 0）
- `src/capture_ffi.rs`: `CaptureOps` の faulted 照会、`FfiCaptureImpl::start` の faulted チェックと doc 更新
- `src/error.rs`, `src/capture.rs`, `src/lib.rs`: `Error::CaptureFaulted` と `VideoCapture::start` / `stop` の doc / `Display`
- `README.md`, `skills/shiguredo-video-device/SKILL.md`: macOS の faulted 挙動
- `CHANGES.md`: `## develop` に `[FIX]` エントリ
- `tests/test_capture.rs`: macOS 実機用の手動テスト

## 完了条件

- 通知を受信した後の次の `start()` が、`stop()` の有無にかかわらず `Error::CaptureFaulted` を返す
- `video_avf_session_faulted` が faulted なら 1、そうでなければ 0、`session` が NULL なら 0 を返し、`CaptureOps` の field 型と一致する
- `stop()` では faulted は解除されず、利用者は新しい `VideoCapture` を作り直す必要がある（doc に明記する）
- 正常な `stop()` 後の再 `start()` は従来どおり成功する（faulted でない場合）
- 通知の登録・解除が対になっており、`video_avf_session_destroy` 後に observer が残らない（コードレビューで確認）
- 通知ブロックは `struct VideoSession` を捕捉せず、`destroy` 後の in-flight ブロックが C 構造体を参照しない（コードレビューで確認）
- 通知受信時に runtime error の error code / interruption の reason を含む英語のログが出る
- 既存の正常系キャプチャが変わらない（macOS 実機で通常のフレーム受信が継続する）
- `tests/test_capture.rs` に `VIDEO_DEVICE_DISCONNECT_TEST` を設定した macOS 実機でだけ実行する `test_capture_runtime_error` が追加され、CI ではスキップされる
- `Error::CaptureFaulted` の doc / `Display`、`VideoCapture::start` / `stop` の doc、`FfiCaptureImpl::start` の doc、`src/lib.rs` の crate doc、README、`skills/shiguredo-video-device/SKILL.md` が AVF の挙動と一致する
- `issues/0044-bug-v4l2-capture-thread-and-enumeration-observability.md` が実装済みの場合、V4L2 の faulted 検知（`Some(video_v4l2_session_faulted)` と負の戻り値後の再照会）が維持される
- `CHANGES.md` の `## develop` に `[FIX]` エントリが追加されている
- `video_avf_session_create` が 0049 / 0052 の `error_code` 出力引数を持つ場合、成功時の `error_code` 設定後に observer を登録し、両方が成立する
- macOS で `cargo fmt --all --check`, `cargo check --workspace`, `cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings` が通る
- macOS 実機で確認できる手順が issue に残っている（下記「確認手順」）

## 確認手順

1. 外部 USB カメラを接続する
2. `tests/test_capture.rs` に `test_capture_runtime_error` を追加する。`VIDEO_DEVICE_DEVICE_TEST` と `VIDEO_DEVICE_DISCONNECT_TEST` が設定され、`VIDEO_DEVICE_ID` に外部カメラの `unique_id` が指定されているときだけ実行する。`VIDEO_DEVICE_ID` が未設定ならスキップする。macOS (AVF) でのみ実行し、CI では `VIDEO_DEVICE_DISCONNECT_TEST` を設定しないため実行されない
3. テストは `start()` 後に数フレーム受信し、「カメラを抜いてください」と表示して 10 秒待つ。その間に USB カメラを抜く
4. テストは `stop()` を呼んでから `start()` を呼び、`Err(Error::CaptureFaulted)` を確認する
5. 通常系は `cargo run --example camera_preview` でフレームが表示されること、および通常の `stop()` 後の再 `start()` が成功することを確認する
6. `AVCaptureSessionWasInterruptedNotification` は macOS 実機で意図的に発生させにくいため、observer が登録され、runtime error と同じ `faulted` 処理を行うことをコードレビューで確認する。可能ならスリープ / 復帰などで確認する

## スコープ外

- 非同期のエラーコールバックや新しい公開 API の追加。既存の `Error::CaptureFaulted` で通知する
- `AVCaptureSessionInterruptionEndedNotification` の購読と、中断終了後の自動再開。faulted は `stop()` では解除せず、新しい `VideoCapture` を作り直す
- `AVCaptureSessionDidStopRunningNotification` の購読。正常停止と区別できないため、runtime error と interruption だけを扱う

以下の issue は同じファイルまたは同じ関数を変更する。先に実装された側の変更を維持し、後から実装する側で取り込むこと。

- `issues/0044-bug-v4l2-capture-thread-and-enumeration-observability.md`: `CaptureOps` の faulted 照会と `Error::CaptureFaulted` の doc 更新が重複する。0044 が実装済みの場合は V4L2 の `Some(video_v4l2_session_faulted)` を維持する
- `issues/0055-bug-mf-capture-thread-hardening.md`: `Error::CaptureFaulted` の doc / `Display` の panic 限定表現の更新が重複する。0055 が実装済みの場合はその文言を維持し、AVF の実行時エラー・中断・切断を追記する
- `issues/0049-bug-avf-device-selection.md` / `issues/0052-bug-ffi-error-mapping.md`: `video_avf_session_create` に `error_code` 出力引数が追加される。実装済みの場合は成功時の `error_code` 設定後に observer を登録する
- `issues/0057-hardening-avf-session-lifecycle.md`: `video_avf_session_destroy` が `video_avf_session_stop` を先に呼ぶ形に変わる。実装済みの場合は observer の解除をその前に行う

## 解決方法

{完了時に記入}
