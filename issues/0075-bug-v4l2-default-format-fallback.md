# V4L2 の既定フォーマット選択が I420 / MJPEG にフォールバックしない

- Priority: Medium
- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-v4l2-default-format-fallback
- Polished: 2026-11-30

## 目的

V4L2 バックエンドで `pixel_format: None` を指定したときに、I420 または MJPEG
しか提供しないカメラでもキャプチャを開始できるようにする (MJPEG は `mjpeg`
feature 有効時のみ)。現在の既定選択は NV12 と YUY2 しか試さず、両方失敗すると
セッション作成を諦める。

## 優先度根拠

- Medium。I420 のみを出すカメラは限られるが、対応フォーマットとして変換表に
  存在し、明示指定すれば動く経路があるのに既定設定では開けない。バックエンド間の
  挙動の非対称でもある
- `src/video_v4l2.c` の `convert_video_pixel_format_to_v4l2` が I420 と MJPEG を
  変換できることを確認済み
- MJPEG のみを公開する USB カメラは多い (`issues/closed/0020-api-v4l2-mjpeg-passthrough.md`)、
  `mjpeg` feature 有効時に既定設定で開けるようにする価値がある。ただし
  feature 無効時の既定動作は変えない

## 現状

`src/video_v4l2.c` の `video_v4l2_session_create` は、`requested_pixel_format` が
`0` のとき次の順で `VIDIOC_S_FMT` を試す。

1. `V4L2_PIX_FMT_NV12`
2. `V4L2_PIX_FMT_YUYV`

どちらも設定できなければ `close(fd)` して `NULL` を返す。`V4L2_PIX_FMT_YUV420`
（I420）と、`SHIGUREDO_VIDEO_DEVICE_MJPEG` 定義時の `V4L2_PIX_FMT_MJPEG` は
試さない。

## 設計方針

- 既定選択の候補に I420 を加える。MJPEG は `mjpeg` feature 有効時のみ候補に加える
- 優先順は NV12、YUY2、I420、MJPEG とする。カメラが複数対応する場合の従来の
  選択結果を変えない
- 明示指定 (`requested_pixel_format != 0`) の厳格さは変えない。指定形式が
  設定できなければ従来どおり失敗する
- 候補ごとに `VIDIOC_S_FMT` を試す現在の構造を保ち、成功した `fmt` から
  `width` / `height` / `pixel_format` を保存する
- 各候補について、`VIDIOC_S_FMT` が成功し、かつ `fmt.fmt.pix.pixelformat` が
  要求した候補と一致する場合だけ成功とする。ドライバが別の形式を返した場合は
  失敗として次の候補へ進む。NV12 / YUY2 の既存検査を I420 / MJPEG にも適用する
- MJPEG の候補追加は、C 側では既存の `#ifdef SHIGUREDO_VIDEO_DEVICE_MJPEG` で
  囲む。`mjpeg` feature 無効時は MJPEG を試さない
- `issues/closed/0020-api-v4l2-mjpeg-passthrough.md` は既定フォールバックを
  NV12 → YUYV に限定し、MJPEG は `Some(PixelFormat::Mjpeg)` 指定時のみとして
  いた。本 issue は `mjpeg` feature 有効時のみ MJPEG を最後の候補に加える。
  feature 無効時の既定動作は変えない。NV12 / YUY2 / I420 のいずれかが使える
  カメラでは従来と同じ形式が選ばれるため、既存利用者の受信形式は変わらない。
  MJPEG しか使えないカメラでは、従来はセッション作成に失敗していたが、
  feature 有効時は MJPEG フレームが届く。利用者は `VideoFrame.pixel_format` で
  実際の形式を判別する
- MJPEG が選ばれた場合、`VideoFrame` は `pixel_format: Mjpeg`、`data` は
  JPEG ペイロード、`uv_data: None`、`stride` / `stride_uv` は 0 になる。
  `pixel_format: None` は YUV を保証しないことをドキュメントに明記する

## 変更対象

- `src/video_v4l2.c`: `video_v4l2_session_create` の既定選択
- `README.md`: `mjpeg` feature 節
- `docs/LINUX.md`: MJPEG 節
- `skills/shiguredo-video-device/SKILL.md`: バックエンド差表の `pixel_format: None`
  の V4L2 列
- `tests/test_capture.rs`: `test_capture_frames` の `stride > 0` 断言
  (MJPEG が選ばれる場合に `PixelFormat::Mjpeg` を許容する)
- `CHANGES.md`: `## develop` の `[FIX]` エントリ

## 完了条件

- I420 のみを提供する V4L2 デバイスを `pixel_format: None` で開ける
- `mjpeg` feature 有効時、MJPEG のみを提供するデバイスを `pixel_format: None` で
  開ける
- `pixel_format: None` で MJPEG が選ばれた場合、`VideoFrame.pixel_format` が
  `Mjpeg`、`data` が JPEG ペイロード、`uv_data` が `None`、`stride` /
  `stride_uv` が 0 になる
- NV12 / YUY2 対応デバイスで、従来と同じ形式が選ばれる
- `mjpeg` feature 無効時、MJPEG のみを提供するデバイスは従来どおり
  `SessionCreateFailed` になる
- 明示指定した形式が使えない場合のエラー挙動が変わらない
- Linux 実機の device test (既定 feature) で、既定設定のキャプチャが通る
- `README.md`、`docs/LINUX.md`、`skills/shiguredo-video-device/SKILL.md` の
  記述が実装と一致し、`pixel_format: None` が YUV を保証しないことと、
  MJPEG のフォールバック条件が書かれている
- `CHANGES.md` の `## develop` に `[FIX]` エントリがある
- `cargo fmt --all --check`、`cargo check --workspace`、`cargo test --workspace`、
  `cargo clippy --workspace --all-targets -- -D warnings` が通る。Linux で
  `cargo check --workspace --features mjpeg`、
  `cargo test --workspace --features mjpeg`、
  `cargo clippy --workspace --all-targets --features mjpeg -- -D warnings` が通る
- I420 のみ / MJPEG のみを提供するデバイスが CI に無い場合は、フォールバック
  順序と `VIDIOC_S_FMT` の戻り値検査をコードレビューで確認する。CI の device
  test は既定 feature で実行され `mjpeg` feature を有効にしないため、MJPEG の
  フォールバックは `--features mjpeg` のビルド・テストとコードレビューで確認する
- `mjpeg` feature 有効時に MJPEG が選ばれるデバイスで device test を実行する
  場合、`tests/test_capture.rs` の `test_capture_frames` が MJPEG フレームを
  許容する

## 解決方法

{完了時に記入}
