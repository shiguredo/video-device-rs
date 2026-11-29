# PipeWire が SPA_PARAM_Format の解除を無視して古い形式を使い続ける

- Priority: Medium
- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-pipewire-format-clear
- Polished: 2026-11-30

## 目的

PipeWire バックエンドで、producer が `SPA_PARAM_Format` を解除したときに、
古い `negotiated_width` / `negotiated_height` / `negotiated_format` を使い続ける
状態をなくす。解除後にフレームが届くと、実際の寸法・形式と異なる解釈で
スライスを作るか、サイズ検証で全フレームを破棄する。

## 優先度根拠

- Medium。フォーマットの再ネゴシエーションは通常のストリーミング中に起こりうる。
  解除を無視すると「フレームが来ない」「寸法が違う」という無音故障になり、
  利用者に原因が伝わらない
- PipeWire の公式 example (`src/examples/video-play.c`) は `param == NULL` を
  「format のクリア」として扱う（`/* NULL means to clear the format */`）

## 現状

`src/video_pipewire.c` の `on_param_changed` は、`param` が `NULL` のとき
先頭で return する。

```c
if (id != SPA_PARAM_Format || !param) {
    return;
}
```

このため `format_ready` は 1 のまま、`negotiated_*` も直前の値のまま残る。
`on_process` は古い寸法と形式で `required_bytes_*` を計算し、バッファを検証する。
`on_process` は `format_ready == 0` の間、バッファを dequeue せずに早期 return する。

## 設計方針

- `id == SPA_PARAM_Format` かつ `param == NULL` のとき、`format_ready` を 0 に戻し、
  `negotiated_width` / `negotiated_height` / `negotiated_format` を 0 に戻す。
  `format_ready` が 0 のときは解除として扱わず、何もしない
  （初期ネゴシエーション中の NULL で `start()` を失敗させない）
- `on_process` は `format_ready == 0` の間、バッファを dequeue せずに早期 return する
  既存の動作を維持する。解除後に届いたフレームはコールバックへ渡さない
- `atomic_load(&session->running)` が 0 のとき（`start()` の待機中）は、`stream_error` を
  立てて `pw_thread_loop_signal` する。`video_pipewire_session_start` の待機ループは
  `stream_error` を `PW_STREAM_STATE_STREAMING` より先に判定し、`start()` を -5 で
  失敗させる
- `atomic_load(&session->running)` が 1 のとき（動作中）も `stream_error` を立てて
  `pw_thread_loop_signal` する。`stop()` は void を返すため `stream_error` だけでは
  利用者に伝わらない。初回のみ stderr に英語のログを出して、新しい形式が通知されるまで
  フレームが止まることを知らせる。`stream_error` は 0031 / 0036 で stop / start 時に
  リセットされる設計であるため、ログを通知の主経路とする
- 解除後に新しい形式が通知され、その形式が NV12 / YUY2 / I420 のいずれかとして
  解析できた場合に、`stream_error` を 0 に戻し、`format_ready` を 1 に戻して
  `negotiated_*` を更新する。新しい形式でフレームが再開する。未知の raw フォーマットの
  扱いは 0047 の範囲とし、`stream_error` を 0 に戻さない
- `SPA_PARAM_Format` 以外の param の解除（`SPA_PARAM_Tag` / `SPA_PARAM_Latency` など）は
  従来どおり無視する

## 変更対象

- `src/video_pipewire.c`: `on_param_changed` の `SPA_PARAM_Format` 解除処理、
  `stream_error` の設定と `pw_thread_loop_signal`、`video_pipewire_session_start` の
  待機ループの判定順序
- `CHANGES.md`: `## develop` に `[FIX]` エントリ

## 完了条件

- `SPA_PARAM_Format` の解除後に、古い `negotiated_*` を使ったフレームが
  コールバックへ渡らない
- 解除後に新しい形式が通知された場合、その形式でフレームが再開する
- `start()` の待機中の解除は `start()` がエラーを返す
- 動作中の解除で、初回のみ stderr に英語のログが出る
- 解除後に有効な新しい形式が通知された場合、`stream_error` が 0 に戻る
- Linux 実機で、再ネゴシエーションを発生させて確認する
- `CHANGES.md` の `## develop` に `[FIX]` エントリを追加する
- `cargo test --workspace --no-default-features --features default-pipewire` と
  `cargo clippy --workspace --all-targets --no-default-features --features default-pipewire -- -D warnings` が通る

## 確認方法

1. Linux 実機で `VIDEO_DEVICE_DEVICE_TEST=1 cargo test --workspace --no-default-features --features default-pipewire` を実行し、既存のキャプチャテストが通ることを確認する
2. `cargo run --example camera_preview --no-default-features --features default-pipewire` でキャプチャを開始する
3. キャプチャ中に producer のフォーマットを変更またはクリアする。producer を停止もしくは再起動する、または `pw-cli` で対象ノードの `SPA_PARAM_Format` を変更する
4. 解除時に stderr に英語のログが出ること、新しい形式が通知された後にフレームが再開することを確認する

## スコープ外

- `SPA_PARAM_Format` 以外の param の解除
- 未知の raw フォーマットの扱い（0047 の範囲）
- stop→start のリソースリークと `stream_error` のリセット（0031 / 0036 の範囲）

## 解決方法

{完了時に記入}
