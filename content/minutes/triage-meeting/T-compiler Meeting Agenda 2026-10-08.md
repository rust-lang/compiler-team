---
tags: weekly, rustc
type: docs
note_id: _WL3Ce-kSA2kfC-ng77Iqg
---

# T-compiler Meeting Agenda 2026-10-08

## Announcements

- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - No new proposals this time.

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - None at this time

- Old MCPs (not seconded, take a look)
  - "`{cwd}` placeholder in --remap-path-prefix" [compiler-team#998](https://github.com/rust-lang/compiler-team/issues/998) ([Zulip](@rustbot label +major-change +T-compiler)) (last review activity: 3 months ago)
  - "Add testing for lint machinery at runtime" [compiler-team#1004](https://github.com/rust-lang/compiler-team/issues/1004) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20testing.20for.20lint.20machinery.20at.20runtime.20compiler-team.231004/with/605447442)) (last review activity: 3 months ago)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 3 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 2 months ago)
  - "Introduce new -C flag for cross-target control of stack walking features" [compiler-team#1027](https://github.com/rust-lang/compiler-team/issues/1027) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Introduce.20new.20-C.20flag.20for.20cross-target.20c.E2.80.A6.20compiler-team.231027/with/614727144)) (last review activity: about 7 days ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: about 13 days ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: about 13 days ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: about 13 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [tier 3 target policy: target CPU and features must be supported by upstream backend (rust#162840)](https://github.com/rust-lang/rust/pull/162840#issuecomment-5692982110)
    - @_**|116266** @_**|125250** @_**|119031** @_**|370197** @_**|343125**
    - no pending concerns
  - merge: [Stabilization of the `documentation` scope in `rustc` (rust#163896)](https://github.com/rust-lang/rust/issues/163896#issuecomment-6023029407)
    - @_**|116266** @_**|124288** @_**|116107** @_**|116122** @_**|123856** @_**|343125**
    - no pending concerns
  - merge: [debugger: stabilize trim-paths unremap file loading (rust#163910)](https://github.com/rust-lang/rust/pull/163910#issuecomment-6046325374)
    - @_**|116266** @_**|125250** @_**|116107** @_**|119031** @_**|120989** @_**|116122** @_**|123856** @_**|370197** @_**|259697** @_**|343125**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Proposal for Adapt Stack Protector for Rust" [compiler-team#841](https://github.com/rust-lang/compiler-team/issues/841) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/.28My.20major.20change.20proposal.29.20compiler-team.23841))
    - concern: [impl-at-mir-level](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [inhibit-opts](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [lose-debuginfo-data](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "MCP: Add -Zasync-panic for binary size" [compiler-team#1016](https://github.com/rust-lang/compiler-team/issues/1016) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/MCP.3A.20Add.20-Zasync-panic.20for.20binary.20size.20compiler-team.231016/with/611239381))
  - "Upstreaming BorrowSanitizer Experimentally in Nightly Rust" [compiler-team#1041](https://github.com/rust-lang/compiler-team/issues/1041) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Upstreaming.20BorrowSanitizer.20Experimental.E2.80.A6.20compiler-team.231041/with/627894945))
  - "Move `hir::Param`s from `Body` of functions to `FnDecl`." [compiler-team#1044](https://github.com/rust-lang/compiler-team/issues/1044) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Move.20.60hir.3A.3AParam.60s.20from.20.60Body.60.20of.20functi.E2.80.A6.20compiler-team.231044/with/629209631))
  - "Stop using dlltool for generating import libraries on MinGW" [rust#157712](https://github.com/rust-lang/rust/pull/157712)
  - "rustc: Stabilize the WebAssembly `wide-arithmetic` feature" [rust#160877](https://github.com/rust-lang/rust/pull/160877)
  - "Stabilize `-Zembed-metadata`" [rust#163436](https://github.com/rust-lang/rust/pull/163436)

- Accepted MCPs
  - "Create new Tier 3 Target for QTEE: `aarch64-unknown-qtee`" [compiler-team#1038](https://github.com/rust-lang/compiler-team/issues/1038) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Create.20new.20Tier.203.20Target.20for.20QTEE.3A.20.60aarc.E2.80.A6.20compiler-team.231038/with/624793274))

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 4 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: about 50 days ago)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
  - "Query `git` state to get information on a currently ongoing rebase when encountering conflict markers" [compiler-team#955](https://github.com/rust-lang/compiler-team/issues/955) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Query.20.60git.60.20state.20to.20get.20information.20on.20a.E2.80.A6.20compiler-team.23955)) (last review activity: 8 months ago)
    - concern: [not worth the complexity](https://github.com/rust-lang/compiler-team/issues/955#issuecomment-3684138445)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 3 months ago)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)

- Finalized FCPs (disposition merge)
  - [T-types] " Support type-relative assoc item paths in generic param defaults & const param types" [rust#161998](https://github.com/rust-lang/rust/pull/161998)
  - [T-compiler] "Performance regression in Criterion benchmark of AVX2 code on x86_64-pc-windows-msvc" [rust#163220](https://github.com/rust-lang/rust/issues/163220)
  - [T-compiler] "fix `VisibleForLeakCheck` in `RegionOutlives` fast path" [rust#163267](https://github.com/rust-lang/rust/pull/163267)

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- :beta: "Fix ICE for ambiguous candidates on method probing" [rust#162904](https://github.com/rust-lang/rust/pull/162904)
  - Authored by lsunsi
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23162904.3A.20beta-nominated/near/628558993)
  - Approved, fixes an ICE
- :beta: "make semicolon_in_expressions_from_non_local_macros not report-in-deps" [rust#163364](https://github.com/rust-lang/rust/pull/163364)
  - Authored by RalfJung
  - Voting [Zulip https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163364.3A.20beta-nominated/near/627066640)
  - Approved. By reading this [comment](https://github.com/rust-lang/rust/pull/163364#issue-5592086293) it should fix a good deal of fallout reported in #162872
- :beta: "Force the correct type variable to never for method resolution on an adjusted never type" [rust#163450](https://github.com/rust-lang/rust/pull/163450)
  - Authored by JonathanBrouwer
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163450.3A.20beta-nominated/near/627470993)
  - Fixed the issue described on [https://rust-lang.zulipchat.com/#narrow/channel/618216-t-types.2Fcall-for-participation/topic/.E2.9C.94.20method.20call.20on.20diverging.20infer.20doesn.27t.20constrain.20to.20never/near/627440568](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163863.3A.20beta-nominated/near/629579575)
  - Approved since it will prepare for the stabilization of the never type in 1.100
- :beta: "Update LLVM submodule to latest release/23.x branch" [rust#163615](https://github.com/rust-lang/rust/pull/163615)
  - Authored by madsmtm
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163615.3A.20beta-nominated/near/628435159), approved
  - Update includes LLVM 23.1.2, and a bunch of commits from LLVM 23.1.3 (which is yet unreleased).
  - In particular, it fixes #162928 (linking error on macOS)
  - Approved
- :beta: :stable: "Re-enable extension of bool return values on x86_64" [rust#163917](https://github.com/rust-lang/rust/pull/163917)
  - Fixes #163911 (p-critical regression)
  - Beta and stable backport approved (possibly worth a dot release if there is enough of stable fixes)
- :beta: "Destabilize `VaArgSafe`" [rust#162909](https://github.com/rust-lang/rust/pull/162909)
  - Approved and backported by T-release in #162987
- :beta: "attach global target features to module-level assembly" [rust#160594](https://github.com/rust-lang/rust/pull/160594)
  - Approved and backported (see [comment](https://github.com/rust-lang/rust/pull/160594#issuecomment-5707086745)) in #162987
    > Needed to land before #162820 to unbreak builds on thumb targets, (which is currently relying on this PR in stable)
- :beta: "use the type name instead of `Self` in constructor paths again" [rust#163863](https://github.com/rust-lang/rust/pull/163863)
  - [Zulip thread](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163863.3A.20beta-nominated/near/629579575)
  - Approved by majority
- :stable: "[stable] 1.98.1 release" [rust#163917](https://github.com/rust-lang/rust/pull/161555)
  - Fixes #161441, next-solver bugs that leaked on stable (affect stable via `coherence` and `impossible_predicates`)
  - Approved

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [2 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [0 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [68 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [50 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [0 P-critical, 2 P-high, 0 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [0 P-critical, 1 P-high, 2 P-medium, 1 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [1 P-critical, 35 P-high, 100 P-medium, 31 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- "Miscompilation with FFI bool return type on x86_64" [rust#163911](https://github.com/rust-lang/rust/issues/163911)
  - Will be fixed by #163917 (patch opened the same day the issue was filed, thanks! @**Ben Kimock (Saethlin)** ),
- "rust-lld on aarch64-apple-darwin cannot load libLLVM.dylib when the toolchain rustc is invoked directly (1.99.0, regression from 1.96.1)" [rust#163947](https://github.com/rust-lang/rust/issues/163947)
  - [As per comment](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754), it probably only affects compiling for target `wasm32-unknown-unknown` on that host so *maybe* a P-high but still annoying

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- "1.99 beta crater regression: "type annotations needed"" [rust#161913](https://github.com/rust-lang/rust/issues/161913)
- "1.99 beta crater regression: overflow evaluating the requirement" [rust#161916](https://github.com/rust-lang/rust/issues/161916)

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- No unassigned `P-high` nightly regressions this time.

## Performance logs

> [2026-10-05 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

A relatively quiet week, but a very positive one nonetheless.
Highlights are a 3.1% improvement in rustdoc speed from not using the metadata based crate_hash for rustdoc runs,
a 0.5% improvement from a new fast path in the trait solver,
and a 0.4% improvement from a cache for the parents of `SpanData`.


Triage done by **@JonathanBrouwer**.
Revision range: [c1070d69..cc9a14f7](https://perf.rust-lang.org/?start=c1070d69382b8d2f2eb65119c738a77d9e324c9e&end=cc9a14f721fac5226338c61dcec7d5ab785bde82&absolute=false&stat=instructions%3Au)

**Summary**:

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | 0.6%  | [0.4%, 1.0%]    | 12    |
| Regressions (secondary)  | 0.4%  | [0.1%, 0.9%]    | 26    |
| Improvements (primary)   | -1.1% | [-6.2%, -0.2%]  | 212   |
| Improvements (secondary) | -1.9% | [-15.7%, -0.1%] | 208   |
| All  (primary)                 | -1.0% | [-6.2%, 1.0%]   | 224   |


4 Regressions, 3 Improvements, 1 Mixed; 5 of them in rollups
33 artifact comparisons made in total

#### Regressions

Rollup of 9 pull requests [#163472](https://github.com/rust-lang/rust/pull/163472) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=80a4f6cdbdc30afa1f27c830386361d22b161286&end=b46c90c5619a16a0c7e4d0f4e9e1ad4db4cf106e&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.2% | [0.2%, 0.3%] | 3     |
| Regressions (secondary)  | 0.2% | [0.2%, 0.4%] | 18    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.2% | [0.2%, 0.3%] | 3     |

Caused by https://github.com/rust-lang/rust/pull/162862
A fix was attempted in https://github.com/rust-lang/rust/pull/163535 without much effect.
The regression is relatively minor, only in rustdoc, and the original PR is a bugfix so accepting this regression seems like the best option.

Specialize `advance_back_by` like the forward version [#163361](https://github.com/rust-lang/rust/pull/163361) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ea6bb45b74c24a026dab4187b1550e97b6985c8a&end=4853db6f65c9edf8e52fdf3f4eb711d188d15fc6&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.3% | [0.3%, 0.4%] | 3     |
| Regressions (secondary)  | 0.3% | [0.3%, 0.4%] | 2     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.3% | [0.3%, 0.4%] | 3     |

This PR improves runtime performance, at the cost of some compile time.
Per the author: "perf change is not significant enough to worry about."

Rollup of 6 pull requests [#163522](https://github.com/rust-lang/rust/pull/163522) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c1bf6e13fa5ff2c753a49fd5ef37371c6fed729f&end=7d2cd0fbc092625ea371da704f15f80216d2220e&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.7% | [0.3%, 0.9%] | 6     |
| Regressions (secondary)  | 0.5% | [0.3%, 0.8%] | 16    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.7% | [0.3%, 0.9%] | 6     |

Caused by https://github.com/rust-lang/rust/pull/158936.
Before this PR, libstd.rlib (for x86_64-unknown-linux-gnu) was 11.7MiB, after this PR it is now 12.1MiB.
This is a 3.4% increase, I think that is most likely the cause of the regression since profiling shows the extra cost to be in run_linker.
Apart from linking, there are other clues as well: More time/count in metadata decoding, more query key hashing, larger query cache and the binary sizes are bigger, too.
It is unclear why this PR caused std to grow so much.


Rollup of 14 pull requests [#163661](https://github.com/rust-lang/rust/pull/163661) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=da51be10c32bd6d06a2eb348bce844435739ed90&end=0abfedbc7cd4e725f126913880c95800394f7c37&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.1%  | [0.1%, 0.1%]   | 6     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.4%]   | 11    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.1%] | 1     |
| All  (primary)                 | 0.1%  | [0.1%, 0.1%]   | 6     |


#### Improvements

- Rollup of 20 pull requests [#163583](https://github.com/rust-lang/rust/pull/163583) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=012c0bd4d516934012c9a1ecb26e9eb283d2ed75&end=837b18aae097503892d7aab6c7ddce332a991a21&stat=instructions:u)
- add fast path to generalization [#163607](https://github.com/rust-lang/rust/pull/163607) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=a5c10c39125788787370a1ab11c954b9dff37859&end=dba8825fe50879b22129271fb865944e384f7cce&stat=instructions:u)

#### Mixed

Rollup of 9 pull requests [#163767](https://github.com/rust-lang/rust/pull/163767) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f48b3e61eeece268609bd920fcca1ded047db7ca&end=28221559263a3976766cf305940e80e30cf9ba8a&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.5%  | [0.1%, 0.9%]   | 13    |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -0.1% | [-0.1%, -0.1%] | 2     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.1%] | 3     |
| All  (primary)                 | 0.4%  | [-0.1%, 0.9%]  | 15    |

Regression caused by https://github.com/rust-lang/rust/pull/161491#issuecomment-5988731689.
This PR is just deleting fully dead code, and adding unreachable panics in unreachable places instead of continuing.
Most likely an inlining change, possibly caused by a code size increase from changing `continue` to panic.


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated issues this time.

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "Avoid dropping losing rustc_thread_pool scope panic payloads" [rust#157971](https://github.com/rust-lang/rust/pull/157971) (last review activity: 3 months ago)
  - cc @**bjorn3**
- "Use a dummy `TypeckResults` instead of `Option<TypeckResults>` when linting" [rust#158000](https://github.com/rust-lang/rust/pull/158000) (last review activity: 3 months ago)
  - cc @*T-types*
- "Enum Layout Optimization: Variant fields reordering around niche." [rust#157283](https://github.com/rust-lang/rust/pull/157283) (last review activity: 3 months ago)
  - cc @**Ding Xiang Fei (wieDasDing)**
- "Set the LLVM module flags for direct-access-external-data" [rust#158409](https://github.com/rust-lang/rust/pull/158409) (last review activity: 3 months ago)
  - cc @**Nikita Popov**

Next meetings' agenda draft: [hackmd link](https://hackmd.io/c38DG1rxT4i-BTo0UE1nRQ)
