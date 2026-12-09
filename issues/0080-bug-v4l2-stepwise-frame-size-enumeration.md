# V4L2 の stepwise フレームサイズ列挙が実際に開けない最大サイズだけを返す

- Priority: Medium
- Created: 2026-12-09
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-v4l2-stepwise-frame-size-enumeration
- Polished: 2026-12-09

## 目的

V4L2 バックエンドで stepwise / continuous のフレームサイズだけを公開するデバイスでも、
`VideoDevice::formats()` がドライバの報告するフレームサイズの範囲 (最小・最大・step) を
返し、利用者がその範囲からキャプチャに使うサイズを選べるようにする。

現在は stepwise の最大サイズを 1 件だけ報告するため、その最大サイズが開けないデバイスでは、
利用者が列挙結果をそのまま `VideoCaptureConfig` に使うと `SessionCreateFailed` になる。
同じデバイスでも 640x480 や 1920x1080 では開けることが報告されており、列挙結果からは
それが分からない。

範囲はドライバの報告値であり、範囲内のすべてのサイズでキャプチャを開始できることを
保証するものではない。範囲内のどのサイズを選ぶかは利用者が決め、開けない場合は
`SessionCreateFailed` を扱う。この制約を rustdoc と
`skills/shiguredo-video-device/SKILL.md` に明記する。

## 優先度根拠

- Medium。列挙結果をそのまま使う利用者が、実際には開けるサイズを選べずに失敗する。
  サイズを明示すれば回避できるが、`formats()` がデバイスの対応フォーマットを
  表すという前提を裏切る
- stepwise のみを報告するデバイスは実在する。Raspberry Pi 4 の unicam は YUYV を
  stepwise 16x16 - 16376x16376 step 1 として報告する (報告された環境での値であり、
  正確な min / max / step はデバイスとドライバに依存する)
- 修正には `VideoFormat` の `width` / `height` を範囲に変更する公開 API の
  破壊的変更が必要で、小さな修正では済まない。`CHANGES.md` の `[CHANGE]` と
  rustdoc での読み替えの説明が必要になる

## 現状

`src/video_v4l2.c` の `enumerate_device_formats` は、`VIDIOC_ENUM_FRAMESIZES` が
`V4L2_FRMSIZE_TYPE_STEPWISE` / `V4L2_FRMSIZE_TYPE_CONTINUOUS` を返した場合に
`stepwise.max_width` / `stepwise.max_height` を 1 件のフォーマットとして追加する。
`V4L2_FRMSIZE_TYPE_DISCRETE` のときだけ実際の対応サイズが列挙される。

- `src/types.rs` の `VideoFormat` は `width` / `height` を単一の値として持つため、
  範囲 (min / max / step) を表現できない
- `src/video.h` の `VideoFormatEntry` も `width` / `height` を単一の値として持つため、
  C 側から範囲を渡せない
- `src/device_ffi.rs`、`src/device_mf.rs`、`src/video_avf.m`、`src/video_pipewire.c` は
  それぞれ単一の `width` / `height` を `VideoFormat` または `VideoFormatEntry` に
  詰めている
- fps は報告する最大サイズに対して `VIDIOC_ENUM_FRAMEINTERVALS` で取得している
- `skills/shiguredo-video-device/SKILL.md` の「バックエンドごとの挙動差」には
  「stepwise / continuous のフレームサイズは最大サイズの 1 件だけを報告する」と
  記載されている (「既知の制限事項」には記載されていない)
- `README.md` と `skills/shiguredo-video-device/SKILL.md` のデバイス列挙の例は
  `format.width` / `format.height` を単一の値として表示している
- `skills/shiguredo-video-device/SKILL.md` の「デバイスとフォーマットを指定する」の
  例は `f.width == 1280 && f.height == 720` で単一値として比較している
- `examples/device_info.rs` は `format.width` / `format.height` をそのまま JSON に出す
- `.github/workflows/ci.yml` の `Run device_info` と `Run device_info for pipewire` の
  jq フィルタは `.formats[].width > 0` / `.formats[].height > 0` を前提にしている
