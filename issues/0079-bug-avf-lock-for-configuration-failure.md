# AVF の lockForConfiguration 失敗を無視して要求と違う設定で起動する

- Priority: Medium
- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-avf-lock-for-configuration-failure
- Polished: 2026-11-30

## 目的

AVFoundation バックエンドで、`AVCaptureDevice lockForConfiguration:` が失敗した
場合に、`activeFormat` とフレームレートを設定しないままセッションの作成を成功
させる状態を直す。利用者は要求と違う設定のフレームを受け取り続けるが、エラーも
ログも出ない。

## 優先度根拠

- Medium。他のアプリがデバイスの設定ロックを保持している場合など、通常の利用で
  起こりうる。`VideoCaptureConfig` の要求値と実際の設定が一致しないのに成功扱いに
  なる
- `src/video_avf.m` の `video_avf_session_create` は
  `lockForConfiguration:` の戻り値を条件に設定処理を行い、失敗側の処理が無い
- `AVCaptureDevice.lockForConfiguration:` はデバイスの設定に対する排他アクセスを
  要求し、取得できない場合はエラーを返す:
  <https://developer.apple.com/documentation/avfoundation/avcapturedevice/lockforconfiguration()>

## 現状

`src/video_avf.m` の `video_avf_session_create` は次の構造で設定を行う。

```objc
if ([device lockForConfiguration:&error]) {
    /* activeFormat とフレームレートを設定 */
    [device unlockForConfiguration];
}
```

`output.videoSettings` で出力バッファの幅・高さは指定されるが、デバイスの
`activeFormat` とフレームレートはロック取得成功後にだけ設定される。
失敗した場合は `activeFormat` もフレームレートも設定されないまま、
`VideoCapture` の作成は成功する。`src/capture_ffi.rs` の `FfiCaptureImpl::new` は
`video_avf_session_create` が NULL でない限り `Ok` を返し、`config()` は要求値を
返すため、利用者からは要求どおり設定されたように見える。

## 設計方針

- `lockForConfiguration:` が失敗したら `video_avf_session_create` を失敗させる。
  失敗経路では `NSLog` で英語の文言のログを 1 回出し、`error.domain` /
  `error.code` / `error.localizedDescription` を含める。`localizedDescription` は
  OS の言語で返りうるが、ログの文言自体は英語にする。`error` が nil の場合も
  ログを出し、ロックに失敗した事実を残す
- ログを出した後、既存の失敗経路と同じく `free(videoSession)` して NULL を返す。
  `session` / `input` / `output` は ARC のローカル強参照であり、関数から戻るときに
  解放されるため、明示的な `release` は不要
- `lockForConfiguration:` の直前に `error` を `nil` で初期化し、直前の
  `deviceInputWithDevice:error:` の値を引き継がない
- Rust 側は既存の `Error::SessionCreateFailed` のままとする。`Error` は
  `#[non_exhaustive]` ではないため、新しい variant は追加しない
- `issues/0049-bug-avf-device-selection.md` または
  `issues/0052-bug-ffi-error-mapping.md` が実装済みで `video_avf_session_create`
  に `error_code` 出力引数がある場合、ロック失敗経路で `-1`（0052 実装後は
  `VIDEO_ERROR_GENERIC`）を設定する。権限拒否 (`VIDEO_ERROR_ACCESS_DENIED`) とは
  区別する。どちらも未実装の場合は NULL 返却だけでよい。0052 の実装時には、
  本 issue で追加するロック失敗経路も `error_code` の設定対象に含める
- `src/capture_ffi.rs` のエラー写像は変更しない。NULL または `-1` は既存の
  `Error::SessionCreateFailed` になる
- `unlockForConfiguration` はロックに成功した場合だけ呼ぶ現在の構造を維持する。
  ロックに失敗した場合はロックを保持していないため呼ばない
- `activeFormat` とフレームレートの設定ロジックは変更しない。ロックに成功した
  場合の `activeFormat` の近傍選択や fps のクランプは従来どおり best-effort とし、
  `config()` が要求値を返す仕様も変えない
- 失敗経路には、設定に失敗したままセッションを作成しない理由を日本語のコード
  コメントで残す
