---
tags: weekly, rustc
type: docs
note_id: M65ORP2gRmCemGgwM9FqDQ
---

# T-compiler Meeting Agenda 2026-09-24

## Announcements

- Next week release Rust 1.99, [blog post draft](https://github.com/Mark-Simulacrum/blog.rust-lang.org/blob/release-1.99.0/content/Rust-1.99.0.md)
- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - None at this time

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - None at this time

- Old MCPs (not seconded, take a look)
  - "Add testing for lint machinery at runtime" [compiler-team#1004](https://github.com/rust-lang/compiler-team/issues/1004) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20testing.20for.20lint.20machinery.20at.20runtime.20compiler-team.231004/with/605447442)) (last review activity: 3 months ago)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 2 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: about 57 days ago)
  - "MCP: Add -Zasync-panic for binary size" [compiler-team#1016](https://github.com/rust-lang/compiler-team/issues/1016) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/MCP.3A.20Add.20-Zasync-panic.20for.20binary.20size.20compiler-team.231016/with/611239381)) (last review activity: 2 months ago)

- Pending FCP requests (check your boxes!)
  - merge: [WF checks on closure arguments and improved type-test promotion. (rust#151510)](https://github.com/rust-lang/rust/pull/151510#issuecomment-3996248181)
    - @_**|326176** @_**|232957**
    - concerns: [jobsteal crater regression fix (by lcnr)](https://github.com/rust-lang/rust/pull/151510#issuecomment-3996255213)
  - merge: [Stop using dlltool for generating import libraries on MinGW (rust#157712)](https://github.com/rust-lang/rust/pull/157712#issuecomment-5600760865)
    - @_**|116266** @_**|125250** @_**|343125**
    - no pending concerns
  - merge: [tier 3 target policy: target CPU and features must be supported by upstream backend (rust#162840)](https://github.com/rust-lang/rust/pull/162840#issuecomment-5692982110)
    - @_**|116266** @_**|125250** @_**|119031** @_**|370197** @_**|343125**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Proposal for Adapt Stack Protector for Rust" [compiler-team#841](https://github.com/rust-lang/compiler-team/issues/841) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/.28My.20major.20change.20proposal.29.20compiler-team.23841))
    - concern: [inhibit-opts](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [lose-debuginfo-data](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [impl-at-mir-level](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Create a new tier 3 target: `wasm32-webp2`" [compiler-team#1037](https://github.com/rust-lang/compiler-team/issues/1037) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Create.20a.20new.20tier.203.20target.3A.20.60wasm32-webp.E2.80.A6.20compiler-team.231037/with/623645115))
    - concern: [target-scope-and-justification](https://github.com/rust-lang/compiler-team/issues/1037#issuecomment-5721693857)
  - "Create new Tier 3 Target for QTEE: `aarch64-unknown-qtee`" [compiler-team#1038](https://github.com/rust-lang/compiler-team/issues/1038) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Create.20new.20Tier.203.20Target.20for.20QTEE.3A.20.60aarc.E2.80.A6.20compiler-team.231038/with/624793274))
  - "Test wasm in CI with threads & unwinding" [compiler-team#1039](https://github.com/rust-lang/compiler-team/issues/1039) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Test.20wasm.20in.20CI.20with.20threads.20.26.20unwinding.20compiler-team.231039/with/625093161))
  - "rustc: Stabilize the WebAssembly `wide-arithmetic` feature" [rust#160877](https://github.com/rust-lang/rust/pull/160877)
  - "Feat - `#[inline(always)] + #[target_feature(enable = "....")]` #2" [rust#162460](https://github.com/rust-lang/rust/pull/162460)
  - "FCW for `#[panic_handler]` on `unsafe fn`." [rust#162974](https://github.com/rust-lang/rust/pull/162974)
  - "Performance regression in Criterion benchmark of AVX2 code on x86_64-pc-windows-msvc" [rust#163220](https://github.com/rust-lang/rust/issues/163220)

- Accepted MCPs
  - "Add `codeview_annotation` intrinsic" [compiler-team#1026](https://github.com/rust-lang/compiler-team/issues/1026) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60codeview_annotation.60.20intrinsic.20compiler-team.231026/with/613872149))

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 3 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: about 36 days ago)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
  - "Query `git` state to get information on a currently ongoing rebase when encountering conflict markers" [compiler-team#955](https://github.com/rust-lang/compiler-team/issues/955) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Query.20.60git.60.20state.20to.20get.20information.20on.20a.E2.80.A6.20compiler-team.23955)) (last review activity: 7 months ago)
    - concern: [not worth the complexity](https://github.com/rust-lang/compiler-team/issues/955#issuecomment-3684138445)
  - "`{cwd}` placeholder in --remap-path-prefix" [compiler-team#998](https://github.com/rust-lang/compiler-team/issues/998) ([Zulip](@rustbot label +major-change +T-compiler)) (last review activity: 3 months ago)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 2 months ago)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)

- Finalized FCPs (disposition merge)
  - [T-types] ""stabilize never type" T-types FCP" [rust#161925](https://github.com/rust-lang/rust/issues/161925)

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
- [68 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [52 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [0 P-critical, 2 P-high, 0 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [0 P-critical, 0 P-high, 5 P-medium, 1 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 33 P-high, 100 P-medium, 29 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- No `P-critical` issues for `T-compiler` this time.

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- "1.99 beta crater regression: "type annotations needed"" [rust#161913](https://github.com/rust-lang/rust/issues/161913)
  - Left a reminder on [Zulip](https://rust-lang.zulipchat.com/#narrow/channel/245100-t-compiler.2Fprioritization.2Falerts/topic/.23161913.201.2E99.20beta.20crater.20regression.3A.20.22type.20annotations.20need.E2.80.A6/near/619768219), this is a breaking change, I *think* still not addressed (whether accepted or waiting on a fix/revert)
  - cc @**lcnr**, @**jana**
- "1.99 beta crater regression: overflow evaluating the requirement" [rust#161916](https://github.com/rust-lang/rust/issues/161916)
  - Left a ping [a few days ago](https://github.com/rust-lang/rust/issues/161916#issuecomment-5728237973), issue was recognized as regression, unsure it it was addressed.

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- No unassigned `P-high` nightly regressions this time.

## Performance logs

> [Triage logs for 2026-09-21](#)

Not available in time for being included here


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- "rustc: Support `--reproducible` option for requesting reproducible output" [rust#160448](https://github.com/rust-lang/rust/pull/160448)
  - This PR makes it so that the output of `rustc` will be reproducible only if a flag `--reproducible=[none, binaries, diagnostics or binaries,diagnostics]` is enabled. The flag is nightly-only and for testing, see [comment](https://github.com/rust-lang/rust/pull/160448#issuecomment-5178917987)
  - The rationale (IIUC) is moving on with the work on a parallel frontend and this will make rustc output not reproducible anymore (thus, f.e. affecting build caches). However, this will be treated as bugs and the plan is to solve them (see [comment](https://github.com/rust-lang/rust/pull/160448#issuecomment-5492358355)) and have rustc metadata in rlibs reproducible *again* also when using the parallel frontend
  - Discussion on [Zulip](https://rust-lang.zulipchat.com/#narrow/channel/131828-t-compiler/topic/default.20reproducibility.20of.20rustc.20output/near/624355930)
  - @**bjorn3** is uncomfortable approving such change and remits the decision to T-compiler
- "tier 3 target policy: target CPU and features must be supported by upstream backend" [rust#162840](https://github.com/rust-lang/rust/pull/162840)
  - The proposed policy change for Tier 3 adds a new clause that the target features must be supported by that backend *upstream*, not just in a fork. It must be upstream in the version of the backend that ships with rustc.
  - Being FCP'd (see [comment](https://github.com/rust-lang/rust/pull/162840#issuecomment-5692982110)), anything to discuss?

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

None this week

Next meeting's agenda draft: [hackmd link](https://hackmd.io/QTMhcGlmTyeTa4DI-sVC6g)
