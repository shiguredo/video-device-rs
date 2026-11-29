# PipeWire で明示したピクセルフォーマットが choice の代替で無音に置換される

- Priority: Medium
- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-pipewire-requested-format-choice
- Polished: 2026-11-30

## 目的

PipeWire バックエンドで `pixel_format: Some(Nv12)` のように形式を明示しても、
ネゴシエーションで YUY2 や I420 が選ばれ得る状態を直す。要求と違う形式が
エラーなしに返ると、NV12 前提で stride やプレーンを解釈する利用者が誤動作する。

## 優先度根拠

- Medium。公開 API の `VideoCaptureConfig.pixel_format` は「取得するピクセルフォーマット」
  と読める指定を提供しており、README / docs/LINUX.md / クレート doc には
  明示指定が best-effort である旨が書かれていない
  （`skills/shiguredo-video-device/SKILL.md` のバックエンド差表には記載がある）
- `VideoFrame.pixel_format` を見れば実際の形式は分かるが、要求と違うことに
  気づかない利用者がいる
- V4L2 / AVF / MF は明示指定した形式を厳格に扱い、扱えなければエラーにする
  （`src/video_v4l2.c` の `video_v4l2_session_create`、`src/video_avf.m` の
  `video_avf_session_create`、`src/capture_mf.rs` の `create_source_reader`）。
  PipeWire だけが代替を提示する

## 現状

`src/capture_ffi.rs` の `FfiCaptureImpl::new` は、`pixel_format: None` のとき
`requested_pixel_format` に `0`、`Some`（`PixelFormat::Unknown` を除く）のとき
`PixelFormat::to_raw()` の値を渡す。`PixelFormat::Unknown` は `FfiCaptureImpl::new`
で `Error::UnsupportedPixelFormat` として拒否される。

`src/video_pipewire.c` の `video_pipewire_session_create` は、`0` のとき
`SPA_VIDEO_FORMAT_NV12` に置き換え、`Some` のとき
`convert_video_pixel_format_to_spa` で変換して `session->requested_format` に
保存する。

```c
session->requested_format =
    requested_pixel_format == 0
        ? SPA_VIDEO_FORMAT_NV12
        : convert_video_pixel_format_to_spa(requested_pixel_format);
```

このため `pixel_format: None` と `pixel_format: Some(Nv12)` はどちらも
`session->requested_format == SPA_VIDEO_FORMAT_NV12` になり、`VideoSession` には
どちらであったかを示す情報が残らない。

`video_pipewire_session_start` は、この値だけを使って
`SPA_FORMAT_VIDEO_format` を次の choice で組み立てる。

```c
SPA_POD_CHOICE_ENUM_Id(4,
    session->requested_format,
    session->requested_format,
    SPA_VIDEO_FORMAT_YUY2,
    SPA_VIDEO_FORMAT_I420)
```

choice の 1 番目が既定値、2 番目以降が代替になる。2 番目は `requested_format` の
重複であり、3 番目以降が YUY2 / I420 である。このため `Some(Nv12)` でも
YUY2 / I420 が選ばれ得る。`Some(Yuy2)` / `Some(I420)` でも、要求以外の形式が
代替として提示される。

## 設計方針

- `VideoCaptureConfig.pixel_format` が `Some` のときは、代替を含まない単一値
  （`SPA_POD_Id(session->requested_format)`）で要求する。PipeWire の
  ネゴシエーションで単一値要求を満たせない場合は `start()` をエラーにする。
  best-effort 方式は採用しない
- `pixel_format: None` のときは、従来どおり choice で複数候補を提示する
- `pixel_format: None` と `Some(Nv12)` はどちらも `requested_format` が NV12 に
  なるため、`struct VideoSession` に明示指定かどうかを保持するフラグ
  （例: `requested_format_explicit`）を追加する。`video_pipewire_session_create`
  で `requested_pixel_format != 0` を保存し、`video_pipewire_session_start` は
  このフラグで単一値と choice を切り替える。`requested_format` の値だけでは
  分岐しない
- PipeWire のネゴシエーションは `SPA_PARAM_EnumFormat` を尊重するため、単一値
  要求では要求以外の形式は選ばれない。単一値要求が拒否された場合、
  `pw_stream_connect` が失敗するか、その後のネゴシエーションで
  `PW_STREAM_STATE_ERROR` になり、`video_pipewire_session_start` の待機ループが
  `-5` を返す。Rust 側の `FfiCaptureImpl::start` はこれを
  `Error::SessionStartFailed` に写像する。待機ループの判定順序の変更は
  0047 / 0077 の範囲とし、本 issue では変更しない
