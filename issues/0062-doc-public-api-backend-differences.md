# 公開 API のバックエンド差を doc に明記する

- Priority: Medium
- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/update-public-api-doc-backend-differences
- Polished: 2026-12-06

## 目的

公開 API の契約がバックエンド（macOS AVF / Linux V4L2 / Linux PipeWire / Windows MF）で異なるのに、公開 API の rustdoc（`cargo doc` で生成される doc）がその差を説明していない。クロスプラットフォームで使う利用者が誤用する。
README と `skills/shiguredo-video-device/SKILL.md` にはバックエンド差の記載があるが、rustdoc には反映されていない。

1. `VideoCapture` の auto trait: macOS / Linux は `Send` だが、Windows は `MfCaptureImpl` が `CoInitGuard`（`!Send`）を保持するため `!Send`。`Sync` は全バックエンドで無い。rustdoc の説明文に記載が無い
2. `timestamp_us` の起点: AVF はサンプルの PTS、V4L2 はドライバのタイムスタンプ、MF はストリーム相対の 100ns、PipeWire はグラフ時刻 / `CLOCK_MONOTONIC`。rustdoc は「マイクロ秒」としか書いていない
3. `device_id` の解決規則: AVF は `uniqueID`、V4L2 は `/dev/videoN`、MF はシンボリックリンク、PipeWire は node name。同じバックエンドで列挙した `unique_id()` の値をそのまま渡せること、異なるバックエンドの `unique_id()` は形式が違うため渡せないことが書かれていない。`None` の既定もバックエンドで異なり、V4L2 は `/dev/video0` 固定で列挙結果の先頭とは限らない。存在しない `device_id` の扱いも異なる（AVF は既定デバイスへ無言でフォールバックし、MF は `DeviceNotFound`、V4L2 は現状 `SessionCreateFailed` で 0052 完了後は `DeviceNotFound`、PipeWire はセッションマネージャーの挙動に依存する）
4. `config()` は `new` / `new_*` に渡した要求値を返し、ネゴシエーション結果ではない（AVF は近傍の activeFormat、V4L2 はドライバによる調整、PipeWire は choice 交渉、MF はネイティブフォーマットへフォールバックしうる）。`pixel_format: None` の既定選択もバックエンドで異なる（AVF は 0049 完了後 NV12 → YUY2 → I420、V4L2 は NV12 → YUY2、PipeWire は NV12 優先で YUY2 / I420 も候補、MF は NV12 → YUY2 → I420 → ネイティブ）
5. `start()` の「他バックエンドでは即座に復帰する」は AVF では不正確（`startRunning` はブロックする）。AVF と PipeWire はブロックし、V4L2 と MF は即座に復帰する
6. `VideoFormat` の `min_fps` / `max_fps` はバックエンド依存であり、実際のキャプチャ fps と一致するとは限らない（AVF はデバイスが報告する対応範囲、V4L2 は列挙値で stepwise は最大サイズ 1 件、取得失敗時は 1.0 / 30.0、PipeWire は現状固定 1.0 / 30.0（0048 完了後はデバイス提示範囲 + 取得失敗時 1.0 / 30.0 のフォールバック）、MF は nominal で min = max）
7. `VideoFrame::data` の `len()` は、FFI と MF の NV12 / I420 / YUY2 が `stride * height`（`stride` は行パディングを含みうる）、MJPEG が圧縮ペイロード長。MF の現状の実装は NV12 / I420 が `stride = width`、YUY2 が `stride = width * 2` であり、0055 完了後は `MF_MT_DEFAULT_STRIDE` を反映する。`uv_data` の `len()` は、NV12 が `stride_uv * ceil(height / 2)`、I420 が `stride_uv * ceil(height / 2) * 2`。MF の現状の実装は NV12 が `stride_uv = width`、I420 が `stride_uv = (width + 1) / 2` であり、0055 完了後は `MF_MT_DEFAULT_STRIDE` を反映する。rustdoc に長さの意味が無い。0050 / 0073 で UYVY が追加された場合は、`data` は YUY2 と同じパックド 4:2:2 として扱う
8. `VideoCapture` を drop すると running なら `stop()` と同等のブロッキング停止が走る。rustdoc に無い
9. `new_avf` と macOS の `new()` は権限未決定時に OS のダイアログが出て、許可・拒否まで戻らない。rustdoc に無い。0074 完了後は約 30 秒でタイムアウトし、応答がない場合はエラーになる
10. `Error` の variant の発生源はプラットフォーム依存（例: `ComInitFailed` / `CaptureFaulted` / `DeviceNotFound` は MF、`InvalidUtf8` / `NullPointer` は FFI、`DeviceAccessDenied` / `SessionCreateFailed` / `SessionStartFailed` / `UnsupportedPixelFormat` は FFI と MF の両方、`InvalidCaptureConfig` は MF と 0052 完了後の FFI の NUL バイト `device_id`）。variant 自体は全プラットフォームで定義される。同じ原因が別 variant になることもある。rustdoc に記載が無い。0052 完了後は `BackendUnavailable` が加わり、FFI の写像が細分化される
11. `PixelFormat::Unknown` は公開 variant だが、公開 API の列挙結果とフレームには現状 Unknown が含まれない（各バックエンドの列挙・変換で未知フォーマットを除外している。FFI は C 側、MF は `guid_to_pixel_format`。0055 完了後は MF の `get_configured_format` が Unknown を返しうるが、`new` / `start` が `UnsupportedPixelFormat` として拒否する）。rustdoc に「現状は公開 API に渡されない」ことを書くか、将来のバックエンド追加用であることを明記する。利用者が `PixelFormat::Unknown(u32)` を `pixel_format` に指定すると全バックエンドで `UnsupportedPixelFormat` になることも明記する

