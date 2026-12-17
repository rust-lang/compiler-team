---
tags: weekly, rustc
type: docs
note_id: 6JH1V5TXRouTxFEMJqXSQg
---

# T-compiler Meeting Agenda 2026-12-03

## Announcements

- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - "Tier 3 Alpha Linux with the GCC backend" [compiler-team#1052](https://github.com/rust-lang/compiler-team/issues/1052) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Tier.203.20Alpha.20Linux.20with.20the.20GCC.20backend.20compiler-team.231052/with/645324034))

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 4 months ago)

- Old MCPs (not seconded, take a look)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 4 months ago)
    - cc @**davidtwco** about this [comment](https://rust-lang.zulipchat.com/#narrow/channel/233931-t-compiler.2Fmajor-changes/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/near/616217754)
    - unsure if the proposal has found agreement, this [comment](https://rust-lang.zulipchat.com/#narrow/channel/233931-t-compiler.2Fmajor-changes/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/near/621141296) and its reactions tells me that we could close the MCP as not accepted?
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: 2 months ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: 2 months ago)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086)) (last review activity: about 41 days ago)
  - "Support pseudo-probe based context sensitive sample profile from LLVM" [compiler-team#1048](https://github.com/rust-lang/compiler-team/issues/1048) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Support.20pseudo-probe.20based.20context.20sensi.E2.80.A6.20compiler-team.231048/with/638847965)) (last review activity: about 6 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [put guards' fake reads in the failure block and only put necessary fake reads in the success block (rust#163948)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6063423617)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - concerns: [details-and-motivation (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801) [complexity (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801)
  - merge: [error when a command line flag lowers a `-F` forbid (rust#165669)](https://github.com/rust-lang/rust/pull/165669#issuecomment-6915001737)
    - @_**|116266** @_**|125250** @_**|119031** @_**|370197** @_**|259697** @_**|343125**
    - no pending concerns
  - merge: [Stabilize stack-protector (try 2) (rust#165704)](https://github.com/rust-lang/rust/pull/165704#issuecomment-6812165869)
    - @_**|116266** @_**|124288** @_**|119031** @_**|343125**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Promote powerpc64-unknown-linux-gnuelfv2 to tier 2 with host tools" [compiler-team#1049](https://github.com/rust-lang/compiler-team/issues/1049) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Promote.20powerpc64-unknown-linux-gnuelfv2.E2.80.A6.20compiler-team.231049/with/640134850))
    - concern: [upstream-support](https://github.com/rust-lang/compiler-team/issues/1049#issuecomment-7126053321)
  - "Store C-compatible types in the target specification" [compiler-team#1050](https://github.com/rust-lang/compiler-team/issues/1050) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Store.20C-compatible.20types.20in.20the.20target.20s.E2.80.A6.20compiler-team.231050/with/641999643))
  - "Change the return type of `Ty::kind` from `&TyKind` to `TyKind`" [compiler-team#1051](https://github.com/rust-lang/compiler-team/issues/1051) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Change.20the.20return.20type.20of.20.60Ty.3A.3Akind.60.20fro.E2.80.A6.20compiler-team.231051/with/644032091))
  - "Fix known alias liveness issues" [rust#161154](https://github.com/rust-lang/rust/pull/161154)
  - "emit fake reads for indexing after every bounds-check" [rust#161857](https://github.com/rust-lang/rust/pull/161857)
  - "make repr_c_enums_larger_than_int deny-by-default and report-in-deps" [rust#166305](https://github.com/rust-lang/rust/pull/166305)
  - "Error when `#[export_name]` is used on invalid targets" [rust#166351](https://github.com/rust-lang/rust/pull/166351)
  - "Use lld by default on loongarch64-unknown-linux-gnu on all channels" [rust#166499](https://github.com/rust-lang/rust/pull/166499)

- Accepted MCPs
  - No new accepted proposals this time.

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 6 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 3 months ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 4 months ago)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)

- Finalized FCPs (disposition merge)
  - [T-compiler] "Stabilization of the `documentation` scope in `rustc`" [rust#163896](https://github.com/rust-lang/rust/issues/163896)
  - [T-compiler] "debugger: stabilize trim-paths unremap file loading" [rust#163910](https://github.com/rust-lang/rust/pull/163910)

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- :beta: "debugger: stabilize trim-paths unremap file loading" [rust#163910](https://github.com/rust-lang/rust/pull/163910)
  - Authored by weihanglo
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163910.3A.20beta-nominated/near/644211613)
  - From the Zulip discussion I get the feeling that it would be safer to delay the cargo stabilization (see [comment](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163910.3A.20beta-nominated/near/644214335))
<!--
@**triagebot** backport accept beta 163910
@**triagebot** backport decline beta 163910
-->
- :beta: "Retry linking without `--no-rosegment` if unsupported" [rust#166973](https://github.com/rust-lang/rust/pull/166973)
  - Authored by heiher
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23166973.3A.20beta-nominated/near/645728019), fresh nomination, approved
- :beta: "Update LLVM submodule by nikic · Pull Request #166871 · rust-lang/rust" [#](https://github.com/rust-lang/rust/pull/166871)
  - [Zulip thread](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23166871.3A.20beta-nominated/near/645105171)
  - Fixes #165785, #166505, #166736, also includes the fix for #165953
- :beta: "Avoid hoisting uninitialized reads in EarlyOtherwiseBranch by darkraider01 · Pull Request #164864 · rust-lang/rust" [#](https://github.com/rust-lang/rust/pull/164864)
  - [Zulip thread](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23164864.3A.20beta-nominated/near/644570514)
  - Fixes #164765, miscompile also reproducible without `#![feature(custom_mir)]`
- No stable nominations for `T-compiler` this time.


## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [3 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [3 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [72 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [52 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 0 P-high, 1 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [1 P-critical, 1 P-high, 5 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 42 P-high, 100 P-medium, 27 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

For these P-critical I don't *think* see anything new compared to [last week](https://hackmd.io/vXkGez-0TlKX6BbHdWbPnQ#P-critical). The T-infra discussion is [here](https://rust-lang.zulipchat.com/#narrow/channel/242791-t-infra/topic/20261114.20rust-lang.2Frust.20aarch64.20msvc.20CI.20outage/near/645761885), left a comment asking if there's an update.

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- "Cargo is not tested on `aarch64-apple` in CI" [rust#165241](https://github.com/rust-lang/rust/issues/165241)
- "`test-aarch64-msvc-{1,2}` jobs are failing when trying to build with stage 1 compiler" [rust#165953](https://github.com/rust-lang/rust/issues/165953)
- "`dist-x86_64-msvc` job failure: "Cannot determine host target tuple" in PGO pipeline" [rust#166301](https://github.com/rust-lang/rust/issues/166301)

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- No `P-high` beta regressions this time.

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- "Exponential compile time in next trait solver for mutually recursive types with auto-trait and outlives bounds" [rust#166853](https://github.com/rust-lang/rust/issues/166853)
  - affects fuchsia nightly builds, @_**lcnr** assigned prio so it's under scrutiny

## Performance logs

> [2026-11-30 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

This week, we go back to benchmarking `full` debug-info rather than `line-tables-only` to restore benchmark coverage, causing a massive regression that reverts the identical improvement from last week.

Other than this it is a relatively quiet week, with some great improvements landing and no significant regressions. Some of the improvements were by removing two no longer useful caches, sharing debuginfo for inlined functions, and new early returns in the next trait solver.

Triage done by **@JonathanBrouwer**.
Revision range: [5debe6a1..b2238fc4](https://perf.rust-lang.org/?start=5debe6a1244452beced762385f88a51857a915fc&end=b2238fc4e6a5d91a6199868df5c3b75694832bd6&absolute=false&stat=instructions%3Au)

**Summary**:

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | 11.6% | [0.2%, 59.7%]   | 59    |
| Regressions (secondary)  | 9.9%  | [0.2%, 30.6%]   | 47    |
| Improvements (primary)   | -0.7% | [-3.3%, -0.1%]  | 135   |
| Improvements (secondary) | -1.9% | [-76.8%, -0.1%] | 168   |
| All  (primary)                 | 3.0%  | [-3.3%, 59.7%]  | 194   |


1 Regression, 13 Improvements, 14 Mixed; 5 of them in rollups
210 artifact comparisons made in total

#### Regressions

update Enzyme submodule [#165789](https://github.com/rust-lang/rust/pull/165789) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=86e8c946f12c16ad26be9e4813cec57232290d99&end=e068f42013e833ad8c4da25776b7fba798c2ea2d&stat=instructions:u)

| (instructions:u)                   | mean  | range         | count |
|:----------------------------------:|:-----:|:-------------:|:-----:|
| Regressions (primary)    | 12.7% | [0.2%, 65.1%] | 65    |
| Regressions (secondary)  | 10.9% | [0.2%, 38.1%] | 53    |
| Improvements (primary)   | -     | -             | 0     |
| Improvements (secondary) | -     | -             | 0     |
| All  (primary)                 | 12.7% | [0.2%, 65.1%] | 65    |

This change is not related to this PR, but instead related to [a change in rust-timer](https://github.com/rust-lang/rustc-perf/pull/2650).
Last week, [#165961](https://github.com/rust-lang/rust/pull/165961) landed which made the debug profile 8.8% faster because it changed to lighter `line-tables-only` by default.
This PR changes the `debug` profile for benchmarking back to `full` debug info, so we restore benchmarking coverage of the debug-info emission in the compiler.
This is especially important now that cargo has decided to keep this change nightly-only for now.

This regression (12.7%) is larger than the improvement last week (-8.8%), the next effect is 1.127 * 0.912 = +2.7%.
This is caused by lost PGO coverage, which is restored by [#1666655](https://github.com/rust-lang/rust/pull/166655).
After that, the net result = 1.027 * 0,977 = +0.3%, which I assume is caused by a combination of rounding and noise.
This calculation can also be seen visually in the [30-history of the benchmarks](https://perf.rust-lang.org/compare.html?start=b61bfe5f22374c5570299aee056c23ad9acc81ff&end=097c129a278c007d721579200a67e0fd24e28a5e&stat=instructions:u).

#### Improvements

- Share more debuginfo for inlined functions [#166140](https://github.com/rust-lang/rust/pull/166140) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=20fe935d50367c0ff8872c2ebfa050c5c99d9201&end=f7da9a42368f31abb02b8064bb93a11bf9ba9f5e&stat=instructions:u)
- Undo accidental duplication checking for attributes on macro calls [#166374](https://github.com/rust-lang/rust/pull/166374) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f7da9a42368f31abb02b8064bb93a11bf9ba9f5e&end=359f812191172a1e53ec95cf1d1884b433f9160e&stat=instructions:u)
Merged as part of rollup [#166426](https://github.com/rust-lang/rust/pull/166426)
- Rollup of 8 pull requests [#166456](https://github.com/rust-lang/rust/pull/166456) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=058c701055c4b6f60f622d616afc0349911c38c3&end=cc43a03f1bf67e51cb6193cca9de1606a7100647&stat=instructions:u)
- perf: remove cache in `DeepResolverIgnoringRegions` [#166384](https://github.com/rust-lang/rust/pull/166384) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=cc43a03f1bf67e51cb6193cca9de1606a7100647&end=4cedc6bd576618ca90bc479c67e4ba16892a6188&stat=instructions:u)
- Add two extra early return checks to `is_recursive_terminator` [#165489](https://github.com/rust-lang/rust/pull/165489) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b3d5b3ffa10b2a162f2a2b001378d46e32ec3980&end=1ea7d49557034de5d1505bb702920853aaf4b596&stat=instructions:u)
Merged as part of rollup [#166613](https://github.com/rust-lang/rust/pull/166613)
- Make terminator not optional in BasicBlockData [#166248](https://github.com/rust-lang/rust/pull/166248) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b3d5b3ffa10b2a162f2a2b001378d46e32ec3980&end=4efae3c08cb52bebb8f956df8dfc63e59cebf2a8&stat=instructions:u)
Merged as part of rollup [#166613](https://github.com/rust-lang/rust/pull/166613)
- Perf: Improve looking up previously scanned items in dead-code [#166264](https://github.com/rust-lang/rust/pull/166264) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b3d5b3ffa10b2a162f2a2b001378d46e32ec3980&end=0ba1f5b38796b59ff0bac4d315604b7167e62cf2&stat=instructions:u)
Merged as part of rollup [#166613](https://github.com/rust-lang/rust/pull/166613)
- rustc-lint: avoid allocation and Ident reconstruction in find_duplicated_parameters [#166492](https://github.com/rust-lang/rust/pull/166492) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b3d5b3ffa10b2a162f2a2b001378d46e32ec3980&end=a00ff46db796fdc47f143850b9ce8b25ef0b8146&stat=instructions:u)
Merged as part of rollup [#166613](https://github.com/rust-lang/rust/pull/166613)
- Use LLVM option `-disable-auto-upgrade-debug-info` [#165836](https://github.com/rust-lang/rust/pull/165836) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b8794ab3b96cbe1cd0698ecec35b7ffcedc9e995&end=d58ffadbb881fb79ea903d303e0910217056087e&stat=instructions:u)
Merged as part of rollup [#166654](https://github.com/rust-lang/rust/pull/166654)
- Submodule update of rustc-perf [#166655](https://github.com/rust-lang/rust/pull/166655) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b61bfe5f22374c5570299aee056c23ad9acc81ff&end=097c129a278c007d721579200a67e0fd24e28a5e&stat=instructions:u)
Merged as part of rollup [#166674](https://github.com/rust-lang/rust/pull/166674)
See the discussion on https://github.com/rust-lang/rust/pull/165789 earlier in this document.
- Rollup of 9 pull requests [#166674](https://github.com/rust-lang/rust/pull/166674) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b61bfe5f22374c5570299aee056c23ad9acc81ff&end=c82ce15637153c025d29abbaff6035a177361788&stat=instructions:u)
- remove an unnecessary allocation from char_iter.collect::<String>() [#166729](https://github.com/rust-lang/rust/pull/166729) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2860a8a2f8a0b52f22ec181857c1698cf076afb0&end=7f04ca52bddaf079d06bb4b9c8088089117ed8af&stat=instructions:u)
- Store MIR statements in ThinVec [#166759](https://github.com/rust-lang/rust/pull/166759) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2be539647feed020b47ddbf897b8533d2d8d4c46&end=86d5c8df52461bba29bed242958a630b04da5fe4&stat=instructions:u)

#### Mixed

Move lint validation to attribute parsing [#164918](https://github.com/rust-lang/rust/pull/164918) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=960ba7cf7e8666ecb449402ca82b6e9e631bd227&end=63eafa4c189b1479a69a5d1408dcdc2a74f3098b&stat=instructions:u)
Merged as part of rollup [#166397](https://github.com/rust-lang/rust/pull/166397)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 1     |
| Improvements (primary)   | -0.2% | [-0.3%, -0.1%] | 8     |
| Improvements (secondary) | -0.8% | [-1.2%, -0.1%] | 9     |
| All  (primary)                 | -0.2% | [-0.3%, -0.1%] | 8     |

Improvements outweigh regressions. The regression is noise.

`rust-analyzer` subtree update [#166381](https://github.com/rust-lang/rust/pull/166381) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=960ba7cf7e8666ecb449402ca82b6e9e631bd227&end=6a86caea2ac3283356ca03de64fee7114b392bde&stat=instructions:u)
Merged as part of rollup [#166397](https://github.com/rust-lang/rust/pull/166397)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 1     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.2%, -0.1%] | 9     |
| All  (primary)                 | -     | -              | 0     |

Noise.

Enable static-pie on all Musl targets [#166191](https://github.com/rust-lang/rust/pull/166191) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=960ba7cf7e8666ecb449402ca82b6e9e631bd227&end=8d6c5110a32879e47372c0ead663278785d39d1f&stat=instructions:u)
Merged as part of rollup [#166397](https://github.com/rust-lang/rust/pull/166397)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 1     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.2%, -0.1%] | 9     |
| All  (primary)                 | -     | -              | 0     |

Noise.

Turn `gca` into a macro 2.0 that expands to `k#gca(..)` [#166390](https://github.com/rust-lang/rust/pull/166390) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=960ba7cf7e8666ecb449402ca82b6e9e631bd227&end=04a9ff0ddfbee9f5ba37b92ea5ea5a62a6d4989d&stat=instructions:u)
Merged as part of rollup [#166397](https://github.com/rust-lang/rust/pull/166397)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.5%  | [0.5%, 0.5%]   | 1     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 1     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.9% | [-1.2%, -0.1%] | 8     |
| All  (primary)                 | 0.5%  | [0.5%, 0.5%]   | 1     |

The regression in unicode-normalization-0.1.24 seems to be real, it does not return to baseline in the days after this was merged. The other results are all noise.
I don't think it's worth looking into though.

view-types: handle field accesses [#165764](https://github.com/rust-lang/rust/pull/165764) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=960ba7cf7e8666ecb449402ca82b6e9e631bd227&end=393ed4778d774ba115f78949380a101c8ccbbacf&stat=instructions:u)
Merged as part of rollup [#166397](https://github.com/rust-lang/rust/pull/166397)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 1     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.6% | [-1.2%, -0.1%] | 14    |
| All  (primary)                 | -     | -              | 0     |

The changes in `ctfe-stress-5` and `include-blob` are noise.
The changes in `wg-grammar` seem to be real, and are an improvement. I have no idea how this PR causes this improvement.

Add a reason suggestion for malformed lint attributes [#166250](https://github.com/rust-lang/rust/pull/166250) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=960ba7cf7e8666ecb449402ca82b6e9e631bd227&end=9c1f76af3fbc3723ae6beacceba0477a2986d812&stat=instructions:u)
Merged as part of rollup [#166397](https://github.com/rust-lang/rust/pull/166397)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 1     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.2%, -0.1%] | 9     |
| All  (primary)                 | -     | -              | 0     |

Noise.

Rollup of 5 pull requests [#166415](https://github.com/rust-lang/rust/pull/166415) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=277240238554297f93fa9ee3c7643dfa03ccbbb4&end=20fe935d50367c0ff8872c2ebfa050c5c99d9201&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.7%  | [0.1%, 1.0%]   | 8     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.1%] | 1     |
| All  (primary)                 | -     | -              | 0     |

Noise.

Fix invalid instantiation of fake intrinsic bodies [#165769](https://github.com/rust-lang/rust/pull/165769) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f7da9a42368f31abb02b8064bb93a11bf9ba9f5e&end=0de6426d204636d5ca608345881d3efaf435c0a1&stat=instructions:u)
Merged as part of rollup [#166426](https://github.com/rust-lang/rust/pull/166426)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.3%]   | 7     |
| Regressions (secondary)  | 0.3%  | [0.2%, 0.3%]   | 5     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.2%] | 1     |
| All  (primary)                 | 0.2%  | [0.1%, 0.3%]   | 7     |

Somewhat expected small regressions due to extra query cache hits for the new checks.
This is a correctness fix, so this is acceptable.

`consider_impl_candidate` tweaks [#165794](https://github.com/rust-lang/rust/pull/165794) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=4cedc6bd576618ca90bc479c67e4ba16892a6188&end=0067518a3997157c5211bcf159ec5b8099f30207&stat=instructions:u)
Merged as part of rollup [#166507](https://github.com/rust-lang/rust/pull/166507)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.6%  | [0.6%, 0.6%]   | 6     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -2.0% | [-3.2%, -1.5%] | 9     |
| All  (primary)                 | -     | -              | 0     |

The `next-solver-stress` regression seems to be noise, not sure.
The improvements are bigger and real, caused by putting the fast-reject tests (which almost always trigger an early return)
before the calls to `consider_impl_candidate`, avoiding the cost of the function calls.

Skip fulfillment when normalization produces no obligations [#165847](https://github.com/rust-lang/rust/pull/165847) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=739adecd444342128b4ef32cbbd8352856cb1651&end=6d1b8a24d92ffcd1137b5ccb8691473fbc872d8a&stat=instructions:u)
Merged as part of rollup [#166532](https://github.com/rust-lang/rust/pull/166532)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 1.5%  | [1.5%, 1.5%]   | 6     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.3% | [-0.8%, -0.2%] | 11    |
| All  (primary)                 | -     | -              | 0     |

The `next-solver-stress` regression is noise.
In the next solver, normalization always builds and evaluates a new FulfillmentCtxt afterwards, even when it produced no obligations.
This PR returns early in that case.

rustdoc: Use source snippet to render `include_*` literals [#166414](https://github.com/rust-lang/rust/pull/166414) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=739adecd444342128b4ef32cbbd8352856cb1651&end=8c8d1c444361fb9a6d6a45bc711495bee09a7c55&stat=instructions:u)
Merged as part of rollup [#166532](https://github.com/rust-lang/rust/pull/166532)

| (instructions:u)                   | mean   | range            | count |
|:----------------------------------:|:------:|:----------------:|:-----:|
| Regressions (primary)    | -      | -                | 0     |
| Regressions (secondary)  | 0.6%   | [0.6%, 0.6%]     | 6     |
| Improvements (primary)   | -      | -                | 0     |
| Improvements (secondary) | -73.8% | [-76.6%, -71.0%] | 2     |
| All  (primary)                 | -      | -                | 0     |

The `next-solver-stress` regression is noise.
The `include-blob` improvement is real, by using source snippets to render `include_*!` literals rather than escaping.

perf: remove cache in `TypeRelating` [#166454](https://github.com/rust-lang/rust/pull/166454) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=bc9132daa5c0be572ebb81304f6039d947298e67&end=42e0b13fb7310a12a827f6a28891c11d2e10923a&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.5%]   | 10    |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 13    |
| Improvements (secondary) | -0.3% | [-0.4%, -0.2%] | 12    |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 13    |

Regression is noise, improvements are real.
Improvements caused by removing a cache that was introduced to address a hang, but that is no longer useful.

Rollup of 8 pull requests [#166786](https://github.com/rust-lang/rust/pull/166786) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b2238fc4e6a5d91a6199868df5c3b75694832bd6&end=75a3786afbc93bbddf2c0259033b63957b45ace1&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.3%  | [0.1%, 0.5%]   | 11    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.0%] | 2     |
| All  (primary)                 | -     | -              | 0     |

Noise.


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- "Clarify our intended interpretation of the `optimize` attribute" [rust#166079](https://github.com/rust-lang/rust/issues/166079)
- "Fix LLD being mistaken for LD" [rust#166273](https://github.com/rust-lang/rust/pull/166273)
  - The issue reporter suggests changing how we infer which linker is used (`ld.lld` can be ambiguous when using `.file_stem()`)
  - my first thought is that it *feels* a bit fragile how we detect the linker. Is there another way we could fix this ambiguity more robustly?
- "1.101 beta crater regression: release mode test stack overflow affecting `justybase-spreadsheet`" [rust#166712](https://github.com/rust-lang/rust/issues/166712)
  - Regression in beta-crater run shows
  - Why this happens (comment):
    > I suspect changes to the MIR pipeline changed the CGU size estimates which changed CGU partitioning which made some inlinings require LTO where they didn't before.
    > I don't think there is much to learn here. CGU partitioning is a crapshoot and has a lot of collateral impacts on optimization. Every so often we try to adjust it and the outcome is usually good for some codebases and bad for others.
    > Putting huge buffers like this on the stack is a known bad idea.
  - Are there any T-compiler concerns if we let this into stable?


[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- " Do not emit multiple independent notes on linker errors" [rust#151345](https://github.com/rust-lang/rust/pull/151345) (last review activity: about 52 days ago)
  - cc @**Kivooeo** (though unsure who has the review actually)
- "[STACKED] GCI: Imply outlives-bounds on free (generic) const items" [rust#143029](https://github.com/rust-lang/rust/pull/143029) (last review activity: 8 months ago)
  - cc @**Boxy** but depends on #164012 first
- "Clean up code related to inferred outlives-clauses" [rust#164012](https://github.com/rust-lang/rust/pull/164012)
  - cc @**Boxy** or anyone from T-compiler

Next meeting's agenda draft: [hackmd link](https://hackmd.io/XM6foDToSoS8ycX9Ae_fSA)