- `examples/camera_preview.rs` は `fmt.width` / `fmt.height` を単一の値として表示する
- `tests/test_pipewire.rs` は `format.width > 0` / `format.height > 0` を前提にしている

### 再現手順

以下は報告された環境での症状であり、正確な解像度・fps はデバイスとドライバに依存する。
Raspberry Pi 4 の unicam (`/dev/video0`) では次のように報告されている。

1. `v4l2-ctl --list-formats-ext -d /dev/video0` は YUYV を
   `Stepwise 16x16 - 16376x16376 with step 1/1` と報告する
2. `VideoDeviceList::enumerate()` の結果から `formats()` を呼ぶと
   `Yuy2 16376x16376` の 1 件だけが返る
3. そのサイズで `VideoCapture::new` を呼ぶと `SessionCreateFailed` になる
   (fps 30 / 1 のいずれでも)
4. 同じデバイスで 640x480@30、640x480@15、1920x1080@30 は成功する

## 設計方針

`VideoFormat` の `width` / `height` を 1 次元の範囲に変更し、V4L2 の stepwise /
continuous の最小・最大を報告する。step は stepwise ではドライバの報告値を使い、
continuous では 1 とする。代表サイズへの丸めや、範囲内のサイズを列挙し直すことは
しない。範囲はドライバの報告値であり、範囲内のすべてのサイズでキャプチャを
開始できることを保証しない。

- `src/types.rs` に次の公開型を追加し、`VideoFormat.width` / `height` を
  `DimensionRange` に変更する (後方互換なし)

  ```rust
  /// 1 次元の範囲。`min` 以上 `max` 以下で、`min` から `step` 刻みの値を表す。
  #[derive(Debug, Clone, Copy, PartialEq, Eq)]
  pub struct DimensionRange {
      /// 最小値
      pub min: i32,
      /// 最大値
      pub max: i32,
      /// 刻み幅 (1 以上)
      pub step: i32,
  }
  ```

  - `step` は 1 以上とする。C 側で 0 が報告された場合は 1 に正規化する
  - `pub const fn single(size: i32) -> Self` を追加する (`min == max == size`、
    `step == 1`)。単一サイズしか報告しないバックエンド (AVF / PipeWire / MF) と
    V4L2 の discrete では、この形の範囲にする。Rust 側で単一サイズから範囲を
    作る場合はこのメソッドを使う
  - `pub fn contains(&self, size: i32) -> bool` を追加する
    (`min <= size <= max` かつ `(size - min) % step == 0`)。`step <= 0` の
    不正な範囲では false を返す
  - `src/lib.rs` の公開 re-export に `DimensionRange` を追加する
  - `src/types.rs` のモジュール doc の型一覧に `DimensionRange` を追加する
  - `src/lib.rs` は `#![warn(missing_docs)]` を指定しているため、`DimensionRange`
    の型・フィールド・`single` / `contains` に rustdoc を付ける
- `VideoFormat` の rustdoc に次を書く
  - `width` / `height` は単一の値ではなく範囲であること
  - V4L2 の discrete と AVF / PipeWire / MF では `min == max`、`step == 1` に
    なること
  - V4L2 の stepwise ではドライバの報告値 (最小・最大・step) を格納する
    (step が 0 の場合は 1 とする)。continuous では最小・最大を報告値から、
    step を 1 として格納すること
  - 範囲はドライバの報告値であり、範囲内のすべてのサイズでキャプチャを開始できる
    ことを保証しないこと。開けない場合は `VideoCapture::new` が
    `SessionCreateFailed` を返すこと
  - V4L2 の `min_fps` / `max_fps` は範囲の最大サイズで
    `VIDIOC_ENUM_FRAMEINTERVALS` を呼んで得た値であり、範囲内の他のサイズの
    fps とは一致しない場合があること。取得失敗時は 1.0 / 30.0 になること
