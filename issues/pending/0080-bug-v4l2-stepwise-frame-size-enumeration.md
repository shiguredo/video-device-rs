# V4L2 の stepwise フレームサイズ列挙が実際に開けない最大サイズだけを返す

- Priority: Medium
- Created: 2026-12-09
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-v4l2-stepwise-frame-size-enumeration
- Polished: (手動で対応)

## 目的

V4L2 バックエンドで stepwise / continuous のフレームサイズだけを公開するデバイスでも、
`VideoDevice::formats()` または stepwise の範囲を返す追加メソッドの結果から、
キャプチャに使うサイズを選べるようにする。

現在は stepwise の最大サイズを 1 件だけ報告するため、その最大サイズが開けない
デバイスでは、利用者が列挙結果をそのまま `VideoCaptureConfig` に使うと
`SessionCreateFailed` になる。報告された Raspberry Pi 4 の unicam では 640x480 や
1920x1080 では開けるが、列挙結果からはそれが分からない。

## 優先度根拠

- Medium。列挙結果をそのまま使う利用者 (サンプルを含む) が、実際には開けるサイズを
  選べずに失敗する。サイズを明示すれば回避できるが、`formats()` がデバイスの対応
  フォーマットを表すという前提を裏切る
- stepwise のみを報告するデバイスは実在する。Raspberry Pi 4 の unicam は YUYV を
  stepwise 16x16 - 16376x16376 step 1 として報告する (報告された環境での値であり、
  正確な min / max / step はデバイスとドライバに依存する)
- 修正には、`VideoFormat` で範囲を表すか代表サイズを複数報告するか、範囲を返す別の
  メソッドを追加するかの設計判断が必要で、小さな修正では済まない。方式によっては
  公開 API の後方互換がなくなる

## 現状

`src/video_v4l2.c` の `enumerate_device_formats` は、`VIDIOC_ENUM_FRAMESIZES` が
`V4L2_FRMSIZE_TYPE_STEPWISE` / `V4L2_FRMSIZE_TYPE_CONTINUOUS` を返した場合に
`stepwise.max_width` / `stepwise.max_height` を 1 件のフォーマットとして追加する。
`V4L2_FRMSIZE_TYPE_DISCRETE` のときだけ実際の対応サイズが列挙される。

- `src/types.rs` の `VideoFormat` は `width` / `height` を単一の値として持つため、
  範囲 (min / max / step) を表現できない
- `src/video.h` の `VideoFormatEntry` も `width` / `height` を単一の値として持つため、
  範囲を C 側から渡せない
- fps は報告する最大サイズに対して `VIDIOC_ENUM_FRAMEINTERVALS` で取得している
- `skills/shiguredo-video-device/SKILL.md` の「バックエンドごとの挙動差」には
  「stepwise / continuous のフレームサイズは最大サイズの 1 件だけを報告する」と
  記載されている。ただし「既知の制限事項」の節には記載がない
- `VideoFormat` の `width` / `height` は、各バックエンドの詰め替え
  (`src/device_ffi.rs` / `src/device_mf.rs` / `src/video_avf.m` /
  `src/video_pipewire.c`) と、`examples/device_info.rs` /
  `examples/camera_preview.rs` / `tests/test_pipewire.rs` / `README.md` /
  `skills/shiguredo-video-device/SKILL.md` / `.github/workflows/ci.yml` の jq で
  単一の値として参照されている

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

- stepwise のフレームサイズを公開 API で扱えるようにする。表現方法は実装時に決める
  - `width` / `height` を範囲に変更する (後方互換なし)
  - 代表サイズを複数報告する (範囲の step は失われる)
  - `VideoDevice` に範囲を返す別のメソッドを追加する
- 範囲を報告する方式では、`stepwise.min_width` / `max_width` / `step_width` と
  `min_height` / `max_height` / `step_height` をドライバの報告値から取り、
  `step_width` / `step_height` が 0 の場合は 1 とする。
  `V4L2_FRMSIZE_TYPE_CONTINUOUS` では step を 1 とする。代表サイズを報告する方式でも、
  報告するサイズはその範囲内かつ step に整合するものだけにし（公開する値には step を
  含めない）、範囲外のサイズを報告しない