## 優先度根拠

- Medium。コードは動くが契約が実態と一致せず、クロスプラットフォーム利用時に誤用を招く
- `/review-code` の重要指摘として確認済み

## 現状

- 1〜11 のバックエンド差は、`src/capture.rs` / `src/device.rs` / `src/error.rs` / `src/types.rs` の rustdoc に契約として整理されていない。一部は既に記載されているが、不足や実装との食い違いがある
- 既存の rustdoc にはバックエンド固有の記述がある（`src/capture.rs` の `start` / `stop`、`src/types.rs` の `VideoCaptureConfig` / `PixelFormat::Mjpeg` / `PixelBuffer`、`src/device.rs` の `name` / `unique_id` など）。
  ただし 1〜11 の契約としては不十分
- `skills/shiguredo-video-device/SKILL.md` には 1〜11 のバックエンド差の大部分が記載されており、README にも一部が記載されている。ただし rustdoc には反映されていない
- `src/capture.rs` の `start` の rustdoc は「他バックエンドでは即座に復帰する」としているが、AVF の `startRunning` はブロックするため実装と一致していない

## 関連 issue

次の issue は本 issue と同じ公開 API の doc または挙動を扱う。本 issue より先に完了した場合は、その結果を維持したうえで 1〜11 の該当項目を追加する。重複する記述を書き直さない。このほか、バックエンドの挙動を変える issue が先に完了した場合も、その結果に合わせる。

- 0029: V4L2 の stride を bytesperline にする。項目 7 の `data.len()` / `uv_data.len()` と `stride` の説明を bytesperline 前提にする
- 0048: PipeWire の `VideoFormat` の fps をデバイス提示範囲にする。項目 6 の PipeWire を「固定 1.0 / 30.0」ではなく「デバイス提示範囲（取得できない場合は 1.0 / 30.0 のフォールバック）」にする
- 0049: AVF の存在しない `device_id` を `DeviceNotFound` にし、`pixel_format: None` の候補を NV12 → YUY2 → I420 にする。項目 3 の AVF のフォールバック記述、項目 4 の AVF の既定選択、項目 10 の `DeviceNotFound` の記述を 0049 の結果に合わせる
- 0050 / 0073: UYVY を追加する。項目 7 の `VideoFrame::data` の長さに UYVY（YUY2 と同じパックド 4:2:2）を含める
- 0051: AVF の実行時エラー・中断・切断で `CaptureFaulted` を返す。項目 5、8、10 を 0051 の結果に合わせる
- 0052: FFI のエラー写像を細分化し `Error::BackendUnavailable` を追加する。項目 10 の variant の発生源を 0052 の写像に合わせる
- 0054: `Error::ComInitFailed` の説明と Windows の COM 初期化要件を `new` / `new_mf` / `enumerate` / `enumerate_mf` の doc に追加する。項目 10 の `ComInitFailed` の記述を 0054 の結果に合わせる
- 0055: MF の stride を `MF_MT_DEFAULT_STRIDE` にし、`CaptureFaulted` の条件と `start` / `stop` の doc を更新する。項目 5、7、8、10 を 0055 の結果に合わせる
- 0074: AVF の権限待ちにタイムアウトを追加する。項目 9 を「応答があるまで戻らない」から「約 30 秒でタイムアウトする」に合わせる。`new` / `new_avf` の権限待ちの記述は 0074 の結果を維持する