- フレームレートとサイズの choice は変更しない
- `VideoCaptureConfig.pixel_format` の doc に、`Some` は指定形式を要求し、
  PipeWire のネゴシエーションで指定形式を満たせない場合は `start()` が
  `Error::SessionStartFailed` を返すことを追記する。`VideoFrame.pixel_format` は
  実際に届いた形式を示す現行の説明を維持する
- `skills/shiguredo-video-device/SKILL.md` のバックエンド差表の PipeWire の
  「指定フォーマット非対応時」を `SessionStartFailed` に変更し、例のコメントを
  「`pixel_format: None` のときは要求と異なるフォーマットに交渉しうる」に変更する
- `CHANGES.md` の `## develop` に `[FIX]` エントリを追加する

## 変更対象

- `src/video_pipewire.c`: `struct VideoSession` の明示指定フラグ、
  `video_pipewire_session_create` での設定、`video_pipewire_session_start` の
  `SPA_FORMAT_VIDEO_format` の分岐
- `src/types.rs`: `VideoCaptureConfig.pixel_format` の doc
- `tests/test_pipewire.rs`: `pixel_format: Some` の device test
- `skills/shiguredo-video-device/SKILL.md`: バックエンド差表と例のコメント
- `CHANGES.md`: `## develop` の `[FIX]` エントリ

## 完了条件

- `pixel_format: Some(Nv12)` で、NV12 を提供するデバイスに対して開始した場合、
  NV12 のフレームが届く
- `pixel_format: Some(Nv12)` で、NV12 を提供しないデバイスに対して開始した場合、
  NV12 のフレームが届くか、`start()` が `Error::SessionStartFailed` を返す。
  要求と違う形式のフレームは届かない
- `pixel_format: Some(Yuy2)` / `Some(I420)` でも同様に、指定形式のフレームが届くか、
  `start()` がエラーになる。要求と違う形式のフレームは届かない
- `pixel_format: None` の既定設定では、従来どおり複数候補からネゴシエーションでき、
  YUY2 / I420 しか提供しないデバイスでも開始できる
- NV12 / YUY2 / I420 のフレーム構築・stride 計算・コールバック経路が変わらない
- `src/types.rs` の `VideoCaptureConfig.pixel_format` の doc と
  `skills/shiguredo-video-device/SKILL.md` のバックエンド差表・例のコメントが
  実装と一致する
- `CHANGES.md` の `## develop` に `[FIX]` エントリがある
- `cargo test --workspace --no-default-features --features default-pipewire` と
  `cargo clippy --workspace --all-targets --no-default-features --features default-pipewire -- -D warnings` が通る
- CI の pipewire ビルド・テストジョブ（`--no-default-features --features default-pipewire` と
  `--features v4l2,pipewire`）が通る
- Linux 実機の device test で、追加した `pixel_format: Some` のテストが通る

## 確認方法

1. `tests/test_pipewire.rs` に、`VideoDeviceList::enumerate_pipewire()` で取得した
   デバイスの `formats()` から 1 件選び、その `width` / `height` / `max_fps`
   （`fps` は整数へ丸める）と `pixel_format` を `VideoCaptureConfig` に設定して
   `VideoCapture::new_pipewire` で作成し、`start()` する。届いたフレームの
   `pixel_format` が指定と一致することを確認する device test を追加する
2. 同じデバイスで、`formats()` に含まれない形式（NV12 / YUY2 / I420 のうち報告が
   無いもの）を `Some` で指定し、`formats()` の先頭エントリの `width` / `height` /
   `max_fps`（`fps` は整数へ丸める）を使って `start()` する。`start()` が
   `Error::SessionStartFailed` を返すか、指定した形式のフレームが届くことを確認する。
   フレームが届く場合は `pixel_format` が指定と一致することを確認する。デバイスが
   3 形式すべてを報告する場合、または `formats()` の列挙が producer の対応形式を
   完全に反映しない場合は、この負のテストをスキップする
3. `VIDEO_DEVICE_DEVICE_TEST=1 cargo test --workspace --no-default-features --features default-pipewire`
   を Linux 実機で実行し、既存の `pixel_format: None` のキャプチャテストと追加した
   テストが通ることを確認する
4. 負のテストをスキップした場合は、`video_pipewire_session_start` が
   `requested_format_explicit` に応じて `SPA_POD_Id` と choice を切り替えていることを
   コードレビューで確認する

## スコープ外

- `SPA_PARAM_Format` の解除・再ネゴシエーションの扱い（0077）
- サイズ・フレームレートの choice と上限（0047）
- `start()` の待機ループの判定順序（0047 / 0077）
- UYVY の追加（0073）。0078 の単一値方式は `PixelFormat::Uyvy` にも適用されるが、
  UYVY の変換・フレーム処理は 0073 で追加する
- 未知の raw フォーマットの扱い（0047）

## 解決方法

{完了時に記入}
