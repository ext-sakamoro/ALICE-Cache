# Changelog

All notable changes to ALICE-Cache will be documented in this file.

## [Unreleased]

### Security
- serde / serde_core / serde_derive を 1.0.229 から 1.0.230 へ (1.0.229 が取り下げられた、Cargo.lock、他の依存は動かしていない)
- serde_json を 1.0.157 へ (RUSTSEC-2026-0649 / RUSTSEC-2026-0650、Cargo.lock 1 個、他の依存は動かしていない)
- pyo3 と numpy を 0.27 から 0.29 に上げた (python feature): RUSTSEC-2026-0176 (`nth` / `nth_back` の範囲外読み出し) と RUSTSEC-2026-0177 (`PyCFunction::new_closure` の Sync 欠落) は 0.29.0 で直っている deny.toml の 2 件の ignore を外した

### Fixed
- Python の `AliceCache` を作ると未定義動作だった: `AliceCache` は 64 byte 境界の統計 counter (`PaddedAtomicU64`、`#[repr(C, align(64))]`) を持ち、それを値で持つ pyclass の中身は CPython が確保する 16 byte 境界を超えていた (debug build は pyo3 が misaligned pointer で止まり、release は黙ってずれた address で動く) binding は `Box<AliceCache>` で持つ core の型は変えない `src/python.rs` の pyclass 3 型に `align_of <= 16` の compile 時 assert

### Added
- 試験 `scripts/test_python_bindings.py`: `pyo3` 拡張を実行中の python 用に debug で build して import し、登録した名前が全部 export されること、jump consistent hash を Lamping-Veach の論文の手順 (script に書き下す) と、byte 鍵を FNV-1a 64 → jump と、batch を scalar と比べ、cache と sketch の基本動作を確かめる 8 本 (試験 0 本は失敗)
- CI: `python` job (runner の python3 で `pyo3` の clippy と上の試験、numpy は venv に入れる) これまで `pyo3` feature は CI で build されていなかった

### Changed
- CI: 公開文の検査 (`scripts/public_text.sh` / `.github/workflows/public-text.yml` / `scripts/test_public_text.py`) を ALICE-Audit の版にそろえ、検査器の pin を ALICE-Law a5824065 に上げた 枝の最初の push はその push が新しく公開する commit だけを読む
- CI (共有の写し): `scripts/entropy_guard.py` と試験、`scripts/id_move_check.py` と試験を ALICE-Law の表が移行先とする ALICE-Analytics の bytes にした (entropy_guard の許可は repo ごとの `scripts/entropy_guard.toml`、この repo は許可 0 件なので file を置かない)
- Cargo.lock を追跡する (git の branch で引く `alice-crypto` の commit を lock が決めるため、package integrity は lock の commit で patch する) CI の試験は `--locked`
- CI (package integrity): 自前の `cargo package` + 展開 build を、共有の `scripts/package_integrity.py` (git の branch で引く依存を lock の commit で patch して隔離 build) に替えた import 先の `alice_siblings_check.py` / `id_move_check.py` / `release_baseline.py` と各試験、`.github/actions/alice-siblings/action.yml` も同じ bytes で持つ clippy (pedantic) を feature `crypto` でも走らせ、`crypto_bridge` の 3 関数に `# Errors` を書いた `deny.toml` の `allow-git` に ALICE-Crypto を足した
- 依存: `alice-crypto` (feature `crypto`) を crates.io の 0.1 から git の main (0.7、feature `std-base` / `hash` / `aead`) に替えた 使われていなかった `alice-analytics` 0.3 (feature `analytics` は無効、`src/analytics_bridge.rs` が使う型を alice-analytics の main は公開していない) の依存を外した CI: `cargo test --lib --tests --features crypto` と、Cargo.lock の alice-* が全部 git から来ること (path / registry 0 件、alice-det-math は高々 1 つ) の検査を足し、feature の組合せの検査から `crypto` を外すのをやめた
- **破壊的**: `decompress` の戻り値を `Vec<u8>` から `Result<Vec<u8>, DecompressError>` に変更 切れた run、`compress` が書かない tag、`original_size` と違う長さを断る 以前はどれも成功として返していた `original_size` を超える出力は書く前に止める `compress` の出力は変わらない
- Licence: `AGPL-3.0-or-later` → `LicenseRef-Proprietary`
- CI: production code (`src/`) が OS の乱数・時刻を読まないことを検査する `scripts/entropy_guard.py` (試験 `scripts/test_entropy_guard.py`) を足した `RandomState` の使用 (`::default()` を含む)、`getrandom` `OsRng` `thread_rng` `SystemTime::now` `Instant::now` などを `#[cfg(test)]` の外で見つけると失敗し、読んだ file か pattern が 0 件でも失敗する `clippy.toml` の `disallowed-methods` / `disallowed-types` が同じ対象を型解決で止める CI (actionlint job) と preflight で走る
- CI: 上限の無かった 15 job に `timeout-minutes` を付けた (止まった step は共有 runner を GitHub の上限の 6 時間まで占有しうる) 値は直近の成功した run 10 本の所要時間の最大の 2 倍・中央値の 4 倍の大きい方を 5 分単位に切り上げ、cargo を使う job は最低 15 分 (cache が外れた build のため)、他は最低 10 分 fuzz は 30 分で、`workflow_dispatch` の `duration_seconds` は 1 から 1200 の整数 (先頭の 0 は不可、0 は libFuzzer で無制限になる) でなければ理由を出して止める (それより長い run は build と合わせて上限を超え途中で切れる) 入力は script に埋め込まず `env` で渡す `scripts/workflow_timeouts.py` (試験 `scripts/test_workflow_timeouts.py`、ALICE-LOL と byte 一致) が全 job の上限を検査し、job を 1 つも読めなければ失敗する CI (actionlint job) と preflight で走る
- CI: どの workflow も `ci/**` の branch への push でも走るようにした (`push.branches` に `ci/**` を足した) main に入れる前の commit をその branch で検証するため これまでは main への push と pull request でしか走らず、branch の commit には CI の結果が無かった ci.yml には concurrency を足し、同じ branch に新しい commit が来たら古い run を止める (main では commit ごとに別の group で止めない) path の条件がある workflow (fuzz / security-audit) は従来どおり対象の path が変わった時だけ走る、その 2 つにも ci.yml と同じ concurrency (main は commit ごとの独立 group) を足した
- CI: 公開する文面の検査 (`Public text` workflow、`scripts/public_text.sh`) を追加 ALICE-Law の `scripts/public_text_check.py` を `.github/public-text-pin` の revision で取得し、SHA-256 が一致した時だけ使って、HEAD の全 tracked file (path と本文) と送った commit (message・追加行・追加 path) を読む 何も比較できなければ失敗する preflight でも走る