- `src/capture.rs` の `VideoCapture::new` / `new_avf` の rustdoc と
  `skills/shiguredo-video-device/SKILL.md` の macOS の注意に、設定ロックを取得
  できない場合に `Error::SessionCreateFailed` を返すことを追記する
- `CHANGES.md` の `## develop` に `[FIX]` エントリを追加する
- 設定に失敗した状態でセッションを起動するより、明示的に失敗させる方が
  利用者の誤解を防げる

## 変更対象

- `src/video_avf.m`: `video_avf_session_create` の `lockForConfiguration:` 失敗経路
  （ログ、`free(videoSession)`、NULL 返却、必要なら `error_code` 設定）
- `src/capture.rs`: `VideoCapture::new` / `new_avf` の rustdoc に、macOS で設定
  ロックを取得できない場合に `Error::SessionCreateFailed` を返すことを追記する
- `skills/shiguredo-video-device/SKILL.md`: macOS の注意に、設定ロックを取得できない
  場合に `Error::SessionCreateFailed` を返すことを追記する
- `CHANGES.md`: `## develop` に `[FIX]` エントリを追加する

## 完了条件

- `lockForConfiguration:` が失敗したとき、`video_avf_session_create` が
  `free(videoSession)` して NULL を返し、`VideoCapture::new` / `new_avf` が
  `Error::SessionCreateFailed` を返す
- 失敗時に `NSLog` で英語の文言のログが 1 回出て、`error.domain` /
  `error.code` / `error.localizedDescription` から原因が分かる
- ロック失敗時に `unlockForConfiguration` を呼ばず、ロックに成功した場合だけ
  呼ぶ（コードレビューで確認）
- 0049 または 0052 が実装済みで `error_code` 出力引数がある場合、ロック失敗経路で
  `-1`（0052 実装後は `VIDEO_ERROR_GENERIC`）が設定される（コードレビューで確認）
- ロックに成功する通常の環境では、従来どおり `activeFormat` と fps が設定され、
  既存の正常系キャプチャが変わらない
- `src/capture.rs` の `VideoCapture::new` / `new_avf` の rustdoc と
  `skills/shiguredo-video-device/SKILL.md` の macOS の記述が実装と一致する
- `CHANGES.md` の `## develop` に `[FIX]` エントリが追加されている
- macOS で `cargo fmt --all --check`、`cargo build --workspace`、
  `cargo test --workspace`、
  `cargo clippy --workspace --all-targets -- -D warnings` が通る

## 確認方法

1. macOS 実機で、別プロセスが同じデバイスの `AVCaptureDevice lockForConfiguration:`
   を取得したまま `unlockForConfiguration` せずに待機する小さなプログラムを用意する
2. その間に `VideoCapture::new_avf` を呼び、`Err(Error::SessionCreateFailed)` が
   返ることを確認する
3. ロック競合を再現できない環境では、`lockForConfiguration:` が NO を返したときの
   分岐が、ログを出して `free(videoSession)` して NULL を返すことをコードレビューで
   確認する
4. 通常系として `cargo run --example camera_preview` を実行し、フレームが表示される
   ことを確認する。`activeFormat` と fps の設定ロジックが変わっていないことは
   コードレビューで確認する
5. 失敗時のログに `domain` / `code` / `localizedDescription` が含まれることを確認する

## スコープ外

- `@autoreleasepool` の追加とセッション破棄の整理は
  `issues/0057-hardening-avf-session-lifecycle.md` の範囲。0057 が実装済みの場合は、
  既存の `@autoreleasepool` 内にログを置く
- 実行時エラー・中断・切断の通知購読は
  `issues/0051-bug-avf-runtime-error-observability.md` の範囲
- FFI 全体のエラーコード化と `Error` variant の追加は
  `issues/0052-bug-ffi-error-mapping.md` の範囲。0052 が実装済みの場合は、ロック
  失敗経路に `-1` を設定するだけとする
- 公開 API の rustdoc のバックエンド差の網羅的な整理は
  `issues/0062-doc-public-api-backend-differences.md` の範囲。本 issue は設定ロック
  失敗時の `SessionCreateFailed` だけを追記する
- ロック競合を再現する自動テストは追加しない。macOS の CI ではデバイステストが
  スキップされるため、実機確認とコードレビューで代替する

## 解決方法

{完了時に記入}
