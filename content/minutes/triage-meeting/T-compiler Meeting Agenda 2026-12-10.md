---
tags: weekly, rustc
type: docs
note_id: XM6foDToSoS8ycX9Ae_fSA
---

# T-compiler Meeting Agenda 2026-12-10

## Announcements

- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - No new proposals this time.

- Old MCPs (not seconded, take a look)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 4 months ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: 2 months ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: 2 months ago)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086)) (last review activity: about 48 days ago)
  - "Support pseudo-probe based context sensitive sample profile from LLVM" [compiler-team#1048](https://github.com/rust-lang/compiler-team/issues/1048) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Support.20pseudo-probe.20based.20context.20sensi.E2.80.A6.20compiler-team.231048/with/638847965)) (last review activity: about 13 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [Demote `i586-unknown-linux-{gnu,musl}` from tier 2 to tier 3 (compiler-team#1054)](https://github.com/rust-lang/compiler-team/issues/1054#issuecomment-7516944421)
    - @_**|116266** @**|124288** @**|125250** @**|116107** @**|116122** @**|370197**
    - no pending concerns
  - merge: [put guards' fake reads in the failure block and only put necessary fake reads in the success block (rust#163948)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6063423617)
    - concerns: [details-and-motivation (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801) [complexity (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801)
      - cc @**Jack Huey** does this [comment](https://github.com/rust-lang/rust/pull/163948#issuecomment-6191577236) (and the following one) resolve your concerns?
  - merge: [error when a command line flag lowers a `-F` forbid (rust#165669)](https://github.com/rust-lang/rust/pull/165669#issuecomment-6915001737)
    - @_**|116266** @**|125250** @**|119031** @**|370197** @**|259697** @**|343125**
    - no pending concerns
  - merge: [Stabilize stack-protector (try 2) (rust#165704)](https://github.com/rust-lang/rust/pull/165704#issuecomment-6812165869)
    - @_**|116266** @_**|124288** @_**|119031** @_**|343125**
    - no pending concerns
  - merge: [preserve alias-bound proof source when candidate merging is ambiguous (rust#166614)](https://github.com/rust-lang/rust/pull/166614#issuecomment-7478817443)
    - @_**|116266** @_**|124288** @_**|326176**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Promote powerpc64-unknown-linux-gnuelfv2 to tier 2 with host tools" [compiler-team#1049](https://github.com/rust-lang/compiler-team/issues/1049) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Promote.20powerpc64-unknown-linux-gnuelfv2.E2.80.A6.20compiler-team.231049/with/640134850))
    - concern: [upstream-support](https://github.com/rust-lang/compiler-team/issues/1049#issuecomment-7126053321)
  - "Tier 3 Alpha Linux with the GCC backend" [compiler-team#1052](https://github.com/rust-lang/compiler-team/issues/1052) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Tier.203.20Alpha.20Linux.20with.20the.20GCC.20backend.20compiler-team.231052/with/645324034))
  - "Remove code for debuginfo-gdb tests on Android" [compiler-team#1053](https://github.com/rust-lang/compiler-team/issues/1053) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Remove.20code.20for.20debuginfo-gdb.20tests.20on.20A.E2.80.A6.20compiler-team.231053/with/646930797))
  - "make repr_c_enums_larger_than_int deny-by-default and report-in-deps" [rust#166305](https://github.com/rust-lang/rust/pull/166305)
  - "Error when `#[export_name]` is used on invalid targets" [rust#166351](https://github.com/rust-lang/rust/pull/166351)

- Accepted MCPs
  - "Store C-compatible types in the target specification" [compiler-team#1050](https://github.com/rust-lang/compiler-team/issues/1050) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Store.20C-compatible.20types.20in.20the.20target.20s.E2.80.A6.20compiler-team.231050/with/641999643))
  - "Change the return type of `Ty::kind` from `&TyKind` to `TyKind`" [compiler-team#1051](https://github.com/rust-lang/compiler-team/issues/1051) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Change.20the.20return.20type.20of.20.60Ty.3A.3Akind.60.20fro.E2.80.A6.20compiler-team.231051/with/644032091))

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 6 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 3 months ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 5 months ago)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)

- Finalized FCPs (disposition merge)
  - [T-compiler && T-types] "Fix known alias liveness issues" [rust#161154](https://github.com/rust-lang/rust/pull/161154)
  - [T-compiler] "don't ignore ambiguity during MIR type check" [rust#164055](https://github.com/rust-lang/rust/pull/164055)
  - [T-compiler] "Use lld by default on loongarch64-unknown-linux-gnu on all channels" [rust#166499](https://github.com/rust-lang/rust/pull/166499)

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- No beta nominations for `T-compiler` this time.
- No stable nominations for `T-compiler` this time.

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [1 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [1 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [74 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [54 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 0 P-high, 1 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [1 P-critical, 1 P-high, 5 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 40 P-high, 100 P-medium, 27 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- "Cargo is not tested on `aarch64-apple` in CI" [rust#165241](https://github.com/rust-lang/rust/issues/165241)
  - As discussed in the past weeks, this is being handled by @_**Jieyou Xu** ([comment from last week triaging](https://rust-lang.zulipchat.com/#narrow/channel/238009-t-compiler.2Fmeetings/topic/.5Bweekly.5D.202026-12-03/near/645821835)), see f.e. [commit](https://github.com/jieyouxu/rust/commit/1ac3990d3fd96943d7446d959aaf3b192352806d)

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- No `P-high` beta regressions this time.

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- "Exponential compile time in next trait solver for mutually recursive types with auto-trait and outlives bounds" [rust#166853](https://github.com/rust-lang/rust/issues/166853)
  - Under T-types scrutiny

## Performance logs

> [2026-12-07 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

This week we changed our benchmarks to default to the next trait solver, which recently started its
final road to stabilization. This hid a few actual improvements, the largest one coming from
[#166972](https://github.com/rust-lang/rust/pull/166972).

Triage done by **@kobzol**.
Revision range: [b2238fc4..1a70eb84](https://perf.rust-lang.org/?start=b2238fc4e6a5d91a6199868df5c3b75694832bd6&end=1a70eb840fb8121ed6a80998b2c2d229a4db001a&absolute=false&stat=instructions%3Au)

**Summary**:

| (instructions:u)                   | mean   | range            | count |
|:----------------------------------:|:------:|:----------------:|:-----:|
| Regressions (primary)    | 9.5%   | [0.2%, 118.7%]   | 290   |
| Regressions (secondary)  | 6.7%   | [0.2%, 77.8%]    | 283   |
| Improvements (primary)   | -3.9%  | [-13.8%, -0.3%]  | 25    |
| Improvements (secondary) | -12.8% | [-80.6%, -0.1%]  | 47    |
| All  (primary)                 | 8.4%   | [-13.8%, 118.7%] | 315   |


4 Regressions, 10 Improvements, 18 Mixed; 2 of them in rollups
195 artifact comparisons made in total

#### Regressions

Raw handle macros for field projection experiments [#164627](https://github.com/rust-lang/rust/pull/164627) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=16311efcb3bef9ac628e6ad905ac532536391e26&end=01b18cb9f791ebf6a62ef3a0b7a74fb1df1ab479&stat=instructions:u)
Merged as part of rollup [#166868](https://github.com/rust-lang/rust/pull/166868)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.2% | [0.1%, 0.3%] | 10    |
| Regressions (secondary)  | 0.2% | [0.1%, 0.3%] | 6     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.2% | [0.1%, 0.3%] | 10    |

- Tiny doc-only regression, likely from more stuff to be documented in the standard library. I don't think it's needed to do anything about that.
- Marked as triaged.

Prepare for splitting LTO into a new codegen backend [#166821](https://github.com/rust-lang/rust/pull/166821) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=16311efcb3bef9ac628e6ad905ac532536391e26&end=e9fcb3a1388979ac688466dd25d98dc1c4a7ec67&stat=instructions:u)
Merged as part of rollup [#166868](https://github.com/rust-lang/rust/pull/166868)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 1.4% | [1.4%, 1.4%] | 1     |
| Regressions (secondary)  | -    | -            | 0     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 1.4% | [1.4%, 1.4%] | 1     |

- One regression on a no-op check build of `unicode-normalization`, maybe some codegen perturbation due to the refactoring. No big deal.
- Marked as triaged.

Parallelize AST -> HIR lowering [#163495](https://github.com/rust-lang/rust/pull/163495) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=064405c5f7fbc7d41aa30b45da1e45a85777bd58&end=a8e6cff860164451493592a5cd65861d84a47218&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 1.2%  | [0.0%, 9.3%]   | 50    |
| Regressions (secondary)  | 1.4%  | [0.0%, 7.2%]   | 161   |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.2%] | 1     |
| All  (primary)                 | 1.2%  | [0.0%, 9.3%]   | 50    |

- Unexpectedly large regression on instruction counts and also wall-time on Aarch64.
- Reverted in [#166977](https://github.com/rust-lang/rust/pull/166977).
- Marked as triaged.

bump libffi and cc [#166574](https://github.com/rust-lang/rust/pull/166574) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d25cb07212941b71917f49611ea55e2472ac2f40&end=2e58491e1b7ae529b8c9719bdad9bfac2b7f8d6f&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 1.1% | [0.4%, 3.8%] | 360   |
| Regressions (secondary)  | 1.3% | [0.1%, 6.0%] | 348   |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 1.1% | [0.4%, 3.8%] | 360   |

- The cc dependency upgrade broke PGO for the jemalloc memory allocator that we use in rustc.
- This is being reverted in [#167182](https://github.com/rust-lang/rust/pull/167182).
- Marked as triaged.

#### Improvements

- Few perf tweaks and cleanups in simplify_cfg [#166720](https://github.com/rust-lang/rust/pull/166720) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=75a3786afbc93bbddf2c0259033b63957b45ace1&end=23f4342fa4857e91a7df5cfc4749385eb244b9ed&stat=instructions:u)
Merged as part of rollup [#166833](https://github.com/rust-lang/rust/pull/166833)
- perf: remove cache in `Marker` [#166610](https://github.com/rust-lang/rust/pull/166610) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=16311efcb3bef9ac628e6ad905ac532536391e26&end=210023bd94a02e45b6dbda86b22796d9ea5932ca&stat=instructions:u)
Merged as part of rollup [#166868](https://github.com/rust-lang/rust/pull/166868)
- Fast-path integral formatting without padding or prefixes [#166692](https://github.com/rust-lang/rust/pull/166692) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=16311efcb3bef9ac628e6ad905ac532536391e26&end=1f3e44a9c5243116fbf67902c3001019b6eb9d78&stat=instructions:u)
Merged as part of rollup [#166868](https://github.com/rust-lang/rust/pull/166868)
- Hash parent in `SyntaxContext` [#166636](https://github.com/rust-lang/rust/pull/166636) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=852931e6d0b2fc1b2f3f353f1f004b77cc02409f&end=82fc18122e80aeba09c437f77928b43910fd148c&stat=instructions:u)
- Tweak `inlined_bump_with` [#166903](https://github.com/rust-lang/rust/pull/166903) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=701bd4f5996f63654abb452e6c2886580d2c552e&end=19d9a3ed5b7174dc0e10beb1462c4c7f179f29ac&stat=instructions:u)
Merged as part of rollup [#166924](https://github.com/rust-lang/rust/pull/166924)
- `RerunCondition` cleanup [#166691](https://github.com/rust-lang/rust/pull/166691) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5989b83b125120725b75332ca63d15fe93c912dd&end=720fc04319222b6b37f5a62ae863d83d8303eeec&stat=instructions:u)
Merged as part of rollup [#167019](https://github.com/rust-lang/rust/pull/167019)
- Make `allow_self_ty`'s argument lazy [#166904](https://github.com/rust-lang/rust/pull/166904) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5989b83b125120725b75332ca63d15fe93c912dd&end=7cb5f25b6d8e60f10b3f32cde49d068046e6f47b&stat=instructions:u)
Merged as part of rollup [#167019](https://github.com/rust-lang/rust/pull/167019)
- Optimize `fold_list`/`try_fold_list` [#166972](https://github.com/rust-lang/rust/pull/166972) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5989b83b125120725b75332ca63d15fe93c912dd&end=11dc08c6070e09c26a6b4f47a36aff25ab7c2de1&stat=instructions:u)
Merged as part of rollup [#167019](https://github.com/rust-lang/rust/pull/167019)
- hir_analysis: Avoid dummy spans when checking method receivers [#166708](https://github.com/rust-lang/rust/pull/166708) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=61893d56367670287cae0462cb6618d050a27b2f&end=f9fe0b4ed4457dee466fec1b50f7d29bfb28a20c&stat=instructions:u)
Merged as part of rollup [#167078](https://github.com/rust-lang/rust/pull/167078)
- Remove the SVH from the working directory name. [#167025](https://github.com/rust-lang/rust/pull/167025) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=61893d56367670287cae0462cb6618d050a27b2f&end=4c827d9a32c8809a23c06703e1a8f64898a1cf25&stat=instructions:u)
Merged as part of rollup [#167078](https://github.com/rust-lang/rust/pull/167078)

#### Mixed

Rollup of 8 pull requests [#166786](https://github.com/rust-lang/rust/pull/166786) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b2238fc4e6a5d91a6199868df5c3b75694832bd6&end=75a3786afbc93bbddf2c0259033b63957b45ace1&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.3%  | [0.1%, 0.5%]   | 11    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.0%] | 2     |
| All  (primary)                 | -     | -              | 0     |

- Noise.
- Already marked as triaged.

Use `rustc_parse::Parser` for building `mbe::TokenStream` [#164829](https://github.com/rust-lang/rust/pull/164829) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=75a3786afbc93bbddf2c0259033b63957b45ace1&end=eafe302571e4788490383864005c7f2c4932a451&stat=instructions:u)
Merged as part of rollup [#166833](https://github.com/rust-lang/rust/pull/166833)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.3%]   | 7     |
| Regressions (secondary)  | 0.3%  | [0.2%, 0.4%]   | 11    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.4% | [-0.5%, -0.4%] | 6     |
| All  (primary)                 | 0.2%  | [0.1%, 0.3%]   | 7     |

- An expected tiny perf. regression in the parser that matches the pre-merge run. It was deemed worth it, due to the code simplification that this PR does.
- Marked as triaged.

VFE: set `!type` for vtables in constants [#166164](https://github.com/rust-lang/rust/pull/166164) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=75a3786afbc93bbddf2c0259033b63957b45ace1&end=ce67618740ea5b402e45ee19b4802775bc1c150f&stat=instructions:u)
Merged as part of rollup [#166833](https://github.com/rust-lang/rust/pull/166833)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.5%  | [0.4%, 0.7%]   | 5     |
| Regressions (secondary)  | 0.6%  | [0.5%, 0.7%]   | 2     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.4% | [-0.4%, -0.4%] | 6     |
| All  (primary)                 | 0.5%  | [0.4%, 0.7%]   | 5     |

- One regression on ripgrep, likely because of increased size of vtables.
- Discussion is ongoing on whether we can avoid that.
- Marked as triaged.

do not lint `non_camel_case_types`, `unused_parens`, `unused_braces` and `unused_qualifications` on items from external macros [#166682](https://github.com/rust-lang/rust/pull/166682) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=75a3786afbc93bbddf2c0259033b63957b45ace1&end=978e56d352ddaecf68ffa9aa1c33175349616015&stat=instructions:u)
Merged as part of rollup [#166833](https://github.com/rust-lang/rust/pull/166833)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.1%  | [0.0%, 0.1%]   | 4     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -0.3% | [-0.3%, -0.2%] | 2     |
| Improvements (secondary) | -0.4% | [-0.4%, -0.4%] | 6     |
| All  (primary)                 | -0.0% | [-0.3%, 0.1%]  | 6     |

- Very tiny significant regression on typenum, but otherwise it's a wash.
- Marked as triaged.

Expose the lower bound of multibyte characters [#166694](https://github.com/rust-lang/rust/pull/166694) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1f67e1b895f5b70a9fd5ac2289a376b939179a6c&end=742212e6473f3ee91db58f27dbd4781d2571db6a&stat=instructions:u)
Merged as part of rollup [#166884](https://github.com/rust-lang/rust/pull/166884)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.3%  | [0.3%, 0.3%]   | 2     |
| Regressions (secondary)  | 0.3%  | [0.2%, 0.5%]   | 4     |
| Improvements (primary)   | -0.1% | [-0.2%, -0.1%] | 9     |
| Improvements (secondary) | -0.2% | [-0.6%, -0.1%] | 22    |
| All  (primary)                 | -0.1% | [-0.2%, 0.3%]  | 11    |

- More improvements than regressions, which are also likely partially noise.
- Already marked as triaged.

Adapt NVPTX target-feature handling for LLVM 22 and 23 [#157868](https://github.com/rust-lang/rust/pull/157868) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1f67e1b895f5b70a9fd5ac2289a376b939179a6c&end=4dfdaf35b05e0ff1f251984fa280c73d149c1cf9&stat=instructions:u)
Merged as part of rollup [#166884](https://github.com/rust-lang/rust/pull/166884)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.3%  | [0.2%, 0.5%]   | 4     |
| Improvements (primary)   | -0.5% | [-1.6%, -0.2%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.5% | [-1.6%, -0.2%] | 5     |

- Noise.
- Marked as triaged.

Don't emit diagnostics during pre-expansion lint attribute parsing [#164898](https://github.com/rust-lang/rust/pull/164898) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=701bd4f5996f63654abb452e6c2886580d2c552e&end=9b01a9146c271a2b95621de04734d7d3db52031d&stat=instructions:u)
Merged as part of rollup [#166924](https://github.com/rust-lang/rust/pull/166924)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 1.6%  | [1.6%, 1.6%]   | 1     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 2     |
| Improvements (primary)   | -0.4% | [-0.4%, -0.4%] | 1     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | 0.6%  | [-0.4%, 1.6%]  | 2     |

- Some of the regressions are likely noise.
- This was a correctness fix.
- Already marked as triaged.

Add `Wrap` MIR projection [#166666](https://github.com/rust-lang/rust/pull/166666) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=701bd4f5996f63654abb452e6c2886580d2c552e&end=e26d50c7acb3c6663b6da70ece0c5d9149bdd6ba&stat=instructions:u)
Merged as part of rollup [#166924](https://github.com/rust-lang/rust/pull/166924)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.3%]   | 4     |
| Improvements (primary)   | -0.3% | [-0.4%, -0.3%] | 2     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.3% | [-0.4%, -0.3%] | 2     |

- Noise.
- Marked as triaged.

report unresolved dyn associated const evaluation during CTFE [#164840](https://github.com/rust-lang/rust/pull/164840) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=701bd4f5996f63654abb452e6c2886580d2c552e&end=df6444cfa7167ed3fe942b24b17838bda4cf8905&stat=instructions:u)
Merged as part of rollup [#166924](https://github.com/rust-lang/rust/pull/166924)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.5%  | [0.3%, 0.5%]   | 7     |
| Improvements (primary)   | -0.3% | [-0.4%, -0.3%] | 2     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.3% | [-0.4%, -0.3%] | 2     |

- Some attempts were made to address this, though seemingly without success so far. But I think that this received enough eyeballs for the magnitude of the regression, which is relatively small.
- Marked as triaged.

Add tests to check Error and Warn on Where Predicates [#166735](https://github.com/rust-lang/rust/pull/166735) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=701bd4f5996f63654abb452e6c2886580d2c552e&end=153945e27101348ded533c84e957dfae9e381727&stat=instructions:u)
Merged as part of rollup [#166924](https://github.com/rust-lang/rust/pull/166924)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.3%  | [0.3%, 0.4%]   | 7     |
| Improvements (primary)   | -0.3% | [-0.3%, -0.3%] | 1     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.3% | [-0.3%, -0.3%] | 1     |

- The ctfe-stress regression is shared with https://github.com/rust-lang/rust/pull/164840 from the same rollup. That looks like it might be noise, after all.
- Marked as triaged.

Bump rustc-perf + update cargo benchmark for PGO [#166885](https://github.com/rust-lang/rust/pull/166885) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5989b83b125120725b75332ca63d15fe93c912dd&end=80fd91df9a333cea150eaddf16a00c7a0c92a115&stat=instructions:u)
Merged as part of rollup [#167019](https://github.com/rust-lang/rust/pull/167019)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.3%  | [0.1%, 1.0%]   | 12    |
| Regressions (secondary)  | 0.5%  | [0.1%, 1.5%]   | 44    |
| Improvements (primary)   | -0.2% | [-0.3%, -0.1%] | 25    |
| Improvements (secondary) | -0.4% | [-1.2%, -0.1%] | 26    |
| All  (primary)                 | -0.0% | [-0.3%, 1.0%]  | 37    |

- This PR changed the PGO training set (the cargo benchmark was updated to a newer version), so perturbations are expected.
- Marked as triaged.

optimize `Layout::repeat_packed` [#166896](https://github.com/rust-lang/rust/pull/166896) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5989b83b125120725b75332ca63d15fe93c912dd&end=932511e31a2cb1df278f9cd6de5e2407936d3f35&stat=instructions:u)
Merged as part of rollup [#167019](https://github.com/rust-lang/rust/pull/167019)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 9.6%  | [9.6%, 9.7%]   | 2     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -0.4% | [-0.9%, -0.1%] | 12    |
| Improvements (secondary) | -0.8% | [-0.8%, -0.8%] | 1     |
| All  (primary)                 | 1.0%  | [-0.9%, 9.7%]  | 14    |

- It seems that the incremental regression on Cargo is caused by a CGU perturbation.
- More investigation is needed.
- Marked as triaged.

Revert AST -> HIR lowering parallelization [#166977](https://github.com/rust-lang/rust/pull/166977) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5989b83b125120725b75332ca63d15fe93c912dd&end=6d04a2f9f4fdb195e407f93123d2a81d2dc8b5a5&stat=instructions:u)
Merged as part of rollup [#167019](https://github.com/rust-lang/rust/pull/167019)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 1     |
| Improvements (primary)   | -1.4% | [-8.5%, -0.1%] | 38    |
| Improvements (secondary) | -1.5% | [-6.8%, -0.0%] | 142   |
| All  (primary)                 | -1.4% | [-8.5%, -0.1%] | 38    |

- Revert of a previous perf. regression.
- Marked as triaged.

Rollup of 12 pull requests [#167021](https://github.com/rust-lang/rust/pull/167021) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=a71b84363edffff53dd4b391fbb98951c823e7e4&end=131d621014c34153296887977701462d25f397de&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.3%  | [0.3%, 0.3%]   | 1     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -1.9% | [-4.5%, -0.2%] | 5     |
| Improvements (secondary) | -0.4% | [-0.5%, -0.4%] | 6     |
| All  (primary)                 | -1.6% | [-4.5%, 0.3%]  | 6     |

- More improvements than regressions.
- Marked as triaged.

Check for no bound vars earlier to skip some work to anonymize [#166934](https://github.com/rust-lang/rust/pull/166934) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2e5c9b0d84912b8b6f1cbb97236b572dea358b4b&end=b4f6f7c7da3408379633e0cf14093bd533ddb021&stat=instructions:u)
Merged as part of rollup [#167089](https://github.com/rust-lang/rust/pull/167089)

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | 22.4% | [0.3%, 115.3%]  | 77    |
| Regressions (secondary)  | 7.2%  | [1.0%, 18.5%]   | 15    |
| Improvements (primary)   | -5.1% | [-5.9%, -4.2%]  | 4     |
| Improvements (secondary) | -5.1% | [-5.9%, -4.2%]  | 2     |
| All  (primary)                 | 21.0% | [-5.9%, 115.3%] | 81    |

- This PR got caught up in the rustc-perf benchmark upgrade to the next trait solver.
- The pre-merge run was a slight improvement.
- Already marked as triaged.

Shrink `collect_and_apply` [#167027](https://github.com/rust-lang/rust/pull/167027) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2e5c9b0d84912b8b6f1cbb97236b572dea358b4b&end=b000a8052fc4a4ebd5cd4f344864d44c114327ff&stat=instructions:u)
Merged as part of rollup [#167089](https://github.com/rust-lang/rust/pull/167089)

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | 22.5% | [0.4%, 115.7%]  | 77    |
| Regressions (secondary)  | 6.8%  | [0.2%, 18.5%]   | 16    |
| Improvements (primary)   | -4.9% | [-5.7%, -4.1%]  | 4     |
| Improvements (secondary) | -4.9% | [-5.7%, -4.1%]  | 2     |
| All  (primary)                 | 21.2% | [-5.7%, 115.7%] | 81    |

- This PR got caught up in the rustc-perf benchmark upgrade to the next trait solver.
- The pre-merge run was a slight improvement.
- Marked as triaged.

Use hand-written clones for some CTFE types [#167031](https://github.com/rust-lang/rust/pull/167031) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2e5c9b0d84912b8b6f1cbb97236b572dea358b4b&end=a689de3848ef447008a5e51ede16ab73702a1671&stat=instructions:u)
Merged as part of rollup [#167089](https://github.com/rust-lang/rust/pull/167089)

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | 22.5% | [0.3%, 115.3%]  | 77    |
| Regressions (secondary)  | 6.8%  | [0.2%, 18.5%]   | 16    |
| Improvements (primary)   | -4.9% | [-5.7%, -4.1%]  | 4     |
| Improvements (secondary) | -4.0% | [-5.7%, -3.6%]  | 8     |
| All  (primary)                 | 21.1% | [-5.7%, 115.3%] | 81    |

- This PR got caught up in the rustc-perf benchmark upgrade to the next trait solver.
- The pre-merge run was a slight improvement.
- Marked as triaged.

Fix swapped MaybeUninit links in 1.95.0 release notes [#167069](https://github.com/rust-lang/rust/pull/167069) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=522d96a5707c154b15960db186c03b84a52b4efb&end=116554259e0d1ff51b9ba2f2cd8699c147bac59f&stat=instructions:u)

| (instructions:u)                   | mean   | range            | count |
|:----------------------------------:|:------:|:----------------:|:-----:|
| Regressions (primary)    | 9.4%   | [0.3%, 115.8%]   | 291   |
| Regressions (secondary)  | 7.6%   | [0.0%, 75.4%]    | 211   |
| Improvements (primary)   | -4.7%  | [-14.4%, -0.4%]  | 38    |
| Improvements (secondary) | -13.1% | [-80.4%, -0.3%]  | 48    |
| All  (primary)                 | 7.8%   | [-14.4%, 115.8%] | 329   |

- This PR got caught up in the rustc-perf benchmark upgrade to the next trait solver.
- Otherwise, the PR should have no perf. effect, as it only fixes release notes.
- Already marked as triaged.


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- None

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

## Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "Add BTF relocation builtins" [rust#161107](https://github.com/rust-lang/rust/pull/161107) (last review activity: 3 months ago)
  - Unsure about the status, there pings all around. Perhaps cc @**RalfJ** @**bjorn3** for T-compiler
- "MC/DC Coverage re-introduction (1/3): THIR data gathering" [rust#161222](https://github.com/rust-lang/rust/pull/161222) (last review activity: 3 months ago)
- "MC/DC Coverage re-introduction (2/3): MIR instrumentation" [rust#161223](https://github.com/rust-lang/rust/pull/161223) (last review activity: 3 months ago)
- "MC/DC Coverage re-introduction (3/3): Codegen" [rust#161224](https://github.com/rust-lang/rust/pull/161224) (last review activity: 3 months ago)
  - This series of patches belongs to goals#638, so cc @**davidtwco** (as goal owner)

Next meeting's agenda draft: [hackmd link](https://hackmd.io/RCcDtYQFS4SFmPjDrudGRQ)

Note: next triage meeting is probably the last of the year. Next dates would be:
- <time:2026-12-24T16:00:00+01:00>
- <time:2026-12-31T16:00:00+01:00>
