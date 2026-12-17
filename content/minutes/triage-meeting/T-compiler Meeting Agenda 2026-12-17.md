---
tags: weekly, rustc
type: docs
note_id: RCcDtYQFS4SFmPjDrudGRQ
---

# T-compiler Meeting Agenda 2026-12-17

## Announcements

- rustc 1.101.0 is scheduled for next week ([draft release notes PR](https://github.com/rust-lang/rust/issues/167162))
- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - No new proposals this time.

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - None at this time

- Old MCPs (not seconded, take a look)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 4 months ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: 2 months ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: 2 months ago)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086)) (last review activity: about 55 days ago)
  - "Support pseudo-probe based context sensitive sample profile from LLVM" [compiler-team#1048](https://github.com/rust-lang/compiler-team/issues/1048) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Support.20pseudo-probe.20based.20context.20sensi.E2.80.A6.20compiler-team.231048/with/638847965)) (last review activity: about 20 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [put guards' fake reads in the failure block and only put necessary fake reads in the success block (rust#163948)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6063423617)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - concerns: [details-and-motivation (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801) [complexity (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801)
  - merge: [warn when a command line flag lowers a `-F` forbid (rust#165669)](https://github.com/rust-lang/rust/pull/165669#issuecomment-6915001737)
    - @_**|116266** @_**|125250** @_**|259697** @_**|343125**
    - concerns: [why-hard-error-vs-fcw (by jieyouxu)](https://github.com/rust-lang/rust/pull/165669#issuecomment-7694152634)
  - merge: [Stabilize stack-protector (try 2) (rust#165704)](https://github.com/rust-lang/rust/pull/165704#issuecomment-6812165869)
    - @_**|116266** @_**|124288** @_**|119031** @_**|343125**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Promote powerpc64-unknown-linux-gnuelfv2 to tier 2 with host tools" [compiler-team#1049](https://github.com/rust-lang/compiler-team/issues/1049) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Promote.20powerpc64-unknown-linux-gnuelfv2.E2.80.A6.20compiler-team.231049/with/640134850))
    - concern: [upstream-support](https://github.com/rust-lang/compiler-team/issues/1049#issuecomment-7126053321)
  - "Tier 3 Alpha Linux with the GCC backend" [compiler-team#1052](https://github.com/rust-lang/compiler-team/issues/1052) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Tier.203.20Alpha.20Linux.20with.20the.20GCC.20backend.20compiler-team.231052/with/645324034))
  - "Demote `i586-unknown-linux-{gnu,musl}` from tier 2 to tier 3" [compiler-team#1054](https://github.com/rust-lang/compiler-team/issues/1054) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Demote.20.60i586-unknown-linux-.7Bgnu.2Cmusl.7D.60.20f.E2.80.A6.20compiler-team.231054/with/648118231))
  - "Add `-Zunstable-target-features` and require it to pass unstable features in `-Ctarget-feature`" [compiler-team#1055](https://github.com/rust-lang/compiler-team/issues/1055) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60-Zunstable-target-features.60.20and.20req.E2.80.A6.20compiler-team.231055/with/648986802))
  - "AST constructors" [compiler-team#1056](https://github.com/rust-lang/compiler-team/issues/1056) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/AST.20constructors.20compiler-team.231056/with/649059359))
  - "Remove extra pointer indirection from `#[linkage]` extern static" [compiler-team#1057](https://github.com/rust-lang/compiler-team/issues/1057) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Remove.20extra.20pointer.20indirection.20from.20.60.23.E2.80.A6.20compiler-team.231057/with/649256812))
  - "Compilation mode that collects everything from the executable crate" [compiler-team#1058](https://github.com/rust-lang/compiler-team/issues/1058) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Compilation.20mode.20that.20collects.20everythin.E2.80.A6.20compiler-team.231058/with/650125146))
  - "Add `-Z daemon` to keep rustc running as a daemon for incremental" [compiler-team#1059](https://github.com/rust-lang/compiler-team/issues/1059) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60-Z.20daemon.60.20to.20keep.20rustc.20running.20as.E2.80.A6.20compiler-team.231059/with/650268229))
  - "Register wf obligation for closure's return type" [rust#163365](https://github.com/rust-lang/rust/pull/163365)
  - "preserve alias-bound proof source when candidate merging is ambiguous" [rust#166614](https://github.com/rust-lang/rust/pull/166614)

- Accepted MCPs
  - "Remove code for debuginfo-gdb tests on Android" [compiler-team#1053](https://github.com/rust-lang/compiler-team/issues/1053) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Remove.20code.20for.20debuginfo-gdb.20tests.20on.20A.E2.80.A6.20compiler-team.231053/with/646930797))

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 6 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 4 months ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 5 months ago)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)

- Finalized FCPs (disposition merge)
  - None this week

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- No beta nominations for `T-compiler` this time.
- No stable nominations for `T-compiler` this time.

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [0 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [0 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [72 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [52 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [0 P-critical, 1 P-high, 1 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [0 P-critical, 1 P-high, 5 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 40 P-high, 100 P-medium, 27 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- No `P-critical` issues for `T-compiler` this time.

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- No `P-high` beta regressions this time.

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- "Exponential compile time in next trait solver for mutually recursive types with auto-trait and outlives bounds" [rust#166853](https://github.com/rust-lang/rust/issues/166853)
  - (this is under scrutiny of T-types)

## Performance logs

> [2026-12-13 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

Excellent week for performance, with a few significant improvements that led
to average 3.7% less instructions across primary benchmarks.

Triage done by **@simulacrum**.
Revision range: [1a70eb84..5ec8cf47](https://perf.rust-lang.org/?start=1a70eb840fb8121ed6a80998b2c2d229a4db001a&end=5ec8cf47b045e3edffe3b65a1df6f3271c15833f&absolute=false&stat=instructions%3Au)

**Summary**:

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | -     | -               | 0     |
| Regressions (secondary)  | 2.1%  | [0.2%, 4.7%]    | 18    |
| Improvements (primary)   | -3.7% | [-39.1%, -0.6%] | 363   |
| Improvements (secondary) | -2.7% | [-60.2%, -0.3%] | 339   |
| All  (primary)                 | -3.7% | [-39.1%, -0.6%] | 363   |

3 Regressions, 9 Improvements, 7 Mixed; 3 of them in rollups
188 artifact comparisons made in total

#### Regressions

Check privacy in anon const bodies [#166791](https://github.com/rust-lang/rust/pull/166791) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c5666883577aca387487224ae999a2e961991f92&end=c73f16f3ec7ef5edfb29b3e4665244a0d7dfd8cd&stat=instructions:u)
Merged as part of rollup [#167208](https://github.com/rust-lang/rust/pull/167208)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.4% | [0.2%, 0.7%] | 13    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

Correctness fix, regressions are probably expected (though may also be below noise floor).

Improve 'configured out' diagnostic for multiple features [#167223](https://github.com/rust-lang/rust/pull/167223) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=90857fcbb78b400353b5804aa3758692264f6ee0&end=3bad70959c156226d23a1ef67e29d07b3bea4396&stat=instructions:u)
Merged as part of rollup [#167328](https://github.com/rust-lang/rust/pull/167328)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.4% | [0.3%, 0.5%] | 6     |
| Regressions (secondary)  | -    | -            | 0     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.4% | [0.3%, 0.5%] | 6     |

Real regression, but limited to just `libc`. No further investigation seems warranted.

Skip ignorable places when gathering Reborrow loans [#166070](https://github.com/rust-lang/rust/pull/166070) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d2275e7480429d9e9bd2dbd473f3125dde062397&end=dc61092e6355ba87a9beba2b868efde69a068993&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.3% | [0.0%, 0.5%] | 11    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

Correctness fix (for an ICE), only affects a single secondary benchmark
(include-blob). No further investigation seems warranted.

#### Improvements

- Revert "bump libffi and cc" [#167182](https://github.com/rust-lang/rust/pull/167182) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=aa6a620bbccda622499d61b23d87f085a0e5e02d&end=4a1d50b38dffd04743006036a265ba33af35d9cf&stat=instructions:u)
Merged as part of rollup [#167183](https://github.com/rust-lang/rust/pull/167183)
- Optimize `PathKind::extend` [#166964](https://github.com/rust-lang/rust/pull/166964) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c5666883577aca387487224ae999a2e961991f92&end=a1bf223469e81c102e00786c714ccd1362550561&stat=instructions:u)
Merged as part of rollup [#167208](https://github.com/rust-lang/rust/pull/167208)
- perf: inline hottest bits of `InferCtxt::shallow_resolve` [#167007](https://github.com/rust-lang/rust/pull/167007) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=055518956057ce3e0fe0e7f12daa71870220bd09&end=e8852e0ace4e6b5605b942195e6369f1a1c52963&stat=instructions:u)
- liveness: skip places with no dead accesses [#167313](https://github.com/rust-lang/rust/pull/167313) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=90857fcbb78b400353b5804aa3758692264f6ee0&end=ca6ce184c5a497b595f8b91a03a743d047d1c64e&stat=instructions:u)
Merged as part of rollup [#167328](https://github.com/rust-lang/rust/pull/167328)
- Avoid repeated traversal of var debug info in SingleUseConsts [#166299](https://github.com/rust-lang/rust/pull/166299) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=4d56d8a174171b8c8cdb218d8c633e3aa280b647&end=d9cf5140e242b79ffc4b02578b8a5d5be3a5a05e&stat=instructions:u)
Merged as part of rollup [#167364](https://github.com/rust-lang/rust/pull/167364)
- Rollup of 5 pull requests [#167378](https://github.com/rust-lang/rust/pull/167378) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=7ac8cbef10cb7a7b5871cf705540c4a260ec146b&end=e25a27c333ec51e8c440bb867f8f2995dcca69c3&stat=instructions:u)
- Skip creating WF obligations for trivially well-formed terms [#166978](https://github.com/rust-lang/rust/pull/166978) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=0b31cedb1872f972aeeb3189ed6e7d86e7b9bd25&end=1f71de638ef142f096cb2b0dd0406137bbc6eb9e&stat=instructions:u)
Merged as part of rollup [#167414](https://github.com/rust-lang/rust/pull/167414)
- Identify trivial consts without building MIR [#165112](https://github.com/rust-lang/rust/pull/165112) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2b6cb933956dc8f4dc23477ccff2246d0b11faf7&end=b7c4ffa337b8e920ed8603cf1a4d65331a834cb4&stat=instructions:u)
Merged as part of rollup [#167448](https://github.com/rust-lang/rust/pull/167448)
- liveness: skip analysis when no places are tracked [#167470](https://github.com/rust-lang/rust/pull/167470) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=dc61092e6355ba87a9beba2b868efde69a068993&end=5ec8cf47b045e3edffe3b65a1df6f3271c15833f&stat=instructions:u)

#### Mixed

Bump the rustc-perf submodule [#167140](https://github.com/rust-lang/rust/pull/167140) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=aa6a620bbccda622499d61b23d87f085a0e5e02d&end=c7597a635de5230abad7734a7366a0b676a99dc4&stat=instructions:u)
Merged as part of rollup [#167183](https://github.com/rust-lang/rust/pull/167183)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.4%  | [0.2%, 0.5%]   | 12    |
| Regressions (secondary)  | 2.0%  | [0.2%, 7.3%]   | 70    |
| Improvements (primary)   | -0.8% | [-2.9%, -0.2%] | 103   |
| Improvements (secondary) | -0.9% | [-3.4%, -0.2%] | 30    |
| All  (primary)                 | -0.6% | [-2.9%, 0.5%]  | 115   |

Expected mixed results from a bump in benchmarks (and PGO training).

remove unreferenced locals in mir_promoted [#166550](https://github.com/rust-lang/rust/pull/166550) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=4eff78e21974ae5164ad1c4b2c80563804dc4771&end=80c6bc6705312c9541a064018573bb030c8f1234&stat=instructions:u)
Merged as part of rollup [#167258](https://github.com/rust-lang/rust/pull/167258)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.4%  | [0.3%, 0.5%]   | 7     |
| Regressions (secondary)  | 0.5%  | [0.5%, 0.5%]   | 2     |
| Improvements (primary)   | -1.6% | [-3.1%, -0.2%] | 17    |
| Improvements (secondary) | -4.7% | [-7.6%, -1.1%] | 10    |
| All  (primary)                 | -1.0% | [-3.1%, 0.5%]  | 24    |

Similar results were [known](https://github.com/rust-lang/rust/pull/166550#issuecomment-7280873305)
prior to merging, but no analysis appears to have been performed. It looks like
this might be a correctness fix from the cited comment in the PR description.

Holding off on marking as triaged, and left a comment asking for clarification
on intent.

MIR move elimination [1/6]: MIR preparation [#163335](https://github.com/rust-lang/rust/pull/163335) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=dfa37273224bd8bbc5a98eab731010163821430b&end=08e65cea5968ab0ae12edfeed29f35ce309e51d7&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.9%  | [0.9%, 0.9%]   | 2     |
| Regressions (secondary)  | 1.0%  | [0.1%, 2.0%]   | 2     |
| Improvements (primary)   | -0.5% | [-0.7%, -0.5%] | 4     |
| Improvements (secondary) | -0.3% | [-0.3%, -0.3%] | 1     |
| All  (primary)                 | -0.1% | [-0.7%, 0.9%]  | 6     |

Regressions are pretty limited (a few incr-patch scenarios). Doesn't seem like followup is warranted.

Optimize handling of trivially ground types [#165795](https://github.com/rust-lang/rust/pull/165795) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=7404bda5bf9a5bd8b871c06e8dc23127ea7190f2&end=7ac8cbef10cb7a7b5871cf705540c4a260ec146b&stat=instructions:u)

| (instructions:u)                   | mean   | range           | count |
|:----------------------------------:|:------:|:---------------:|:-----:|
| Regressions (primary)    | 0.3%   | [0.2%, 0.3%]    | 3     |
| Regressions (secondary)  | 0.1%   | [0.1%, 0.1%]    | 4     |
| Improvements (primary)   | -14.1% | [-33.1%, -0.2%] | 46    |
| Improvements (secondary) | -17.5% | [-30.4%, -0.1%] | 12    |
| All  (primary)                 | -13.2% | [-33.1%, 0.3%]  | 49    |

Great perf win. Improvements far outweigh the minor regressions.

Rollup of 18 pull requests [#167414](https://github.com/rust-lang/rust/pull/167414) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=0b31cedb1872f972aeeb3189ed6e7d86e7b9bd25&end=f5a03ee297e6d78aba7ee66feef04b7cc6062465&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 8     |
| Improvements (primary)   | -0.4% | [-0.8%, -0.2%] | 12    |
| Improvements (secondary) | -0.5% | [-2.3%, -0.1%] | 17    |
| All  (primary)                 | -0.4% | [-0.8%, -0.2%] | 12    |

Improvements are partially triaged as from [#166978](https://github.com/rust-lang/rust/pull/166978).
Unclear where regressions are coming from, but not sure they merit further digging.

Try to infer nounwind for calls [#166841](https://github.com/rust-lang/rust/pull/166841) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2b6cb933956dc8f4dc23477ccff2246d0b11faf7&end=c7489729c1b729e472b99a3ae4befcab5a4a4cbe&stat=instructions:u)
Merged as part of rollup [#167448](https://github.com/rust-lang/rust/pull/167448)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.2%, 0.2%]   | 1     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.4%]   | 6     |
| Improvements (primary)   | -1.2% | [-2.3%, -0.2%] | 39    |
| Improvements (secondary) | -1.2% | [-2.1%, -0.5%] | 13    |
| All  (primary)                 | -1.2% | [-2.3%, 0.2%]  | 40    |

Improvements far outweigh regressions. No further regression warranted.

Rollup of 3 pull requests [#167515](https://github.com/rust-lang/rust/pull/167515) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5ec8cf47b045e3edffe3b65a1df6f3271c15833f&end=d86925bfe1319e9ebbc307d00853e12f38dd7103&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.0%, 0.1%]   | 4     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.2%, -0.1%] | 5     |
| All  (primary)                 | -     | -              | 0     |

include-blob is the only regressing benchmark, if the change is real (this benchmark can be noisy).


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated issues this time.

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

## Oldest PRs waiting for review

Skipping today

Note: a next triage meeting that doesn't collide with a holiday is unfortunately not before <time:2027-01-07T16:00:00+01:00> (in 3 weeks!), which is a bit long. I'll try to post weekly something in between, maybe not on those days, maybe a bit more succint.

Agenda draft for 2027-01-07: [hackmd link](https://hackmd.io/mm_AadI5Qb6bDOGIAdqtGg)
