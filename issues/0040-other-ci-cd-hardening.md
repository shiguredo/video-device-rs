# CI/CD のハードニング

- Priority: Medium
- Created: 2026-07-20
- Completed: {YYYY-MM-DD}
- Model: qwen3.8-max-preview
- Branch: feature/update-ci-cd-hardening
- Polished: 2026-12-05

## 目的

CI/CD ワークフローに 2 つの不備がある。(1) `mjpeg` feature のコードパスが一切テストされていない、(3) 任意のタグ push でリリース + publish が発火する。これらを修正する。

共有アクションの参照形式 (2) は、`shiguredo-github-actions` スキルの規約により `shiguredo/*` の action を `@main` のままとするため、本 issue では変更しない。

MSRV 検証 (4) は `rust-toolchain.toml` の `channel = "1.95"` と CI の `rustup show` により、Rust をビルドする CI ジョブで既に担保されているため、本 issue では追加ジョブを設けない。

## 優先度根拠

- Medium。(1) は `enable_mjpeg` cfg のコードがコンパイルもテストもされていないカバレッジの穴、(3) は任意タグによるリリース + publish の発火リスク
- いずれもランタイムのバグではないが、品質保証・セキュリティの観点で早期に対応すべき
- `/review-code` の重要指摘として確認

## 現状

### (1) mjpeg feature 未テスト（`.github/workflows/ci.yml` の `ci` ジョブの matrix）

CI matrix に `--features mjpeg` のジョブがない。`src/frame_math.rs` の `mjpeg_payload_bytes` 関数（現行実装では `#[cfg(enable_mjpeg)]`）と、`src/capture_ffi.rs` の `PixelFormat::Mjpeg` 分岐にある `#[cfg(enable_mjpeg)]` 側のペイロード変換経路が、コンパイルもテストもされていない。

### (2) 共有アクションの参照形式（規約どおり・対応不要）

```yaml
uses: shiguredo/github-actions/.github/actions/rust-cache@main
uses: shiguredo/github-actions/.github/actions/slack-notify@main
```

`actions/checkout` などの外部 action はコミットハッシュでピン留めしている。一方、`shiguredo/github-actions` の `@main` 参照は `shiguredo-github-actions` スキルの規約どおりである。

`shiguredo-github-actions` スキルは「時雨堂のリポジトリ (`shiguredo/*`) の action は例外とし、`@main` のままにすること」「コミットハッシュ固定やタグ参照に変換しないこと」と定めている。この規約は 2026-11-15 に追加されたため、本 issue の前回の磨き上げ (2026-11-04) 時点の「ハッシュ固定する」という設計は現行規約に合わない。

`update-actions` スキルも `shiguredo/*` の action を対象外として扱い、`@main` 以外の参照を「`@main` 以外の時雨堂 action（要注意）」として報告するだけで、固定済みのハッシュは更新しない。

`shiguredo/github-actions` にはリリースおよびタグが存在しない（2026-12-05 時点で `git ls-remote --tags` と GitHub API の `releases` / `tags` が空であることを確認済み）。規約どおり `@main` を参照する現状のままでよく、本 issue では変更しない。

### (3) タグバリデーションなし（`.github/workflows/release.yml` の `on.push.tags`）

```yaml
on:
  push:
    tags:
      - "*"
```

`test-tag` のようなバージョン形式でないタグを push しても GitHub Release が作成され、`cargo publish` が試行される。

### (4) MSRV 検証（対応済み・追加対応なし）

`Cargo.toml` の `rust-version` は `1.95`、`rust-toolchain.toml` の `channel` も `1.95` で一致している。`.github/workflows/ci.yml` は `rustup show` で `rust-toolchain.toml` のツールチェーンを導入し、Rust をビルドするジョブは MSRV でビルドする。したがって MSRV 検証専用のジョブは不要であり、本 issue の完了条件には含めない。

## 設計方針

### (1) の修正

`ci` ジョブの matrix に mjpeg ジョブを追加する:

```yaml
- name: Ubuntu (v4l2,mjpeg)
  os: ubuntu-24.04
  cargo-flags: "--features mjpeg"
```

`mjpeg` feature は `v4l2` を含むため、V4L2 のビルドと mjpeg 関連のユニットテストが実行される。実デバイスが必要な MJPEG キャプチャ経路は `device-test` の対象外である。

### (2) の対応

変更しない。`shiguredo-github-actions` スキルの規約により、`shiguredo/*` の action は `@main` のままとする。`update-actions` は `shiguredo/*` を対象外として扱うため、`@main` 参照の追従は不要である。ハッシュ固定に変換すると、`update-actions` が「`@main` 以外の時雨堂 action（要注意）」として報告し、固定したハッシュも自動更新されないため、`@main` のまま維持する。

### (3) の修正

タグパターンをバージョン形式に制限する:

```yaml
on:
  push:
    tags:
      - "[0-9]+.[0-9]+.[0-9]+"
      - "[0-9]+.[0-9]+.[0-9]+-canary.[0-9]+"
```

GitHub Actions のタグフィルタは glob パターンであり、`[0-9]+` は 1 桁以上の数字、`.` はリテラルのドットとして解釈される。この形式は `2026.4.0` や `2026.4.0-canary.0` に一致し、`test-tag` には一致しない。

### (4) の対応

追加対応なし。`Cargo.toml` の `rust-version` と `rust-toolchain.toml` の `channel` を一致させ、CI の `rustup show` で MSRV を導入する現在の構成を維持する。

## 完了条件

- (1) CI matrix に mjpeg ジョブを追加する
- (2) 共有アクションの参照は `@main` のまま変更しない
- (3) `release.yml` のタグパターンをバージョン形式に制限する
- 既存のタグ (`2026.4.0` / `2026.4.0-canary.0` など) が新しいタグパターンに一致し、`test-tag` が一致しないことを確認する
- 既存の CI ジョブと追加する mjpeg ジョブが成功する
- mjpeg ジョブの追加とタグパターンの変更以外のワークフロー変更をしない
- `CHANGES.md` の `## develop` の `### misc` に `[UPDATE]` エントリと担当者行を追加する

## 解決方法

{完了時に記入}