## 設計方針

- 本 issue は公開 API の rustdoc だけを対象とする。README / docs / skills と内部 impl の doc は原則変更しない（「スコープ外」参照）
- 変更対象は `src/capture.rs` / `src/device.rs` / `src/error.rs` / `src/types.rs` の公開 API の rustdoc。必要なら `src/lib.rs` のクレート doc も更新する
- 各公開アイテムの rustdoc に、上記 1〜11 の該当するバックエンド差を表または箇条書きで追記する
- 既存の rustdoc に実装と食い違う記述があれば修正する（`start()` の「他バックエンドでは即座に復帰する」など）
- `VideoFormat` / `VideoFrame` の値と `timestamp_us` はバックエンド依存であること、`timestamp_us` は絶対時刻として使えないことを明記する
- `VideoCapture` の Send / Sync と drop の挙動を明記する
- `config()` は要求値であることを明記し、ネゴシエーション結果はフレームの各フィールドを参照するよう案内する
- `VideoDevice::unique_id()` を同じバックエンドで列挙した場合に `VideoCaptureConfig::device_id` へそのまま渡せること、異なるバックエンドの `unique_id()` は形式が違うため渡せないこと、`device_id: None` の既定と存在しない `device_id` の扱いがバックエンドで異なることを明記する
- `pixel_format: None` の既定選択がバックエンドで異なることを明記する（AVF は 0049 完了後 NV12 → YUY2 → I420、V4L2 は NV12 → YUY2、PipeWire は NV12 優先で YUY2 / I420 も候補、MF は NV12 → YUY2 → I420 → ネイティブ）
- `VideoFormat` の `min_fps` / `max_fps` がバックエンド依存であり、実際のキャプチャ fps と一致するとは限らないこと、`VideoFrame::data` / `uv_data` の長さの意味、`Error` の各 variant の発生源、`PixelFormat::Unknown` が現状公開 API に渡されず（内部で生成しても拒否する）、指定すると `UnsupportedPixelFormat` になることを明記する
- `VideoCapture::new()` / `new_avf()` が macOS で権限ダイアログを出し、応答があるまでブロックすること（0074 完了後は約 30 秒でタイムアウトする）を明記する

## スコープ外

- README / docs / skills の重複整理（0064）。ただし 1〜11 と矛盾する記述があれば最小限修正する
- `src/types.rs` の `VideoCaptureConfig` の不正値の扱い（PipeWire のみが置き換える）や、`src/device.rs` の `format_count` / `formats` の FFI 固有説明の修正（0064）
- `src/capture_ffi.rs` / `src/capture_mf.rs` の内部 impl の doc の重複整理（0064 / 0068）
- `src/types.rs` の FourCC 定数群のグループ見出しと `src/video.h` の C 側コメント（0064 / 0067 / 0073）
- バックエンドの挙動そのものの変更（本 issue は doc だけを変更する）
- `cargo doc` を CI に追加すること（本 issue では各環境で手動確認する）

## 完了条件

- 上記 1〜11 がすべて公開 API の rustdoc に記載されている
- `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --workspace` が macOS / Linux / Windows の各環境で通る（CI は cargo doc を実行していないため、各環境で手動確認する）
- doc の記述と実装が一致している（レビューで確認）
- 「関連 issue」のうち先に完了したものがある場合、その結果に合わせた記述になっている

## 解決方法

{完了時に記入}