### Fixed
- `AliceCache::new` などが大きい `capacity` や `num_shards` の分を先に確保し、`memory allocation failed` で process ごと abort していた 先に確保するのは shard あたり `PREALLOC_ENTRIES` 件までにして、あとは入れた分だけ伸ばす `num_shards` は新しい `MAX_SHARDS` (2^16) まで下げる
- `decompress`: `original_size` の分を先に確保していたので、大きい値で abort していた data の長さまでしか先に確保しない
- 容量 0 の cache で捨てた `put` を `inserts` に数えていた
- `with_config` / `with_config_and_seed`: shard の容量を切り上げていたので、満杯の cache が `capacity + num_shards - 1` 件まで持てた 容量の合計を `capacity` に揃える (余りは先頭の shard に 1 件ずつ) `capacity` が割り切れない時は生き残る key の集合が変わる
- `capacity` より多い shard を指定した時は、`capacity` に収まる最大の 2 の冪まで shard を減らす 容量 0 の shard を作らない 実際の数は新しい `AliceCache::num_shards` で読める
- 容量 0 の cache が 1 件保持していた `put` を捨て `get` は `None` を返す
- CI: `fuzz.yml` の `Run fuzz target` の `continue-on-error` を外し、crash で job を red にする artifact は残す `fuzz_get_put_roundtrip` は capacity 0 と shard より小さい capacity も試し、put 直後の get を確かめる
- hash の seed が OS の乱数だった (`ahash::RandomState::new()`) 同じ操作列でも実行ごとに key の shard 配置が変わり、どの key が追い出されずに残るか・hit が返す値が実行ごとに変わっていた 固定 seed の hash (`src/seed.rs`、乱数・時刻を読まず、入力を little-endian の byte 列として畳むので target に依らず同じ値) に置き換え、`AliceCache::new` / `with_config` は既定 seed (`DEFAULT_SEED`) を使う shard 内の lookup 表 (`hashbrown`) も同じ固定 seed にした 既定の構築でも追い出し結果は以前と変わる (実行間で固定になる)
- 同じ操作列を別 process で走らせて生き残った key 集合と hit の値が一致すること、結果の FNV-1a digest が全 target で定数と一致することを `tests/determinism.rs` で固定した