- どの方法でも、列挙結果から利用者が選んだサイズでキャプチャを開始できることを
  目標とする。ただし、列挙結果はドライバの報告値であり、報告されたすべてのサイズで
  開始できることを保証しない。範囲を報告する方式では範囲内のすべてのサイズで開始
  できることを保証しないこと、代表サイズを報告する方式ではどのサイズを報告するかの
  選び方と、報告したサイズでも開けない場合があることを、rustdoc と
  `skills/shiguredo-video-device/SKILL.md` に明記する
- fps は、選んだ表現方法に合わせて `min_fps` / `max_fps` がどのサイズの値かを決め、
  rustdoc と `skills/shiguredo-video-device/SKILL.md` に明記する。現行は報告する最大
  サイズで `VIDIOC_ENUM_FRAMEINTERVALS` を呼んでいる
- `src/types.rs` の `VideoFormat` と、必要なら `src/device.rs` の
  `VideoDevice::formats` / 追加メソッドの rustdoc を実装に合わせて更新する
- 0062 の項目 6 は、選んだ表現方法に合わせる。0062 が open なら 0062 の本文を
  更新し、closed なら項目 6 が指す rustdoc を実装に合わせて更新する。範囲を報告する
  方式なら「V4L2 は stepwise を範囲として報告する」、代表サイズを報告する方式なら
  「V4L2 は stepwise の代表サイズを複数報告する」にする
- 公開 API または公開挙動を変更する方式を選んだ場合は、影響範囲の呼び出し元と
  `CHANGES.md` も更新する

## 完了条件

- Raspberry Pi 4 の unicam で、`formats()` または追加メソッドの結果から 640x480 を
  選んで `VideoCapture::new` が成功することを実機で確認する
- `VideoFormat` と、範囲を返す別メソッドを追加する方式を選んだ場合はそのメソッドの
  値の意味 (範囲か代表サイズか、`min_fps` / `max_fps` がどのサイズの値か、報告された
  すべてのサイズで開始できるとは限らないこと) が rustdoc と
  `skills/shiguredo-video-device/SKILL.md` に記載されている
- 選んだ表現方法に応じて影響範囲の呼び出し元と `CHANGES.md` が更新され、
  `make check` / `make test` / `make clippy` が通る
- 報告するサイズがドライバの報告する範囲外にならない。範囲を報告する方式では
  min / max が `VIDIOC_ENUM_FRAMESIZES` の報告値と一致し、step は stepwise では報告値
  (0 の場合は 1)、continuous では 1 になる。代表サイズ方式では全エントリが範囲内かつ
  step に整合する
- 0062 の項目 6 が指す内容が選んだ表現方法に合っている。0062 が open なら 0062 の
  本文を更新し、closed なら項目 6 が指す rustdoc を実装に合わせて更新する

## 関連 issue

- 0044: V4L2 の列挙失敗の検知。本 issue とは別の列挙問題
- 0062: 公開 API のバックエンド差を doc に明記する。項目 6 が本 issue の挙動に言及している

## pending 理由

公開 API で stepwise のフレームサイズをどう表すかが未決定である。設計方針には
`VideoFormat` の `width` / `height` を範囲に変更する案・代表サイズを複数報告する案・
範囲を返す別メソッドを追加する案の 3 案が併記され、「表現方法は実装時に決める」と
されている。どの案を採るかで、`src/video.h` の `VideoFormatEntry`、各バックエンドの
詰め替え、examples / tests / README / skill / CI の jq フィルタ、`CHANGES.md` の
エントリの要否と種別が変わり、後方互換の有無も変わる。

リポジトリの履歴では、自動磨き上げが設計を確定しようとした 2 案 (5a013e3 の代表サイズ
方式と 19de067 の範囲型方式) がいずれも revert (934769d / 979173c) され、e74bad4 で
`Polished: (手動で対応)` が設定されている。現行コードの `src/video_v4l2.c` の
`enumerate_device_formats` は今も最大サイズ 1 件だけを報告しているため、バグは残って
いる。closed にはせず、設計判断を人間が行うまで実装方針を確定できないため pending と
する。再開条件は、表現方法の決定と、その方式に応じた変更範囲・完了条件の確定である。