- `src/video.h` の `VideoFormatEntry` を次のフィールドに変更する。既存の
  `width` / `height` は削除し、`min_fps` / `max_fps` / `pixel_format` は現行の
  まま残す
  - `min_width` / `max_width` / `step_width`
  - `min_height` / `max_height` / `step_height`
  - コメントに、単一サイズの場合は `min == max`、`step == 1` であることと、
    step は 1 以上であることを書く
- `src/video_v4l2.c` の `enumerate_device_formats` を次のように変更する
  - `V4L2_FRMSIZE_TYPE_DISCRETE`: `min_width == max_width == discrete.width`、
    `step_width == 1`。高さも同様
  - `V4L2_FRMSIZE_TYPE_STEPWISE`: `min_width = stepwise.min_width`、
    `max_width = stepwise.max_width`、`step_width = stepwise.step_width`。
    高さも同様。`step_width` / `step_height` が 0 の場合は 1 にする
  - `V4L2_FRMSIZE_TYPE_CONTINUOUS`: `min_width = stepwise.min_width`、
    `max_width = stepwise.max_width`、`step_width = 1`。高さも同様。
    報告された step は使わない (continuous は任意の値)
  - fps の取得は現行どおり範囲の最大サイズ (`max_width` × `max_height`) で行う
  - `frmsize.index` は stepwise / continuous では進めない (現行どおり index 0 の
    1 回だけを使う)
- `src/video_avf.m` の `video_avf_enumerate_devices` と
  `src/video_pipewire.c` の `on_node_param` は、報告する各サイズを
  `min == max == size`、`step == 1` の範囲として `VideoFormatEntry` に詰める
- `src/device_mf.rs` の `get_device_formats` は `VideoFormat` を
  `DimensionRange::single(width)` / `DimensionRange::single(height)` で構築する
- `src/device_ffi.rs` の `FfiDeviceImpl::formats` は `VideoFormatEntry` の
  min / max / step から `DimensionRange` を構築する
- `src/device.rs` の `VideoDevice::formats` の rustdoc に、返す `VideoFormat` の
  `width` / `height` が範囲であることと、範囲の意味を書く
- `README.md` と `skills/shiguredo-video-device/SKILL.md` を次のように更新する
  - デバイス列挙の例を範囲表示に変更する (例:
    `{}x{} - {}x{} (step {}x{})` の形)
  - `VideoFormat` の型表を `width: DimensionRange`, `height: DimensionRange` に
    変更し、`DimensionRange` の行 (`min` / `max` / `step` / `single()` /
    `contains()`) を追加する
  - 「デバイスとフォーマットを指定する」の例の
    `f.width == 1280 && f.height == 720` を
    `f.width.contains(1280) && f.height.contains(720)` に変更する
  - 「バックエンドごとの挙動差」の V4L2 の箇条書きを「stepwise / continuous の
    フレームサイズは範囲 (最小・最大・step) として報告する」に変更する
  - 同節の `VideoFormat` の fps の V4L2 列を「範囲の最大サイズの列挙値
    (取得失敗時は 1.0 / 30.0)」に変更する
  - 「VideoFormat の min_fps / max_fps はバックエンド依存の概算値である」の
    記述に、V4L2 の stepwise / continuous では範囲の最大サイズの値であることを
    追記する
  - 「既知の制限事項」の Linux (V4L2) に、ドライバが報告する範囲は範囲内の
    すべてのサイズでキャプチャを開始できることを保証しないこと
    (Raspberry Pi 4 の unicam は 16x16 - 16376x16376 を報告するが、最大サイズでは
    開けないことがある) を追記する
- `examples/device_info.rs` の `main` は `formats` の `width` / `height` を
  `{ "min": ..., "max": ..., "step": ... }` のオブジェクトで出力する。
  `resolutions` の統計は
  `(min_width, max_width, step_width, min_height, max_height, step_height)` を
  集計し、`"{min_w}x{min_h}-{max_w}x{max_h} step {step_w}x{step_h}"` の形で
  出力する
