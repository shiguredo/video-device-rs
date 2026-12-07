# Rust 側の重複したフレーム構築・列挙ラッパー・文字列取得と doc を整理する

- Priority: Low
- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/refactor-rust-duplication
- Polished: 2026-12-07

## 目的

Rust 側に、ほぼ同一のコードや doc が複数箇所に存在する。片方だけ修正されるリスクを減らすため整理する。

1. `src/capture_ffi.rs` の `frame_callback` の NV12 分岐と I420 分岐の本体は、呼ぶプレーンサイズ関数（`nv12_plane_sizes` / `i420_plane_sizes`）とコメント以外が完全に同一
2. `src/capture_mf.rs` の `process_sample` の NV12 分岐と I420 分岐の本体も、使用するサイズ関数と `stride_uv` 以外が同一
3. `src/device.rs` の `VideoDeviceList::enumerate_avf` / `enumerate_v4l2` / `enumerate_pipewire` は、関数本体のうち、呼ぶ列挙関数以外の 9 行が完全に同一
4. `src/capture_mf.rs` の `get_device_symbolic_link` と `src/device_mf.rs` の `get_device_string` は、MF 属性の文字列取得ロジックが重複している
5. `src/capture_ffi.rs` と `src/capture_mf.rs` の内部 impl の doc が公開 API の doc の大部分を複製している（doc の重複）。対象は `src/capture_ffi.rs` の `FfiCaptureImpl::new` / `new_avf` / `new_v4l2` / `new_pipewire` / `start` / `stop` / `config` と、`src/capture_mf.rs` の `MfCaptureImpl::start` / `stop` / `config` の doc

## 優先度根拠

- Low。挙動に影響しない整理
- 重複は将来の修正漏れの温床になる
- `/review-code` の改善指摘として起票され、本審でも実ファイルで重複を再確認した

## 現状

- `frame_callback` は NV12 / I420 で `VideoFrame { data, uv_data: Some(...), ... }` をそれぞれ構築している
- `process_sample` も NV12 / I420 で `VideoFrame` をそれぞれ構築している
- `device.rs` の 3 つの `enumerate_*` は `inner.as_slice().iter().map(|d| VideoDevice(VideoDeviceInner::Ffi(*d))).collect()` を繰り返す
- `get_device_symbolic_link` は `get_device_string` と同じ MF 属性取得処理を、シンボリックリンクのキー固定で実装している
- `FfiCaptureImpl` / `MfCaptureImpl` の `start` / `stop` / `config` などの doc は、公開 API の doc を複製している

## 設計方針

- `frame_callback` の NV12 / I420 は、`(y_size, uv_size)` の計算だけを分岐し、`uv_data` の NULL チェックと `VideoFrame` の構築は 1 箇所にまとめる
- `process_sample` の NV12 / I420 は、`required` と `stride_uv` の計算だけを分岐し、`y_size` の計算と `VideoFrame` の構築を 1 箇所にまとめる
- YUY2 / MJPEG の分岐は本 issue の対象外とし、現状のまま残す
- `device.rs` に private な `fn from_ffi(inner: FfiDeviceListImpl) -> Self` を用意する。`FfiDeviceListImpl` は FFI バックエンド有効時だけ存在するため、`#[cfg(any(enable_avf, enable_v4l2, enable_pipewire))]` を付ける
- MF の文字列取得を `src/device_mf.rs` の `get_device_string` に統合し、`pub(crate)` にする
- `src/capture_mf.rs` の `get_device_symbolic_link` は削除し、`get_device_string(activate, &MF_DEVSOURCE_ATTRIBUTE_SOURCE_TYPE_VIDCAP_SYMBOLIC_LINK)` を直接呼ぶ。新しいモジュールは作らない
- `src/capture_ffi.rs` / `src/capture_mf.rs` の内部 impl の doc は、公開 API の該当メソッド（`VideoCapture::new_avf` / `new_v4l2` / `new_pipewire` / `start` / `stop` / `config`）を参照する 1 行に置き換える。`FfiCaptureImpl::new` は公開 API の `new` と 1 対 1 に対応しないため、公開 API の doc と重複する記述を削り、内部固有の説明だけを残す。型（`FfiCaptureImpl` / `MfCaptureImpl`）の doc と `src/device_mf.rs` の `MfDeviceImpl` の doc は対象外とする。例: ``/// 公開 API [`VideoCapture::start`](crate::VideoCapture::start) の契約に従う。``

## 関連 issue

本 issue の前提や設計に関わる主な issue は次のとおり。いずれも着手の前提ではない。先に実装された場合は次の点に注意して進める。

- `issues/0055-bug-mf-capture-thread-hardening.md` は `get_configured_format` で `MF_MT_DEFAULT_STRIDE` を取得し、`process_sample` でその stride を使う形に変更し、`get_device_symbolic_link` / `get_device_string` に 4096 文字の上限を追加する。先に実装されても NV12 / I420 の差は `required` と `stride_uv` のままで、文字列取得の 2 関数も同一のままなので、本 issue の統合方針はそのまま適用できる
- `issues/0056-hardening-ffi-boundary-defense.md` は `frame_callback` にフォーマットごとの最小ストライド検証を追加する。先に実装された場合、NV12 / I420 の分岐は `(y_size, uv_size)` に加えて最小 UV ストライドの検証内容も異なるため、それも分岐対象に含めて統合する
- `issues/0064-doc-docs-comments-consistency.md` の項目 8 は本 issue の項目 5 と同じ doc の重複を扱い、0064 側が本 issue に委ねている。0064 が先に実装された場合は、残っている doc だけを対象にする

## 変更対象

- `src/capture_ffi.rs`: `frame_callback` の NV12 / I420 分岐の統合、内部 impl の doc の整理
- `src/capture_mf.rs`: `process_sample` の NV12 / I420 分岐の統合、`get_device_symbolic_link` の削除、`activate_device` の `get_device_string` 呼び出しへの変更、内部 impl の doc の整理
- `src/device.rs`: `VideoDeviceList::from_ffi` の追加と `enumerate_avf` / `enumerate_v4l2` / `enumerate_pipewire` の共通化
- `src/device_mf.rs`: `get_device_string` を `pub(crate)` にする
- `CHANGES.md`: `## develop` の `### misc` に `[UPDATE]` エントリを追加する

## 完了条件

- 既存の公開 API の挙動が変わっていないこと
- 目的に列挙した 5 項目の重複が解消されている
- `cargo clippy --workspace --all-targets -- -D warnings` が通る
- `cargo test --workspace` が通る
- CI の全バックエンド matrix（Ubuntu の V4L2 / PipeWire / 両方、Ubuntu ARM、macOS、Windows）でビルドとテストが通る
- `CHANGES.md` の `## develop` の `### misc` に `[UPDATE]` エントリが追加されている

## 解決方法

{完了時に記入}
