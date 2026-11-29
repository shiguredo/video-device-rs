# PipeWire が無効な PTS を有効値として扱い、タイムスタンプが 0 になる

- Priority: Medium
- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/fix-pipewire-invalid-pts
- Polished: 2026-11-30

## 目的

PipeWire バックエンドで、producer が `spa_meta_header.pts` に無効値を入れた場合に、
`VideoFrame.timestamp_us` が 0 になる問題を直す。0 が全フレームに並ぶと、
利用側の同期・遅延計測・フレーム間引きが破綻する。

現行実装は `SPA_META_Header` を要求していないため PTS 経路が到達せず、
常に `clock_gettime(CLOCK_MONOTONIC)` の受信時刻を使っている。本 issue では
`SPA_META_Header` を要求して producer の PTS を使えるようにし、そのうえで
無効な PTS を弾く。

## 優先度根拠

- Medium。PipeWire の公式 example (`src/examples/video-src.c`) は無効値として
  `-1` を代入しており、`SPA_META_Header` を要求した producer で再現しうる
- タイムスタンプは公開 API の一部で、0 は「有効な時刻」と区別できない
- `skills/shiguredo-video-device/SKILL.md` は PipeWire の `timestamp_us` を
  「バッファの PTS (無ければ `CLOCK_MONOTONIC`)」と説明しているが、現行実装は
  PTS を使っていない。実装を記述に合わせる必要がある

## 現状

`src/video_pipewire.c` の `on_process` は、`SPA_META_Header` の `pts` を次の条件で
有効とみなす。

```c
if (header && header->pts != (int64_t)INT64_MIN) {
    timestamp_us = header->pts / 1000;
} else {
    /* CLOCK_MONOTONIC にフォールバック */
}
```

`spa_meta_header.pts` はナノ秒単位の presentation timestamp で、現行の PipeWire
ヘッダでは `CLOCK_MONOTONIC` に対する値と説明されている。SPA は
`SPA_TIME_INVALID` (`INT64_MIN`) を定義しているが、`spa_meta_header.pts` の
無効値として明記されておらず、PipeWire の公式 example は `-1` を代入する。
C の整数除算では `-1 / 1000` は 0 になるため、無効値が「時刻 0」として
利用者へ渡る。`INT64_MIN` だけを無効とする現在の判定では `-1` を弾けない。

さらに、`src/video_pipewire.c` の `video_pipewire_session_start` は、
`pw_stream_connect` に渡す params を次のように 1 個だけ組み立てている。

```c
const struct spa_pod* params[1];
...
int result = pw_stream_connect(
    session->stream, PW_DIRECTION_INPUT, PW_ID_ANY,
    PW_STREAM_FLAG_AUTOCONNECT | PW_STREAM_FLAG_MAP_BUFFERS,
    params, 1);
```

`params[0]` は `SPA_PARAM_EnumFormat` だけで、`SPA_PARAM_Meta` を含んでいない。
`pw_stream` の `add_params` が自動で追加する meta は `SPA_META_Busy` だけなので、
`spa_buffer_find_meta_data` は常に NULL を返し、現在の PTS 経路は到達しない。
`timestamp_us` は常に `clock_gettime(CLOCK_MONOTONIC)` の受信時刻になる。

## 設計方針

- `video_pipewire_session_start` の `pw_stream_connect` に `SPA_PARAM_Meta`
  (`SPA_META_Header`, `sizeof(struct spa_meta_header)`) を追加し、producer の
  PTS を受け取れるようにする。params 配列を 2 要素に増やし、`pw_stream_connect`
  に渡す個数も 2 にする。公式 example と同じ形で組み立てる

  ```c
  params[1] = spa_pod_builder_add_object(&builder,
      SPA_TYPE_OBJECT_ParamMeta, SPA_PARAM_Meta,
      SPA_PARAM_META_type, SPA_POD_Id(SPA_META_Header),
      SPA_PARAM_META_size, SPA_POD_Int(sizeof(struct spa_meta_header)));
  ```

- `on_process` では `header && header->pts > 0` のときだけ PTS をナノ秒から
  マイクロ秒へ変換する。`pts <= 0` は無効として
  `clock_gettime(CLOCK_MONOTONIC)` の値へフォールバックする
- `SPA_TIME_INVALID` (`INT64_MIN`) は定義済みだが、producer が `-1` を入れるため
  0 以下を無効とする。この理由を日本語のコードコメントに残す
- フォールバック側のマイクロ秒変換は既存のまま使う
- タイムスタンプの起点がバックエンド依存であることは公開 doc の範囲とし、
  この issue では値の妥当性だけを扱う
- `on_process` のタイムスタンプ決定は、`spa_meta_header` に依存しない引数の
  関数として `src/video_pipewire.h` に公開する。`header` が無い場合は
  `INT64_MIN` を渡してフォールバックさせる
- `spa_pod_builder_add_object` の NULL 戻り値の確認は
  `issues/0036-bug-pipewire-error-path-hardening.md` の範囲とし、本 issue では
  追加の NULL 確認をしない。追加した `params[1]` が NULL の場合は
  `SPA_META_Header` が付かず、`clock_gettime` のフォールバックになる

## 変更対象

- `src/video_pipewire.c`: `video_pipewire_session_start` の `SPA_PARAM_Meta` 追加と
  `on_process` の PTS 判定
- `src/video_pipewire.h`: `on_process` のタイムスタンプ決定を、`spa_meta_header` に
  依存しない引数の関数として公開する
- `src/capture_ffi.rs`: 公開した関数を呼ぶ `#[cfg(all(test, enable_pipewire))]` の
  装置不要テスト
- `CHANGES.md`: `## develop` の `[FIX]` エントリ

## 完了条件

- `video_pipewire_session_start` の `pw_stream_connect` が
  `SPA_PARAM_Meta` (`SPA_META_Header`) を要求していることをコードレビューで確認する
- `pts` が `-1` または 0 のフレームで、`timestamp_us` が単調時計由来の正の値になる
- `pts` が正のフレームでは、`pts / 1000` の値になる
- 装置不要のテストで、header が無い場合と `pts` が `-1` / `0` / `INT64_MIN` の場合に
  `timestamp_us` が `clock_gettime(CLOCK_MONOTONIC)` 由来の正の値になり、`pts` が
  正の場合に `pts / 1000` になることを確認する
- Linux 実機で、PTS を提供する producer からキャプチャし、`timestamp_us` が 0 で
  ないことを確認する。負値 PTS の producer を用意できない場合は、装置不要の
  テストで代替する
- `CHANGES.md` の `## develop` に `[FIX]` エントリを追加する
- `cargo test --workspace --no-default-features --features default-pipewire` と
  `cargo clippy --workspace --all-targets --no-default-features --features default-pipewire -- -D warnings` が通る

## スコープ外

- `timestamp_us` の起点がバックエンドで異なることの rustdoc への記載は
  `issues/0062-doc-public-api-backend-differences.md` の範囲。0062 の PipeWire の
  記述は、0062 の対応時に本 issue の結果へ合わせる
- `SPA_META_VideoCrop` など他の meta の要求と `on_process` のバッファ契約は
  `issues/0046-bug-pipewire-frame-buffer-contract.md` の範囲

## 解決方法

{完了時に記入}
