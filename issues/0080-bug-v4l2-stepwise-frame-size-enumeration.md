# V4L2 の stepwise フレームサイズ列挙が実際に開けない最大サイズだけを返す

- Priority: Medium
- Created: 2026-12-09
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-v4l2-stepwise-frame-size-enumeration
- Polished: (手動で対応するので絶対に触るな)

## 目的

V4L2 バックエンドで stepwise / continuous のフレームサイズだけを公開するデバイスでも、
`VideoDevice::formats()` の結果から実際に開けるサイズを選べるようにする。

現在は stepwise の最大サイズを 1 件だけ報告するため、利用者が列挙結果をそのまま
`VideoCaptureConfig` に使うと `SessionCreateFailed` になる。同じデバイスでも
640x480 や 1920x1080 では開けるが、列挙結果からはそれが分からない。

## 優先度根拠

- Medium。列挙結果をそのまま使う利用者 (サンプルや E2E テストを含む) が、実際には
  開けるサイズを選べずに失敗する。サイズを明示すれば回避できるが、`formats()` が
  デバイスの対応フォーマットを表すという前提を裏切る
- stepwise のみを報告するデバイスは実在する。Raspberry Pi 4 の unicam は YUYV を
  stepwise 16x16 - 16376x16376 step 1 として報告する
- 修正には `VideoFormat` の表現 (API) の見直しが必要で、小さな修正では済まない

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
  記載されており、既知の制限として扱われている

### 再現手順

Raspberry Pi 4 の unicam (`/dev/video0`) で確認する。

1. `v4l2-ctl --list-formats-ext -d /dev/video0` は YUYV を
   `Stepwise 16x16 - 16376x16376 with step 1/1` と報告する
2. `VideoDeviceList::enumerate()` の結果から `formats()` を呼ぶと
   `Yuy2 16376x16376` の 1 件だけが返る
3. そのサイズで `VideoCapture::new` を呼ぶと `SessionCreateFailed` になる
   (fps 30 / 1 のいずれでも)
4. 同じデバイスで 640x480@30、640x480@15、1920x1080@30 は成功する

## 設計方針

- `VideoFormat` で stepwise の範囲を表現できるようにする。表現方法は実装時に決める
  - `width` / `height` を範囲に変更する (後方互換なし)
  - 代表サイズを複数報告する (範囲の step は失われる)
  - `VideoDevice` に範囲を返す別のメソッドを追加する
- どの方法でも、列挙したサイズ (または範囲内のサイズ) でキャプチャを開始できることを保証する
- `skills/shiguredo-video-device/SKILL.md` と `src/types.rs` の `VideoFormat` の
  rustdoc を実装に合わせて更新する
- 0062 の項目 6 は「V4L2 は stepwise を範囲として報告する」に更新する

## 完了条件

- stepwise のみを報告するデバイスで、`formats()` の結果から選んだサイズで
  `VideoCapture::new` が成功する
- `VideoFormat` の値の意味が rustdoc と `skills/shiguredo-video-device/SKILL.md` に
  記載されている
- Raspberry Pi 4 の unicam で、列挙結果から 640x480 を選んでキャプチャを開始できる
  ことを確認する

## 関連 issue

- 0044: V4L2 の列挙失敗の検知。本 issue とは別の列挙問題
- 0062: 公開 API のバックエンド差を doc に明記する。項目 6 が本 issue の挙動に言及している
