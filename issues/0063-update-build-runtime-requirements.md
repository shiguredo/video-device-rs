# ビルド・動作要件（PipeWire の最低バージョン）を修正する

- Priority: Medium
- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Model: deepseek-v4.1-flash:1017
- Branch: feature/update-build-runtime-requirements
- Polished: 2026-12-06

## 目的

README.md / docs/LINUX.md / skills/shiguredo-video-device/SKILL.md のビルド・動作要件のうち、PipeWire の最低バージョンが未記載である。libclang / 最低 macOS バージョン / ランタイム依存は追記済みで、残りを完了させる。

## 優先度根拠

- Medium。Ubuntu 22.04 の PipeWire は 0.3.48 であり、0.3.49 で導入された `pw_init` / `pw_deinit` の参照カウントが無い。
  `src/video_pipewire.c` は列挙とキャプチャで `pw_init` / `pw_deinit` を対で呼ぶため、0.3.48 以前では列挙とキャプチャの並行利用時に
  `pw_deinit` がグローバル状態を早期に解放し、初期化失敗やクラッシュの原因になりうる。
  ビルド時の開発パッケージは 0.3.48 でもよいが、実行時の共有ライブラリとデーモンは 0.3.49 以上が必要である
- 利用者が最初に参照するドキュメントの記載漏れであり、早期修正が望ましい
- `/review-code` の重要指摘として確認済み

## 現状

- README.md の「## 動作要件」は Rust 1.95 以上と macOS 14.0 以上を明記しているが、PipeWire の最低バージョンは無い。macOS 14.0 以上は `AVCaptureDeviceTypeExternal` を利用するためである
- README.md の「### Ubuntu (Linux)」と docs/LINUX.md の「### ビルド依存」は `libclang-dev` を明記している
- README.md と docs/LINUX.md の PipeWire 節は `libclang-dev` / `libpipewire-0.3-dev` / `pkg-config` を明記し、実行時に `libpipewire-0.3` の共有ライブラリと PipeWire デーモンが必要であることを明記している
- `.github/workflows/ci.yml` は Linux の V4L2 ジョブで `libclang-dev`、PipeWire ジョブで `libpipewire-0.3-dev` と `libclang-dev` を導入している。`.github/workflows/release.yml` は `libclang-dev` のみを導入している（`cargo publish` は既定の V4L2 をビルドするため）。`pkg-config` は CI で明示導入していないが、ubuntu-24.04 イメージに含まれる
- docs/LINUX.md の PipeWire 節と `skills/shiguredo-video-device/SKILL.md` の「バージョン情報」と「### ビルド要件」には PipeWire の最低バージョンが無い。README.md の「## 動作要件」にも無い。README.md の PipeWire バックエンドの段落はビルド依存と実行時依存を明記しているが、バージョンは明記していない
  - `skills/shiguredo-video-device/SKILL.md` の「バージョン情報」は「最小 Rust バージョン: 1.95」「最小 macOS バージョン: 14.0」を明記しているが、「最小 PipeWire バージョン」が無い。「### ビルド要件」の Linux (PipeWire) 行は「libclang と `libpipewire-0.3-dev`、`pkg-config`」で、バージョンを明記していない
- `src/video_pipewire.c` の `video_pipewire_enumerate_devices` は `pw_init` と `pw_deinit` を対で呼び、`video_pipewire_session_create` は `pw_init` を呼び、`video_pipewire_session_destroy` が `pw_deinit` を呼ぶ
- PipeWire 0.3.49 の `src/pipewire/pipewire.c` では `pw_init` が `support->init_count` を増やし、`pw_deinit` が 0 になるまで解放しない。PipeWire 0.3.48 の同ファイルでは `pw_init` が `support->initialized` を立てるだけで、`pw_deinit` は参照カウントを見ずにグローバル状態を解放する
  - <https://gitlab.freedesktop.org/pipewire/pipewire/-/blob/0.3.48/src/pipewire/pipewire.c>
  - <https://gitlab.freedesktop.org/pipewire/pipewire/-/blob/0.3.49/src/pipewire/pipewire.c>