- `.github/workflows/ci.yml` の `Run device_info` と `Run device_info for pipewire`
  の jq フィルタを、範囲の JSON に合わせて次の検証に変更する。
  `.width.min > 0`、`.width.max >= .width.min`、`.width.step >= 1`、
  `.height.min > 0`、`.height.max >= .height.min`、`.height.step >= 1`、
  `.max_fps > 0`。既存の `.pixel_format | length > 0` は維持する。jq では
  範囲オブジェクトと数値の比較が常に真になるため、既存の `.width > 0` /
  `.height > 0` は使わない
- `examples/camera_preview.rs` の `print_device_list` のフォーマット表示を
  範囲表示に変更する
- `tests/test_pipewire.rs` の `pipewire_enumerate_returns_formats` を、次の
  検証に変更する。高さも同様
  - `format.width.min > 0`
  - `format.width.max >= format.width.min`
  - `format.width.step >= 1`
  - `format.width.contains(format.width.min)`
  - PipeWire は単一サイズを報告するため `format.width.min == format.width.max`
    かつ `format.width.step == 1`
- `tests/test_types.rs` に `DimensionRange::single` と `contains` の単体テストを
  追加する。少なくとも `single(640)` が `min == max == 640`、`step == 1` に
  なること、`contains(640)` が真、`contains(639)` が偽、
  `DimensionRange { min: 16, max: 16376, step: 2 }` で `contains(17)` が偽・
  `contains(18)` が真になること、step が 0 の範囲で `contains` が偽になることを
  検証する
- `CHANGES.md` の `## develop` に `[CHANGE]` エントリを追加する。公開 API の
  破壊的変更であることと、`format.width` / `format.height` を
  `format.width.min` / `format.width.max` などに読み替える必要があることを書く。
  V4L2 の列挙が最大サイズ 1 件から範囲に変わることも書く。担当者行
  (`- @...`) は実装者に合わせる
- 0062 の項目 6 は本 issue の変更対象に含めない。本 issue の完了後に 0062 を
  実装する際、項目 6 を「V4L2 は stepwise を範囲として報告する。fps は範囲の
  最大サイズの列挙値 (取得失敗時は 1.0 / 30.0)」に更新する。0062 の実装者は
  本 issue の完了を確認して項目 6 を読み替える

## 変更対象

- `src/types.rs`: `DimensionRange` の追加、`VideoFormat` の `width` / `height` の
  型変更、rustdoc、モジュール doc
- `src/lib.rs`: `DimensionRange` の re-export
- `src/video.h`: `VideoFormatEntry` の min / max / step 化とコメント
- `src/video_v4l2.c`: `enumerate_device_formats` の discrete / stepwise /
  continuous の分岐
- `src/video_avf.m`: `VideoFormatEntry` の詰め替え
- `src/video_pipewire.c`: `VideoFormatEntry` の詰め替え
- `src/device_ffi.rs`: `VideoFormatEntry` から `VideoFormat` への変換
- `src/device_mf.rs`: `VideoFormat` の構築
- `src/device.rs`: `formats()` の rustdoc
- `examples/device_info.rs`: `main` の範囲の JSON 出力と `resolutions` の統計
- `.github/workflows/ci.yml`: `Run device_info` と `Run device_info for pipewire`
  の jq フィルタ
- `examples/camera_preview.rs`: `print_device_list` の範囲表示
- `README.md`: デバイス列挙の例
- `skills/shiguredo-video-device/SKILL.md`: 公開型表、列挙例、`VideoFormat` の
  fps の説明、「デバイスとフォーマットを指定する」の例、バックエンド差、
  既知の制限事項
- `tests/test_pipewire.rs`: 範囲の検証
- `tests/test_types.rs`: `DimensionRange` の単体テスト
- `CHANGES.md`: `## develop` の `[CHANGE]` エントリ

## スコープ外

- 範囲内のサイズを `VIDIOC_TRY_FMT` で検証したり、代表サイズに丸めたりして、
  実際に開けるサイズだけを報告すること。本 issue はドライバの報告する範囲を
  そのまま返すところまでとする