### Fixed
- shard 内の lookup 表が shard 選択と同じ hash 関数を使っていたため、1 shard の key の下位 bit が全部同じになり hashbrown の探索が偏って put が約 2.5 倍、get が約 2 倍遅くなっていた 表の関数を cache の seed から別に導出 (`SeededState::table_for`、`DEFAULT_SEED` でも cache と別の関数) し、結果 (生き残る key / hit の値 / digest) は変えずに戻した `tests/determinism.rs` の digest は不変 shard の key が表の下位 bit に散ることを cache の試験で固定した
- 固定の既定 seed は公開値なので、key を攻撃者が選べる場合は衝突する key を作れる (以前の乱数 seed ではできなかった) 信頼できない key を受ける呼び出し側は秘密の seed を `with_seed` で渡す (`with_seed` の rustdoc に記載)

### Changed
- CI: test job を `ubuntu-latest` と `ubuntu-24.04-arm` の matrix にした golden digest を別 CPU 構成でも固定する

### Added
- CI: 他の crate の `PREVIOUS_*_SEMANTICS_IDS` は一覧全体としてだけ使える (`contains` / `len` / `is_empty`、全体を回す iterator や for、引数として丸ごと渡す) とし、添字・slice のパターン・`.first` / `next` / `take` などを拒む `scripts/upstream_previous_ids_check.py` と試験を足した (ALICE-Edge と同じ中身の共有 file) 上流は major で一覧を空にする 走査した .rs が 0 件なら失敗 (ci.yml と preflight)
- `AliceCache::with_seed(capacity, seed)` / `AliceCache::with_config_and_seed(config, seed)` seed を明示でき、同じ seed と同じ操作列は常に同じ結果になる
- `SeededState` / `SeededHasher` / `DEFAULT_SEED` を公開

### Changed
- `ahash` 依存を外した (`std` feature の `ahash/std` `ahash/runtime-rng` も不要になった) `hashbrown` は既定の hasher を使わない構成 (`default-features = false`) にした

### Fixed
- `no_std` が 64-bit atomic の無い target (Cortex-M4 `thumbv7em-none-eabihf`) で `core::sync::atomic::AtomicU64` 不能だった → 統計 counter / oracle の `AtomicU64` を `portable-atomic` (fallback feature) に置換、CI の no_std job に thumbv7em build を追加 (strict-eval 検査 1、2026-09-17)

### Changed

- The optional `alice-crypto` / `alice-analytics` bridges are plain crates.io
  dependencies (`path = "../ALICE-*"` removed); CI no longer builds
  manifest-only sibling stubs, so `cargo audit` / `cargo deny` see the real
  dependency tree.

### Fixed
- **`no_std` が bare-metal で偽だった** — 非 optional の `parking_lot` (std 必須) と `ahash::RandomState::new()` (runtime RNG) により `aarch64-unknown-none` では `can't find crate for std` (host の `--no-default-features` は host std を暗黙 link して見かけ green) `parking_lot` を `std` feature 限定 optional に、`no_std` は `spin::Mutex` (`shard.rs` で cfg 切替) + `ahash` `compile-time-rng` `AtomicU64` 統計 counter のため 64-bit atomics を持つ target が前提 (32-bit MCU は対象外、lib doc に明記)

### Changed
- CI: clippy を `--all-targets` (benches / examples) に、`no_std` job (host rlib + bare-metal `aarch64-unknown-none` + clippy-driver wrapper)、`feature-powerset` (cargo-hack、std 固定 depth 2)、sibling stub を `alice-stubs` action に統一、rust-cache
- deps: `parking_lot` optional (`std`)、`spin` 0.9 追加 (`no_std` のみ)、`ahash` `default-features = false` + `compile-time-rng` (`std` で `std` / `runtime-rng` を有効化、std build の挙動は不変)

## [0.2.0] - 2026-02-23

### Added
- `cache` — `AliceCache` with 256 shards, slab allocation, sampled eviction, `CacheConfig`, `CacheStats`
- `shard` — Per-shard `parking_lot::Mutex`, dense `Vec<Entry>` storage, O(1) random sampling
- `oracle` — Lock-free `AtomicU8` frequency sketch for predictive prefetch
- `sketch` — Count-Min Sketch with halving decay for frequency estimation
- `jump_hash` — O(1) consistent hashing for distributed key routing (`jump_hash`, `jump_hash_bytes`, `jump_hash_u128`)
- `analytics_bridge` — (feature `analytics`) Cache hit/miss metrics and hot key tracking via ALICE-Analytics
- `crypto_bridge` — (feature `crypto`) Signed cache entries for tamper prevention via ALICE-Crypto
- `python` — (feature `pyo3`) Python bindings
- `no_std` support with `alloc` fallback
- 86 unit tests + 1 doc-test
- CI/CD via GitHub Actions (test, clippy, fmt, doc)
- `#[must_use]` on all public value-returning functions
- clippy pedantic: 0 warnings
