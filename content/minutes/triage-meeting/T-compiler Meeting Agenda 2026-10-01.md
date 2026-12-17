---
tags: weekly, rustc
type: docs
note_id: QTMhcGlmTyeTa4DI-sVC6g
---

# T-compiler Meeting Agenda 2026-10-01

## Announcements

- Today Rust 1.99.0 release [blog post](https://github.com/rust-lang/blog.rust-lang.org/pull/1950)
- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - No new proposals this time.

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - None at this time

- Old MCPs (not seconded, take a look)
  - "`{cwd}` placeholder in --remap-path-prefix" [compiler-team#998](https://github.com/rust-lang/compiler-team/issues/998) ([Zulip](https://rust-lang.zulipchat.com/#narrow/channel/233931-t-compiler.2Fmajor-changes/topic/.60.7Bcwd.7D.60.20placeholder.20in.20--remap-path-prefix.20compiler-team.23998/near/600866707)) (last review activity: 3 months ago)
  - "Add testing for lint machinery at runtime" [compiler-team#1004](https://github.com/rust-lang/compiler-team/issues/1004) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20testing.20for.20lint.20machinery.20at.20runtime.20compiler-team.231004/with/605447442)) (last review activity: 3 months ago)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 2 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 2 months ago)
  - "Introduce new -C flag for cross-target control of stack walking features" [compiler-team#1027](https://github.com/rust-lang/compiler-team/issues/1027) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Introduce.20new.20-C.20flag.20for.20cross-target.20c.E2.80.A6.20compiler-team.231027/with/614727144)) (last review activity: about 0 days ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: about 6 days ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: about 6 days ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: about 6 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [tier 3 target policy: target CPU and features must be supported by upstream backend (rust#162840)](https://github.com/rust-lang/rust/pull/162840#issuecomment-5692982110)
    - @_**|116266** @_**|125250** @_**|119031** @_**|370197** @_**|343125**
    - no pending concerns
  - merge: [Stabilize `-Zembed-metadata` (rust#163436)](https://github.com/rust-lang/rust/pull/163436#issuecomment-5889363144)
    - @_**|116266** @_**|125250** @_**|116107** @_**|370197**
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
  - "Create new Tier 3 Target for QTEE: `aarch64-unknown-qtee`" [compiler-team#1038](https://github.com/rust-lang/compiler-team/issues/1038) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Create.20new.20Tier.203.20Target.20for.20QTEE.3A.20.60aarc.E2.80.A6.20compiler-team.231038/with/624793274))
  - "Upstreaming BorrowSanitizer Experimentally in Nightly Rust" [compiler-team#1041](https://github.com/rust-lang/compiler-team/issues/1041) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Upstreaming.20BorrowSanitizer.20Experimental.E2.80.A6.20compiler-team.231041/with/627894945))
  - "Stabilize `optimize` attribute" [rust#157273](https://github.com/rust-lang/rust/pull/157273)
  - "Stop using dlltool for generating import libraries on MinGW" [rust#157712](https://github.com/rust-lang/rust/pull/157712)
  - "rustc: Stabilize the WebAssembly `wide-arithmetic` feature" [rust#160877](https://github.com/rust-lang/rust/pull/160877)
  - "Feat - `#[inline(always)] + #[target_feature(enable = "....")]` #2" [rust#162460](https://github.com/rust-lang/rust/pull/162460)
  - "FCW for `#[panic_handler]` on `unsafe fn`." [rust#162974](https://github.com/rust-lang/rust/pull/162974)
  - "implement FCW for `rustc_allowed_through_unstable_modules` items" [rust#163161](https://github.com/rust-lang/rust/pull/163161)
  - "fix `VisibleForLeakCheck` in `RegionOutlives` fast path" [rust#163267](https://github.com/rust-lang/rust/pull/163267)

- Accepted MCPs
  - No new accepted proposals this time.

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 3 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: about 43 days ago)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
  - "Query `git` state to get information on a currently ongoing rebase when encountering conflict markers" [compiler-team#955](https://github.com/rust-lang/compiler-team/issues/955) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Query.20.60git.60.20state.20to.20get.20information.20on.20a.E2.80.A6.20compiler-team.23955)) (last review activity: 8 months ago)
    - concern: [not worth the complexity](https://github.com/rust-lang/compiler-team/issues/955#issuecomment-3684138445)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 2 months ago)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)

- Finalized FCPs (disposition merge)
  - No new finished FCP (disposition merge) this time.

## Backport nominations

(FYI: All 3 are for rust 1.100.0 so nothing to vote)

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- [1.100.0] :beta: "make semicolon_in_expressions_from_non_local_macros not report-in-deps" [rust#163364](https://github.com/rust-lang/rust/pull/163364)
  - Authored by RalfJung
- [1.100.0] :beta: "Fix fudging" [rust#163442](https://github.com/rust-lang/rust/pull/163442)
  - Authored by jdonszelmann
- [1.100.0] :beta: "Force the correct type variable to never for method resolution on an adjusted never type" [rust#163450](https://github.com/rust-lang/rust/pull/163450)
  - Authored by JonathanBrouwer
- No stable nominations for `T-compiler` this time.

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- "Stabilize `-Zembed-metadata`" [rust#163436](https://github.com/rust-lang/rust/pull/163436)
  - opened 3 days ago, see things in FCP: https://github.com/rust-lang/rust/pull/163436#issuecomment-5889363144
  - Tracking issue #139165 and [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/131828-t-compiler/topic/How.20to.20land.20-Cembed-metadata/near/627486032)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [0 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [0 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [67 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [50 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [0 P-critical, 2 P-high, 1 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [0 P-critical, 0 P-high, 2 P-medium, 1 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 33 P-high, 100 P-medium, 29 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- No `P-critical` issues for `T-compiler` this time.

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- "1.99 beta crater regression: "type annotations needed"" [rust#161913](https://github.com/rust-lang/rust/issues/161913)
  - ([discussed last week](https://rust-lang.zulipchat.com/#narrow/channel/585172-t-compiler.2Flinker/topic/RISC-V.20global.20pointer.20relaxations/with/623249365), nothing to do)
- "1.99 beta crater regression: overflow evaluating the requirement" [rust#161916](https://github.com/rust-lang/rust/issues/161916)
  - ([discussed last week](https://rust-lang.zulipchat.com/#narrow/channel/585172-t-compiler.2Flinker/topic/RISC-V.20global.20pointer.20relaxations/with/623249365), nothing to do)

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- No unassigned `P-high` nightly regressions this time.

## Performance logs

> [2026-09-29 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

This week was fairly positive. We had no pure regressions, and most of the results came from a few architectural
improvements with mixed or mostly positive impact. Some improvements also come from addressing previously triaged regression
caused by missing `no_alias` annotation for references in closures.

The biggest improvement this week is in rustdoc, from tackling quadratic behaviour when generating sidebar links. This was reported by a user, but the effect didn't show up in our benchmarks, so we added a special stress test for it.

Triage done by **@panstromek**.
Revision range: [3670d253..c1070d69](https://perf.rust-lang.org/?start=3670d2532bdf51abbe0b8fea22284d7ca340ffe3&end=c1070d69382b8d2f2eb65119c738a77d9e324c9e&absolute=false&stat=instructions%3Au)

**Summary**:

|     (instructions:u)     | mean  |      range      | count |
|:------------------------:|:-----:|:---------------:|:-----:|
|  Regressions (primary)   | 0.6%  |  [0.2%, 0.8%]   |   8   |
| Regressions (secondary)  | 1.4%  |  [0.1%, 5.8%]   |  30   |
|  Improvements (primary)  | -0.6% | [-1.7%, -0.2%]  |  192  |
| Improvements (secondary) | -1.5% | [-82.5%, -0.1%] |  101  |
|      All  (primary)      | -0.6% |  [-1.7%, 0.8%]  |  200  |


0 Regressions, 2 Improvements, 6 Mixed; 3 of them in rollups
26 artifact comparisons made in total

#### Regressions

This space intentionally left blank :)

#### Improvements

- Implement forced keywords (`k#`) [#161775](https://github.com/rust-lang/rust/pull/161775) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d080e7dff1b0fc54541545252818f8cccf995d05&end=22697761c6a01e8d12adcd91e4a5bc755596767a&stat=instructions:u)
- Rollup of 9 pull requests [#163439](https://github.com/rust-lang/rust/pull/163439) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=51c768aa5cb99ae7670e97b0e8392f926e79855e&end=77027b64d82d1e92f9ce2ea9042081c4567f5524&stat=instructions:u)

#### Mixed

give noalias back to refs in closures [#162361](https://github.com/rust-lang/rust/pull/162361) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=3670d2532bdf51abbe0b8fea22284d7ca340ffe3&end=ad2e756c7093149e25f67a747e579a49b7e6976e&stat=instructions:u)

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   |   -   |       -        |   0   |
| Regressions (secondary)  | 0.3%  |  [0.2%, 0.3%]  |   4   |
|  Improvements (primary)  | -0.3% | [-0.7%, -0.2%] |  85   |
| Improvements (secondary) | -0.3% | [-0.5%, -0.2%] |  17   |
|      All  (primary)      | -0.3% | [-0.7%, -0.2%] |  85   |

Improvements outweigh regressions. This also fixes a previously triaged compile time regression from https://github.com/rust-lang/rust/pull/160745.

Rollup of 14 pull requests [#163244](https://github.com/rust-lang/rust/pull/163244) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ad2e756c7093149e25f67a747e579a49b7e6976e&end=2350b22a89d30fe814a299a73c9ab83c72cafaf3&stat=instructions:u)

|     (instructions:u)     |  mean  |      range      | count |
|:------------------------:|:------:|:---------------:|:-----:|
|  Regressions (primary)   |  0.5%  |  [0.2%, 0.9%]   |   9   |
| Regressions (secondary)  |  0.7%  |  [0.3%, 1.2%]   |   9   |
|  Improvements (primary)  | -0.4%  | [-0.5%, -0.3%]  |  12   |
| Improvements (secondary) | -41.4% | [-82.5%, -0.3%] |   2   |
|      All  (primary)      |  0.0%  |  [-0.5%, 0.9%]  |  21   |

Regressions come from:
 - [cg_llvm: Use fewer FFI calls to check the target CPU's features](https://github.com/rust-lang/rust/pull/163143): CTFE stress tests, mostly noise but part of it might be real. Left a comment there.
 - [Adjust for Arm64EC name mangling when checking for exported symbols](https://github.com/rust-lang/rust/pull/163188): Same CTFE stress regression, this one is probably noise entirely. Maybe the previous one as well then.
 - [rustc_builtin_macros cleanup, part 6](https://github.com/rust-lang/rust/pull/163211) The CTFE regression is likely noise (it reproduced in other PRs from the same rollup as well). The `doc` ones are less important, but the `unicode-normalization` looks real and it persisted. Left a comment on the PR.
 - [Don't merge distinct impl candidates](https://github.com/rust-lang/rust/pull/161386): small bitmaps regression, left a comment on the PR.
 - [Remove StashKey::AssociatedTypeSuggestion](https://github.com/rust-lang/rust/pull/163244): CTFE noise again, looks like.
 - [rustc_dump_symbol_name: add demangling information as a note instead](https://github.com/rust-lang/rust/pull/163244): CTFE noise again.

Rollup of 7 pull requests [#163265](https://github.com/rust-lang/rust/pull/163265) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2350b22a89d30fe814a299a73c9ab83c72cafaf3&end=f340ff6a39bd17c6d8e17c90c6f8a60438bf0644&stat=instructions:u)

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   |   -   |       -        |   0   |
| Regressions (secondary)  | 0.2%  |  [0.1%, 0.3%]  |   5   |
|  Improvements (primary)  | -1.0% | [-1.0%, -1.0%] |   1   |
| Improvements (secondary) | -0.5% | [-0.9%, -0.2%] |  15   |
|      All  (primary)      | -1.0% | [-1.0%, -1.0%] |   1   |

Most of the impact comes from https://github.com/rust-lang/rust/pull/159287

Improvements outweigh regressions, but most of the changes look like noise to me - ctfe just became bimodal again, deep-vector goes back to the previous state in next PR.

Unflatten `use` statements in HIR [#161349](https://github.com/rust-lang/rust/pull/161349) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f7575a9da8e4a4fca3b5668d5a2ea7476db44b3f&end=0d38a842626a6e3b70e2c1efd76a8f22d2556d73&stat=instructions:u)

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   | 0.5%  |  [0.2%, 1.0%]  |  32   |
| Regressions (secondary)  | 0.7%  |  [0.1%, 1.7%]  |  37   |
|  Improvements (primary)  | -0.5% | [-1.0%, -0.2%] |  77   |
| Improvements (secondary) | -0.3% | [-0.5%, -0.2%] |  12   |
|      All  (primary)      | -0.2% | [-1.0%, 1.0%]  |  109  |

The results are fairly mixed, not clearly an improvement or regression. This was measured before merge with similar results, so I assume the impact is considered as justified. This is an architectural cleanup that unblocks other improvements, I think it makes sense to accept.

rename GCA features [#163306](https://github.com/rust-lang/rust/pull/163306) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ecd8f1dab394e72ed821ae1ebdac056d8df4bc90&end=5ceaf6608eb354c2f5bbb3b8d974caa367dac81c&stat=instructions:u)

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   |   -   |       -        |   0   |
| Regressions (secondary)  | 0.7%  |  [0.5%, 0.8%]  |   5   |
|  Improvements (primary)  |   -   |       -        |   0   |
| Improvements (secondary) | -1.0% | [-1.0%, -0.9%] |   6   |
|      All  (primary)      |   -   |       -        |   0   |

`ctfe-stress` results are noise, `coercions` might be as well, but unclear. `wg-projecttion-stress` looks persistent as well. Not exactly sure what's going on, but we probably perturb some optimizations by touching a lot of stuff in this PR, otherwise it looks unrelated. I don't think we need to look further into this.

Computing crate_hash from metadata encoding instead of HIR (implements #94878)  [#154724](https://github.com/rust-lang/rust/pull/154724) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5ceaf6608eb354c2f5bbb3b8d974caa367dac81c&end=90c195e09786b4923a1e4e04216091de639f9fad&stat=instructions:u)

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   |   -   |       -        |   0   |
| Regressions (secondary)  | 2.1%  |  [0.2%, 5.8%]  |  15   |
|  Improvements (primary)  | -0.3% | [-0.7%, -0.1%] |  81   |
| Improvements (secondary) | -1.1% | [-4.6%, -0.1%] |  52   |
|      All  (primary)      | -0.3% | [-0.7%, -0.1%] |  81   |


Improvements outweigh regressions. Regressions are secondary, mostly in `large-workspace`, which is artifical stress tests for dependency overhead in large workspaces.

## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- "RISC-V: prepend --no-relax-gp to linker arguments" [rust#162772](https://github.com/rust-lang/rust/pull/162772)
  - [Zulip discussion](https://rust-lang.zulipchat.com/#narrow/channel/585172-t-compiler.2Flinker/topic/RISC-V.20global.20pointer.20relaxations/with/623249365)
  - My reading of the issue discussion is that there is no clear consensus about adding this flag

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "Skip virtual dispatches when collecting default impl mono items" [rust#158822](https://github.com/rust-lang/rust/pull/158822) (last review activity: 2 months ago)
  - rerolled (anyone wants to pick that?)
- "windows-gnu: enable native TLS" [rust#159021](https://github.com/rust-lang/rust/pull/159021) (last review activity: 2 months ago)
  - rerolled (anyone wants to pick that?)
- "Allow `BackendRepr::Scalar` for `repr(Rust, packed)` structs [MCP1007]" [rust#159033](https://github.com/rust-lang/rust/pull/159033) (last review activity: 2 months ago)
  - cc: @**RalfJ** (maybe @**Jubilee**)
- "Add ui tests for test harness item walk and proc macro input gating" [rust#159319](https://github.com/rust-lang/rust/pull/159319) (last review activity: 2 months ago)
  - reroll (anyone wants to pick that?)

Next meetings' agenda draft: [hackmd link](https://hackmd.io/_WL3Ce-kSA2kfC-ng77Iqg)