- `build.rs` は `MACOSX_DEPLOYMENT_TARGET` / `-mmacosx-version-min` を明示していない。`cc` クレートが `MACOSX_DEPLOYMENT_TARGET` または SDK の deployment target を使用する

## 設計方針

- docs/LINUX.md の「## PipeWire」の実行時依存の段落を「実行時には `libpipewire-0.3` 0.3.49 以上の共有ライブラリと、動作中の PipeWire デーモンが必要です」に更新する。0.3.49 で `pw_init` / `pw_deinit` の参照カウントが導入され、並行利用時にグローバル状態が早期に解放されるのを防げるためである。ビルド時の `libpipewire-0.3-dev` は 0.3.48 でもよく、要件は実行時の共有ライブラリとデーモンに限る
- docs/LINUX.md の「### 注意点」に、Ubuntu 22.04 の PipeWire は 0.3.48 のため実行時要件を満たさず、`pipewire` feature を使う場合は 0.3.49 以降へ更新する必要がある旨を追記する
- README.md の「## 動作要件」に「PipeWire 0.3.49 以上 (`pipewire` feature を利用する場合)」を 1 行追記する。README.md は利用者が最初に参照するため。README.md の PipeWire バックエンドの実行時依存の段落は、既に `libpipewire-0.3` と PipeWire デーモンが必要であることを明記しているため、バージョンの追記は「## 動作要件」に集約する。Linux 固有の詳細は docs/LINUX.md に置き、`issues/0064-doc-docs-comments-consistency.md` の重複整理と衝突しないようにする
- `skills/shiguredo-video-device/SKILL.md` の「バージョン情報」に「最小 PipeWire バージョン: 0.3.49 (Linux の `pipewire` feature 利用時、実行時)」を追加し、「### ビルド要件」の Linux (PipeWire) 行に実行時要件を追記する。README.md の Agent Skills 節から参照されている利用者向け情報である
- `pipewire` feature を使う場合だけ 0.3.49 以上を要求し、V4L2 のみの利用者には PipeWire を要求しないことを明記する
- 最低 macOS バージョン（14.0 以上）は README.md に明記済み。`@available` / `AVCaptureDeviceTypeExternalUnknown` へのフォールバックは行わず、macOS 14.0 以上を前提とする。`issues/0049-bug-avf-device-selection.md` の「README のとおり macOS 14.0 以上を前提とするため、`@available` は不要」と整合させる
- `build.rs` は変更しない。README.md で macOS 14.0 以上を要求するため、deployment target の明示は必須としない
- libclang とランタイム依存の記述の存在は追記済みのため、依存パッケージの追加は不要。PipeWire の最低バージョンだけを追記する

## 完了条件

- docs/LINUX.md の「## PipeWire」に、PipeWire 0.3.49 以上の共有ライブラリとデーモンが必要であること、ビルド時の `libpipewire-0.3-dev` は 0.3.48 でもよいことが明記されている
- docs/LINUX.md の「### 注意点」に、Ubuntu 22.04 の PipeWire 0.3.48 では実行時要件を満たさないことが明記されている
- README.md の「## 動作要件」に、`pipewire` feature を利用する場合の PipeWire 0.3.49 以上が明記されている
- `skills/shiguredo-video-device/SKILL.md` の「バージョン情報」と「### ビルド要件」に、PipeWire 0.3.49 以上の実行時要件が明記されている
- README.md と docs/LINUX.md のビルド手順が CI と release の Linux 依存導入（`libclang-dev`、CI の PipeWire ジョブの `libpipewire-0.3-dev`）と矛盾しない。`pkg-config` は CI イメージに含まれるため、CI で明示導入していなくても docs の記載と矛盾しない
- ランタイム依存の記述が `pipewire` feature の有無と整合している（PipeWire 0.3.49 以上の要件は `pipewire` feature を使う場合だけに適用される）
- 最低 macOS バージョン 14.0 以上が README.md に明記されている
- README.md と docs/LINUX.md の手順が、Rust ツールチェーンと C コンパイラ（Ubuntu では `build-essential` など）が導入済みの環境で Ubuntu / macOS / Windows のビルドに成功する

## 解決方法

{完了時に記入}
