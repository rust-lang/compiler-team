---
tags: weekly, rustc
type: docs
note_id: ZzEsZsVBRSyJjFSS9yqNTg
---

# T-compiler Meeting Agenda 2026-11-12

## Announcements

- Rust 1.100.0 out today
  - "Announcing Rust 1.100.0" [blog.rust-lang.org#2001](https://github.com/cuviper/blog.rust-lang.org/blob/rust-1.100.0/content/Rust-1.100.0.md)
- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - "Support pseudo-probe based context sensitive sample profile from LLVM" [compiler-team#1048](https://github.com/rust-lang/compiler-team/issues/1048) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Support.20pseudo-probe.20based.20context.20sensi.E2.80.A6.20compiler-team.231048/with/638847965))

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - None at this time

- Old MCPs (not seconded, take a look)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 4 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 3 months ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: about 48 days ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: about 48 days ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: about 48 days ago)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086)) (last review activity: about 20 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [Stabilization of the `documentation` scope in `rustc` (rust#163896)](https://github.com/rust-lang/rust/issues/163896#issuecomment-6023029407)
    - @_**|116266** @_**|116107** @_**|343125**
    - no pending concerns
  - merge: [debugger: stabilize trim-paths unremap file loading (rust#163910)](https://github.com/rust-lang/rust/pull/163910#issuecomment-6046325374)
    - @_**|116266** @_**|116107** @_**|343125**
    - no pending concerns
  - merge: [Stabilize stack-protector (try 2) (rust#165704)](https://github.com/rust-lang/rust/pull/165704#issuecomment-6812165869)
    - @_**|116266** @_**|124288** @_**|125250** @_**|116107** @_**|119031** @_**|120989** @_**|116122** @_**|123856** @_**|370197** @_**|343125**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers" [rust#163315](https://github.com/rust-lang/rust/pull/163315)
  - "lexer: Update to Unicode 18" [rust#165289](https://github.com/rust-lang/rust/pull/165289)

- Accepted MCPs
  - "Add testing for lint machinery at runtime" [compiler-team#1004](https://github.com/rust-lang/compiler-team/issues/1004) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20testing.20for.20lint.20machinery.20at.20runtime.20compiler-team.231004/with/605447442))
  - "Add bootstrap tool to analyze compiler tests code coverage" [compiler-team#1047](https://github.com/rust-lang/compiler-team/issues/1047) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20code.20coverage.20tool.20compiler-team.231047/with/634241800))

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 5 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 2 months ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 4 months ago)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
- Finalized FCPs (disposition merge)
  - No new finished FCP (disposition merge) this time.

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- :beta: [1.101.0] "de-stabilize optimize(speed)" [rust#165592](https://github.com/rust-lang/rust/pull/165592)
  - Authored by RalfJung, still open, nominated for discussion
  - Note: for 1.101.0 so no rush, can we discuss if it's worth reverting
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23165592.3A.20beta-nominated/near/638354335), seems to be not widely used
  - Reverts parts of #157273 (the original stabilization PR)
  - For more context, see this [Zulip discussion](https://rust-lang.zulipchat.com/#narrow/channel/213817-t-lang/topic/status.20of.20.23.5Boptimize.5D.20attribute/near/622639026)
- No stable nominations for `T-compiler` this time.

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [0 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [0 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [71 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [51 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 0 P-high, 0 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [1 P-critical, 0 P-high, 3 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 39 P-high, 100 P-medium, 28 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- No `P-critical` issues for `T-compiler` this time.

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- No `P-high` beta regressions this time.

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- No unassigned `P-high` nightly regressions this time.

## Performance logs

> [2026-11-08 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

A quiet week performance-wise. The only notable change was a major regression in [#165335](https://github.com/rust-lang/rust/pull/165335), which might get reverted.

Triage done by **@Kobzol**.
Revision range: [4c46afa6..54d0b7ed](https://perf.rust-lang.org/?start=4c46afa63688fb473618f9b3553d70b0c15a88eb&end=54d0b7edad511e84181ad50ec8413ef10f93b367&absolute=false&stat=instructions%3Au)

**Summary**:

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   | 1.0%  |  [0.2%, 3.7%]  |  163  |
| Regressions (secondary)  | 1.2%  |  [0.0%, 4.6%]  |  159  |
|  Improvements (primary)  | -2.2% | [-3.9%, -0.3%] |   8   |
| Improvements (secondary) | -0.7% | [-1.6%, -0.2%] |  10   |
|      All  (primary)      | 0.8%  | [-3.9%, 3.7%]  |  171  |


6 Regressions, 5 Improvements, 3 Mixed; 6 of them in rollups
189 artifact comparisons made in total

#### Regressions

Avoid `Hash::hash` when stable-hashing Span [#165381](https://github.com/rust-lang/rust/pull/165381) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=cabb1ea4ced589dfee40c08aeffff3cac78af43b&end=2d20b42b883dcfc014f3c2c56081eeb6091c2179&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.3% | [0.2%, 0.4%] | 25    |
| Regressions (secondary)  | 0.3% | [0.2%, 0.4%] | 11    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.3% | [0.2%, 0.4%] | 25    |

- The compiler is hashing more things, but that is essentially a correctness fix.
- Marked as triaged.

Add `Forget` trait feature gate [#165376](https://github.com/rust-lang/rust/pull/165376) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2d20b42b883dcfc014f3c2c56081eeb6091c2179&end=2fa775b809086244dc27730daed4c5c9b7480cb9&stat=instructions:u)
Merged as part of rollup [#165464](https://github.com/rust-lang/rust/pull/165464)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.3% | [0.2%, 0.7%] | 11    |
| Regressions (secondary)  | 0.5% | [0.2%, 1.1%] | 5     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.3% | [0.2%, 0.7%] | 11    |

- Minor expected regressions in doc builds, caused by rustdoc emitting more docs.
- Marked as triaged.

Fancy paramenv accessors that communicate the access pattern better. [#163477](https://github.com/rust-lang/rust/pull/163477) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=70424d844bbe2c6dbc8f38dda80affd754a7cfe4&end=68cd6ad1c059b83e332ae5a8abf63bf3e5876c6a&stat=instructions:u)
Merged as part of rollup [#165493](https://github.com/rust-lang/rust/pull/165493)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.8% | [0.2%, 1.3%] | 17    |
| Regressions (secondary)  | -    | -            | 0     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.8% | [0.2%, 1.3%] | 17    |

- The minor perf. regression on diesel and nalgebra was expected. They were deemed acceptable, and the PR author said that they will keep working on improving perf. here, as this PR should unblock further improvements in this area.
- Marked as triaged.

Rollup of 6 pull requests [#165563](https://github.com/rust-lang/rust/pull/165563) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c980177d81d16f843a500905ac98c0cf3af1fd8d&end=c6ac6ea53f6c8234fd06ddf0b88d89fe8b46edf5&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.3% | [0.0%, 0.5%] | 11    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

- Noise.
- Already marked as triaged.

Fallible type ops [#165335](https://github.com/rust-lang/rust/pull/165335) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=4282da708a1110147b1152801c3118b875b7f1b6&end=818c63a69429b8b5b1b55da9a8722d56fcc52df9&stat=instructions:u)
Merged as part of rollup [#165579](https://github.com/rust-lang/rust/pull/165579)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 1.1% | [0.2%, 3.5%] | 108   |
| Regressions (secondary)  | 1.4% | [0.2%, 4.2%] | 124   |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 1.1% | [0.2%, 3.5%] | 108   |

- This was a major unexpected regression.
- The PR author was notified, we will either revert the PR or fix the regression.
- Not marking as triaged yet.

Rollup of 15 pull requests [#165579](https://github.com/rust-lang/rust/pull/165579) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=4282da708a1110147b1152801c3118b875b7f1b6&end=a267dc9278932a9a47afdd87033b6ab9c3c4c4f5&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 1.1% | [0.2%, 3.5%] | 110   |
| Regressions (secondary)  | 1.3% | [0.0%, 4.2%] | 144   |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 1.1% | [0.2%, 3.5%] | 110   |

- Most of the regressions were caused by [#165335](https://github.com/rust-lang/rust/pull/165335).
- Marked as triaged.

#### Mixed

create mir for direct-rhs consts [#165070](https://github.com/rust-lang/rust/pull/165070) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ae36fe22c7e590df40ffd53ac25fea35597c3f3d&end=e7363cb388ed03ca6e2cc90baf152bad78572faa&stat=instructions:u)
Merged as part of rollup [#165361](https://github.com/rust-lang/rust/pull/165361)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.0%  | [0.0%, 0.0%]   | 1     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.2%] | 3     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.2%] | 3     |

- Noise.
- Marked as triaged.

Rollup of 21 pull requests [#165375](https://github.com/rust-lang/rust/pull/165375) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1c3a6506966e21845b31de0b075d2527660db132&end=6a98084e4a21b04504c034dfc640e35e32ab9854&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.6%  | [0.6%, 0.6%]   | 1     |
| Improvements (primary)   | -3.5% | [-4.0%, -3.0%] | 4     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.2%] | 2     |
| All  (primary)                 | -3.5% | [-4.0%, -3.0%] | 4     |

- Very tiny non-significant regressions all over the board. We decided it's not worth investigating.
- Already marked as triaged.

Make inline attributes apply to the generated `poll` in async fn [#149245](https://github.com/rust-lang/rust/pull/149245) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=708c94ef093ecc42fb8851e17d8383d999727abc&end=8fc1145dbcf70365873d947ad84b18411653e94a&stat=instructions:u)
Merged as part of rollup [#165436](https://github.com/rust-lang/rust/pull/165436)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.4%  | [0.1%, 0.5%]   | 8     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-0.9%, -0.7%] | 4     |
| All  (primary)                 | -     | -              | 0     |

- Very minor regression on enum-stress and externs, not worth digging into that.
- Marked as triaged.


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- "de-stabilize optimize(speed)" [rust#165592](https://github.com/rust-lang/rust/pull/165592)
  - see backport discussion, given there's no rush, it can be discussed async

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "[STACKED] GCI: Imply outlives-bounds on free (generic) const items" [rust#143029](https://github.com/rust-lang/rust/pull/143029) (last review activity: 8 months ago)
  - Depends on [[https://github.com/rust-lang/rust/pull/164012][#164012]] first
- "Clean up code related to inferred outlives-clauses" [rust#164012](https://github.com/rust-lang/rust/pull/164012)
  - cc @**Boxy** or anyone from T-compiler
- "Fix check_expr_if to point to a more accurate location of the compilation error in some cases" [rust#147484](https://github.com/rust-lang/rust/pull/147484) (last review activity: 7 months ago)
  - (for T-types) cc @_**Jack Huey**
- "Use `horde`'s `SyncTable` for default query caches and `CtxtInterners`" [rust#153826](https://github.com/rust-lang/rust/pull/153826) (last review activity: 6 months ago)
  - This PR is proposing adding the `horde` crate to our dependencies, unsure about its status, [[https://rust-lang.zulipchat.com/#narrow/channel/187679-t-compiler.2Fparallel-rustc/topic/Using.20hashmap.20from.20.60horde.60.20crate/near/505538266][here]]

Next meetings' agenda draft: [hackmd link](https://hackmd.io/_YIoQ2IOQVK-v4UBN-g5Bg)
