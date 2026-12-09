# V4L2 の stepwise フレームサイズ列挙が最大サイズだけを返し、利用可能なサイズを選べない

- Priority: Medium
- Created: 2026-12-09
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-v4l2-stepwise-frame-size-enumeration
- Polished: 2026-12-09

## 目的

V4L2 バックエンドで stepwise / continuous のフレームサイズだけを公開するデバイスでも、
`VideoDevice::formats()` の結果から実際に開けるサイズを選べるようにする。

現在は stepwise の最大サイズだけを報告するため、その最大サイズが開けないデバイスでは、
利用者が列挙結果をそのまま `VideoCaptureConfig` に使うと `SessionCreateFailed` になる。
同じデバイスでも 640x480 や 1920x1080 では開けることが報告されており、列挙結果からは
それが分からない。

## 優先度根拠

- Medium。列挙結果をそのまま使う利用者が、実際には開けるサイズを選べずに失敗する。
  サイズを明示すれば回避できるが、`formats()` がデバイスの対応フォーマットを表すという
  前提を裏切る
- stepwise のみを報告するデバイスは実在する。Raspberry Pi 4 の unicam では YUYV が
  stepwise の範囲として報告されている (正確な min / max / step はデバイスとドライバに
  依存する)
- 修正は `src/video_v4l2.c` の列挙ロジックの変更で済むが、報告する代表サイズの選定と
  doc の更新が必要

## 現状

`src/video_v4l2.c` の `enumerate_device_formats` は、`VIDIOC_ENUM_FRAMESIZES` が
`V4L2_FRMSIZE_TYPE_STEPWISE` / `V4L2_FRMSIZE_TYPE_CONTINUOUS` を返した場合に
`stepwise.max_width` / `stepwise.max_height` を 1 件のフォーマットとして追加する。
`V4L2_FRMSIZE_TYPE_DISCRETE` のときだけ実際の対応サイズが列挙される。

- `src/types.rs` の `VideoFormat` は `width` / `height` を単一の値として持つため、
  範囲 (min / max / step) を表現できない
- fps は報告する最大サイズに対して `VIDIOC_ENUM_FRAMEINTERVALS` で取得している
- `skills/shiguredo-video-device/SKILL.md` の「バックエンドごとの挙動差」には
  「stepwise / continuous のフレームサイズは最大サイズの 1 件だけを報告する」と
  記載されている (「既知の制限事項」には記載されていない)

### 再現手順

stepwise のみを報告する V4L2 デバイス (例: Raspberry Pi 4 の unicam) で確認する。
以下は報告された環境での症状であり、正確な解像度・fps はデバイス依存である。

1. `v4l2-ctl --list-formats-ext -d /dev/video0` は YUYV を stepwise の範囲として報告する
2. `VideoDeviceList::enumerate()` の結果から `formats()` を呼ぶと、その範囲の最大サイズ
   1 件だけが返る
3. そのサイズで `VideoCapture::new` を呼ぶと `SessionCreateFailed` になる
   (fps 30 / 1 のいずれでも)
4. 同じデバイスで 640x480@30、640x480@15、1920x1080@30 は成功する

## 設計方針

`VideoFormat` の型は変更せず、後方互換を維持する。V4L2 の stepwise / continuous では、
範囲内の代表サイズを複数エントリとして報告する。範囲 (min / max / step) は
`VideoFormat` では表さない。

- 代表サイズは、`v4l2_frmsize_stepwise` の `min_width` / `max_width` / `step_width` /
  `min_height` / `max_height` / `step_height` を使い、次の候補のうち範囲内かつ step に
  整合するものだけを報告する
  - 候補: 320x240、640x480、800x600、1024x768、1280x720、1280x1024、1920x1080、
    2560x1440、3840x2160
  - 範囲内の判定: `min_width <= width <= max_width` かつ
    `min_height <= height <= max_height`
  - step の判定: `step_width` / `step_height` が 0 の場合は 1 として扱い、
    `(width - min_width) % step_width == 0` かつ
    `(height - min_height) % step_height == 0`
- 候補が 1 つも残らない場合は、`min_width` × `min_height` を 1 件報告する。
  `min_width == max_width` かつ `min_height == max_height` の場合も、この最小サイズの
  1 件になる
- stepwise の最大サイズそのものは、代表サイズとして選ばれた場合を除いて報告しない。
  理由: 実機で `SessionCreateFailed` になるサイズを `formats()` が返すと、利用者が
  そのまま使って失敗するという本 issue の症状が残るため