- 範囲のすべてのサイズでキャプチャを開始できることの保証
- V4L2 以外のバックエンドで複数サイズの範囲を報告すること。AVF / PipeWire / MF は
  単一サイズを `min == max`、`step == 1` の範囲として報告する
- 0062 の doc 更新自体 (0062 側で行う)
- 0044 の列挙失敗のフォールバックと `VIDIOC_ENUM_FRAMEINTERVALS` の index 0 の
  修正 (0044 側で行う)
- `VideoCaptureConfig.width` / `height` を範囲にすること。利用者は
  `DimensionRange` から具体的なサイズを選んで `VideoCaptureConfig` に渡す

## 完了条件

- `src/types.rs` の `VideoFormat.width` / `height` が `DimensionRange` になり、
  `src/lib.rs` から `DimensionRange` が公開されている (コード照合で確認する)
- V4L2 の stepwise のみを報告するデバイスで、`formats()` が最大サイズ 1 件ではなく
  ドライバの報告する範囲 (最小・最大・step。step が 0 の場合は 1) を返す
  (コード照合で確認する)
- V4L2 の discrete のみを報告するデバイスで、`formats()` の各エントリが
  `min == max`、`step == 1` の範囲になる (コード照合で確認する)
- V4L2 の continuous のみを報告するデバイスで、`formats()` の各エントリが
  報告された最小・最大と `step == 1` の範囲になる (コード照合で確認する)
- `src/video_v4l2.c` の `enumerate_device_formats` が、stepwise で
  `step_width` / `step_height` が 0 のとき 1 として扱い、continuous では常に 1 に
  する (コード照合で確認する)
- fps は範囲の最大サイズで `VIDIOC_ENUM_FRAMEINTERVALS` を呼んで取得し、
  取得失敗時は 1.0 / 30.0 になる (コード照合で確認する)
- Raspberry Pi 4 の unicam で、`formats()` が YUYV の範囲
  16x16 - 16376x16376 step 1 を返し、その範囲から 640x480 を選んで
  `VideoCapture::new` が成功する (CI のデバイステスト環境には unicam が無いため、
  手元の実機で確認する)
- 範囲の最大サイズ (16376x16376) は開けない場合があること、範囲はドライバの
  報告値であり範囲内のすべてのサイズでキャプチャを開始できることを保証しない
  こと、V4L2 の `min_fps` / `max_fps` が範囲の最大サイズの値であることが、
  `VideoFormat` の rustdoc と `skills/shiguredo-video-device/SKILL.md` に
  書かれている
- `README.md`、`skills/shiguredo-video-device/SKILL.md`、
  `examples/device_info.rs`、`examples/camera_preview.rs` の
  `VideoFormat.width` / `height` の扱いが `DimensionRange` に追従している
- `.github/workflows/ci.yml` の `Run device_info` と `Run device_info for pipewire`
  の jq フィルタが範囲の JSON に一致し、CI の device-test ジョブが通る
- `tests/test_types.rs` の `DimensionRange` の単体テストと
  `tests/test_pipewire.rs` の範囲検証が通り、`cargo test --workspace` が通る
- Linux で `cargo fmt --all --check`、`cargo check --workspace`、
  `cargo test --workspace --features v4l2,pipewire`、
  `cargo clippy --workspace --all-targets -- -D warnings` が通る
- macOS と Windows で `cargo check --workspace` と `cargo test --workspace` が通る
  (`src/video_avf.m` / `src/device_mf.rs` の変更を含むため)
- CI の `Ubuntu (v4l2)` / `Ubuntu (pipewire)` / `Ubuntu (v4l2,pipewire)` /
  `Ubuntu ARM (v4l2)` / `macOS` / `Windows` のジョブが通る
- `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps` が通る

## 関連 issue

次の issue は本 issue と同じ公開 API とファイル、ドキュメントを扱う。いずれも着手の
前提ではない。先に完了した場合は次の点に注意して進める。