- 報告する各サイズについて `VIDIOC_ENUM_FRAMEINTERVALS` をそのサイズで呼び、fps を
  取得する。取得失敗時は既存の既定値 1.0 / 30.0 を維持する。最大サイズの fps を
  流用しない
- `frmsize.index` は stepwise / continuous では進めない (index 0 の 1 回だけを使う)
- `src/types.rs` の `VideoFormat` の rustdoc に、次の内容を書く
  - V4L2 の stepwise / continuous は範囲ではなく代表サイズの列として報告されること
  - V4L2 では、`min_fps` / `max_fps` はそのエントリの `width` × `height` に対して
    取得した列挙値であること
  - 代表サイズはデバイスのすべての対応サイズを網羅しない場合があり、`formats()` の
    すべてのエントリでキャプチャを開始できることは保証しないこと
- `skills/shiguredo-video-device/SKILL.md` を次のように更新する
  - 「バックエンドごとの挙動差」の V4L2 の箇条書きを「stepwise / continuous の
    フレームサイズは範囲内の代表サイズを複数報告する。範囲の最小・最大・step は
    表さない」に更新する
  - 同節の表の `VideoFormat` の fps の V4L2 列を「各代表サイズの列挙値 (取得失敗時は
    1.0 / 30.0)」に更新する
  - 「既知の制限事項」の Linux (V4L2) に、代表サイズがすべての対応サイズを網羅しない
    場合があることを追記する
- 0062 の項目 6 は、本 issue の完了後に 0062 側で「V4L2 は各代表サイズの列挙値
  (取得失敗時は 1.0 / 30.0)」に更新する。本 issue の変更対象には含めない

## 変更対象

- `src/video_v4l2.c`: `enumerate_device_formats` の stepwise / continuous の分岐。
  代表サイズの列挙と、サイズごとの fps 取得
- `src/types.rs`: `VideoFormat` の rustdoc
- `skills/shiguredo-video-device/SKILL.md`: 「バックエンドごとの挙動差」の V4L2 の記述と
  「既知の制限事項」の Linux (V4L2)
- `CHANGES.md`: `## develop` の `[FIX]` エントリ

## 完了条件

- 代表サイズの候補が複数ある stepwise のみのデバイスで、`formats()` が stepwise の
  最大サイズだけを返さず、範囲内の代表サイズを複数返す (コード照合で確認する)
- 範囲内に代表サイズが 1 つもない場合、最小サイズが 1 件報告される
  (コード照合で確認する)
- 報告する各代表サイズについて、そのサイズで `VIDIOC_ENUM_FRAMEINTERVALS` を呼んで
  fps を取得する (コード照合で確認する)
- Raspberry Pi 4 の unicam で、`formats()` に 640x480 が含まれ、そのサイズで
  `VideoCapture::new` が成功する (CI のデバイステスト環境には unicam が無いため、
  手元の実機で確認する)
- `VideoFormat` の `width` / `height` が V4L2 の stepwise / continuous では代表サイズを
  表し、範囲の最小・最大・step を表さないこと、V4L2 では `min_fps` / `max_fps` が
  そのサイズに対する列挙値であることが rustdoc と
  `skills/shiguredo-video-device/SKILL.md` に記載されている
- Linux で `cargo fmt --all --check`、`cargo check --workspace`、`cargo test --workspace`、
  `cargo clippy --workspace --all-targets -- -D warnings` が通る

## 関連 issue

- 0044: V4L2 のキャプチャスレッド異常終了と列挙・設定の失敗が検知できない。項目 2 の
  `VIDIOC_ENUM_FRAMESIZES` 失敗時の `VIDIOC_G_FMT` フォールバックと項目 4 の
  `VIDIOC_ENUM_FRAMEINTERVALS` の index 0 修正は、本 issue と同じ
  `enumerate_device_formats` を変更する。0044 が先に完了した場合は、その修正を維持した
  まま stepwise / continuous の分岐だけを変更する。本 issue が先に完了した場合は、
  0044 の実装時に代表サイズの列挙を壊さないようにする
- 0062: 公開 API のバックエンド差を doc に明記する。項目 6 の「V4L2 は列挙値で
  stepwise は最大サイズ 1 件」が本 issue の挙動に言及している。本 issue の完了後に
  0062 側で「V4L2 は各代表サイズの列挙値 (取得失敗時は 1.0 / 30.0)」に更新する