- 0044: V4L2 のキャプチャスレッド異常終了と列挙・設定の失敗が検知できない。項目 2 の
  `VIDIOC_ENUM_FRAMESIZES` 失敗時の `VIDIOC_G_FMT` フォールバックと項目 4 の
  `VIDIOC_ENUM_FRAMEINTERVALS` の index 0 修正は、本 issue と同じ
  `enumerate_device_formats` を変更する。0044 が先に完了した場合は、その修正を
  維持したまま stepwise / continuous の分岐だけを変更する。本 issue が先に
  完了した場合は、0044 の実装時に範囲の列挙を壊さないようにする。0044 の
  `VIDIOC_G_FMT` フォールバックで追加するエントリは `min == max`、`step == 1` の
  単一サイズの範囲にする
- 0062: 公開 API のバックエンド差を doc に明記する。項目 6 の「V4L2 は列挙値で
  stepwise は最大サイズ 1 件」が本 issue の挙動に言及している。本 issue の完了後に
  0062 側で「V4L2 は stepwise を範囲として報告する。fps は範囲の最大サイズの
  列挙値 (取得失敗時は 1.0 / 30.0)」に更新する
- 0048: PipeWire の `VideoFormat` の fps をデバイス提示範囲にする。`VideoFormat` の
  rustdoc と SKILL.md の fps の記述を変更するため、0048 が先に完了した場合は
  その記述を維持し、本 issue が先に完了した場合は 0048 の実装時に
  `DimensionRange` の rustdoc と両立させる。0048 は `src/video_pipewire.c` の
  `on_node_param` の fps を変更するため、本 issue の size の min / max / step
  追加と同じ関数になる。0048 が先に完了した場合はその fps の取得を維持し、
  本 issue が先に完了した場合は 0048 の実装時に範囲のフィールドを壊さないように
  する。0048 は `VideoFormatEntry` の ABI を変えない前提で `src/video.h` /
  `src/device_ffi.rs` / `examples/device_info.rs` を変更不要としているが、
  本 issue でこれらを変更する。0048 の実装時は本 issue の min / max / step 追加を
  前提に読み替える
- 0072: `tests/test_capture.rs` の実機テストで `formats()` の
  `VideoFormat.width` / `height` を具体的なサイズとして使う計画である。
  本 issue の完了後は `width.min` / `width.max` または `contains` を使うように
  読み替える
- 0078: `tests/test_pipewire.rs` の確認方法で `formats()` の `width` / `height` を
  具体的なサイズとして使う計画である。本 issue の完了後は `width.min` /
  `width.max` または `contains` を使うように読み替える。0078 は `src/types.rs` の
  `VideoCaptureConfig` の doc と SKILL.md のバックエンド差表・例を変更するため、
  本 issue の `VideoFormat` の doc とバックエンド差表の変更と両立させる
- 0073: UYVY 対応で `src/types.rs`、`src/video.h`、`src/video_v4l2.c`、
  `src/video_pipewire.c`、`tests/test_pipewire.rs`、SKILL.md を変更する。
  本 issue の `DimensionRange` と `VideoFormatEntry` の変更を前提に、UYVY の
  追加箇所でも min / max / step を設定する。`src/video.h` では本 issue の
  `VideoFormatEntry` と 0073 の `FrameCallback` コメントの変更を両立させる
- 0071: `examples/device_info.rs` の `formats()` の呼び出しを整理する。本 issue の
  JSON スキーマ変更と衝突しないよう、範囲の出力と `resolutions` の統計を維持する
- 0069: C バックエンドの共通化で `src/video.h`、`src/device_ffi.rs`、
  `src/video_avf.m`、`src/video_v4l2.c`、`src/video_pipewire.c` を変更する。
  本 issue の `VideoFormatEntry` の min / max / step を壊さないようにする
- 0070: `src/types.rs` から MF ヘルパを分離し、`src/device_mf.rs` の import を
  変更する。`VideoFormat` / `DimensionRange` は `src/types.rs` に残し、
  `get_device_formats` の範囲構築を壊さないようにする。0070 は `src/types.rs` の
  モジュール doc から MF ヘルパの記述を削除するため、本 issue の型一覧への
  `DimensionRange` 追加と両立させる
