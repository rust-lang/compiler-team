---
tags: weekly, rustc
type: docs
note_id: c38DG1rxT4i-BTo0UE1nRQ
---

# T-compiler Meeting Agenda 2026-10-15

## Announcements

- Rust 1.99.1 is out, [blog post](https://github.com/rust-lang/blog.rust-lang.org/pull/1972)
- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).
- Also noteworthy "stabilize `-Znext-solver=globally`" [rust#164209](https://github.com/rust-lang/rust/pull/164209)
  - Plans to ship the `next-solver` on stable in Rust 1.101 (Nov, 6th)
  - Open issues: https://rust-lang.zulipchat.com/#narrow/channel/364551-t-types.2Ftrait-system-refactor/topic/Pending.20issues.20with.20next-solver/near/631694646
  - Open issues and breaking changes: https://github.com/rust-lang/trait-system-refactor-initiative/blob/main/notes/stabilization-report/breaking-changes.md#other-known-bugs-and-open-issues

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - No new proposals this time.

- Old MCPs (not seconded, take a look)
  - "`{cwd}` placeholder in --remap-path-prefix" [compiler-team#998](https://github.com/rust-lang/compiler-team/issues/998) ([Zulip](@rustbot label +major-change +T-compiler)) (last review activity: 4 months ago)
  - "Add testing for lint machinery at runtime" [compiler-team#1004](https://github.com/rust-lang/compiler-team/issues/1004) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20testing.20for.20lint.20machinery.20at.20runtime.20compiler-team.231004/with/605447442)) (last review activity: 3 months ago)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 3 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 2 months ago)
  - "Introduce new -C flag for cross-target control of stack walking features" [compiler-team#1027](https://github.com/rust-lang/compiler-team/issues/1027) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Introduce.20new.20-C.20flag.20for.20cross-target.20c.E2.80.A6.20compiler-team.231027/with/614727144)) (last review activity: about 13 days ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: about 20 days ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: about 20 days ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: about 20 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [Stabilization of the `documentation` scope in `rustc` (rust#163896)](https://github.com/rust-lang/rust/issues/163896#issuecomment-6023029407)
    - @_**|116266** @_**|116107** @_**|116122** @_**|343125**
    - no pending concerns
  - merge: [debugger: stabilize trim-paths unremap file loading (rust#163910)](https://github.com/rust-lang/rust/pull/163910#issuecomment-6046325374)
    - @_**|116266** @_**|125250** @_**|116107** @_**|119031** @_**|120989** @_**|116122** @_**|370197** @_**|343125**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Proposal for Adapt Stack Protector for Rust" [compiler-team#841](https://github.com/rust-lang/compiler-team/issues/841) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/.28My.20major.20change.20proposal.29.20compiler-team.23841))
    - concern: [inhibit-opts](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [impl-at-mir-level](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [lose-debuginfo-data](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Move `hir::Param`s from `Body` of functions to `FnDecl`." [compiler-team#1044](https://github.com/rust-lang/compiler-team/issues/1044) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Move.20.60hir.3A.3AParam.60s.20from.20.60Body.60.20of.20functi.E2.80.A6.20compiler-team.231044/with/629209631))
  - "tier 3 target policy: target CPU and features must be supported by upstream backend" [rust#162840](https://github.com/rust-lang/rust/pull/162840)
  - "Stabilize `-Zembed-metadata`" [rust#163436](https://github.com/rust-lang/rust/pull/163436)
  - "stabilize `-Znext-solver=globally`" [rust#164209](https://github.com/rust-lang/rust/pull/164209)
  - "Add mdBook team processes" [rust-forge#1095](https://github.com/rust-lang/rust-forge/pull/1095)

- Accepted MCPs
  - "MCP: Add -Zasync-panic for binary size" [compiler-team#1016](https://github.com/rust-lang/compiler-team/issues/1016) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/MCP.3A.20Add.20-Zasync-panic.20for.20binary.20size.20compiler-team.231016/with/611239381))
  - "Upstreaming BorrowSanitizer Experimentally in Nightly Rust" [compiler-team#1041](https://github.com/rust-lang/compiler-team/issues/1041) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Upstreaming.20BorrowSanitizer.20Experimental.E2.80.A6.20compiler-team.231041/with/627894945))

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 4 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: about 56 days ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
  - "Query `git` state to get information on a currently ongoing rebase when encountering conflict markers" [compiler-team#955](https://github.com/rust-lang/compiler-team/issues/955) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Query.20.60git.60.20state.20to.20get.20information.20on.20a.E2.80.A6.20compiler-team.23955)) (last review activity: 8 months ago)
    - concern: [not worth the complexity](https://github.com/rust-lang/compiler-team/issues/955#issuecomment-3684138445)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 3 months ago)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)

- Finalized FCPs (disposition merge)
  - [T-compiler] "Stop using dlltool for generating import libraries on MinGW" [rust#157712](https://github.com/rust-lang/rust/pull/157712)
  - [T-compiler] "fix `VisibleForLeakCheck` in `RegionOutlives` fast path" [rust#163267](https://github.com/rust-lang/rust/pull/163267)

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- [1.100] :beta: "Fix fudging" [rust#163442](https://github.com/rust-lang/rust/pull/163442)
  - Authored by jdonszelmann
  - Fixes #161913 (a beta crater regression) and #118603 (ICE)
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163442.3A.20beta-nominated/near/627797592), approved
- :beta: "restore the old behavior for `derive(Default)` on fieldless types" [rust#164114](https://github.com/rust-lang/rust/pull/164114)
  - Authored by cyrgani
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23164114.3A.20beta-nominated/near/631347373)
  - Fixes #164078, a crater beta regression, approved
- :beta: "Update LLVM submodule" [rust#164254](https://github.com/rust-lang/rust/pull/164254)
  - Authored by nikic
  - Fixes a slew of issues: #164137, #163737, #163677, #163616, #163311 (all unsoundness and miscompilations of various kinds)
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23164254.3A.20beta-nominated/near/631240809), approved
- No stable nominations for `T-compiler` this time.

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

Note: last week we had a high number of regression reported, found in the beta crater run and by LLMs: many are still in triaging and [to be prioritized](https://github.com/rust-lang/rust/issues?q=is%3Aopen+is%3Aissue+label%3AI-prioritize).

### Short Summary

- [0 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [0 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [68 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [50 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 1 P-high, 0 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [0 P-critical, 1 P-high, 1 P-medium, 1 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 34 P-high, 100 P-medium, 28 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- [1.100 beta crater regression: test failures in 64+ crates with "No such file or directory"](https://github.com/rust-lang/rust/issues/164098)
  - Mostly a heads-up: T-cargo breaking change (originates in cargo#17258 and merged in rust#159857), mentioned here as it affects T-compiler
  - *Many* crates regressions, most will be accepted as breaking changes
  - [Zulip thread](https://rust-lang.zulipchat.com/#narrow/channel/245100-t-compiler.2Fprioritization.2Falerts/topic/.E2.9C.94.20.23164098.201.2E100.20beta.20crater.20regression.3A.20test.20failures.20in.2064.E2.80.A6/near/630643625)

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high stable regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- "miscompilation via engineered StableSourceFileId hash collisions" [rust#164348](https://github.com/rust-lang/rust/issues/164348)
  - Just reported, being investigated
- "struct's lifetime requirements can be bypassed via covariant field assignment" [rust#164250](https://github.com/rust-lang/rust/issues/164250)
  - ended up requiring immediate attention

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- "[ICE]: place local already assigned to" [rust#164207](https://github.com/rust-lang/rust/issues/164207)
  - [Zulip discussion](https://rust-lang.zulipchat.com/#narrow/channel/245100-t-compiler.2Fprioritization.2Falerts/topic/.E2.9C.94.20.23164207.20.5BICE.5D.3A.20place.20local.20already.20assigned.20to/near/631144918)
  - assessed that it's not too urgent ([comment](https://github.com/rust-lang/rust/issues/164207#issuecomment-6137685886)) but we have CIs failing (ex. @_**bjorn3** [added a workaround](https://github.com/rust-lang/rust/issues/164207#issuecomment-6142792836)). Assigned P-high even if it's just on nightly yet
  - What do you think?

## Performance logs

> [2026-10-11 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

No significant improvements or regressions this week. Most of the PRs marked as improvements had
a similar perf. result, which was caused by codegen noise in the measurements.

There were some nice wins for memory usage though, thanks to [#163915](https://github.com/rust-lang/rust/pull/163915) and especially [#163887](https://github.com/rust-lang/rust/pull/163887).

Triage done by **@Kobzol**.
Revision range: [cc9a14f7..7211ea59](https://perf.rust-lang.org/?start=cc9a14f721fac5226338c61dcec7d5ab785bde82&end=7211ea594cbf137ef6118b1752b959dea7cb9088&absolute=false&stat=instructions%3Au)

**Summary**:

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.6%]   | 73    |
| Regressions (secondary)  | 0.3%  | [0.1%, 1.4%]   | 57    |
| Improvements (primary)   | -0.3% | [-1.0%, -0.1%] | 21    |
| Improvements (secondary) | -0.3% | [-1.7%, -0.1%] | 28    |
| All  (primary)                 | 0.1%  | [-1.0%, 0.6%]  | 94    |


3 Regressions, 21 Improvements, 2 Mixed; 1 of them in rollups
27 artifact comparisons made in total

#### Regressions

[rustdoc] Fix how `Deref` items is handled. [#160915](https://github.com/rust-lang/rust/pull/160915) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ea137335b78829b4514bf1b4c16302f74fab8581&end=9d02933927a465d3257d0e6deb6d3743004b0bd2&stat=instructions:u)
Merged as part of rollup [#163842](https://github.com/rust-lang/rust/pull/163842)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.3% | [0.3%, 0.3%] | 1     |
| Regressions (secondary)  | 1.2% | [1.2%, 1.2%] | 1     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.3% | [0.3%, 0.3%] | 1     |

- One tiny regression on `eza`, and a 1.25% doc regression on `deref-sidebar-stress`. Given that this is a bugfix, I don't think that it requires further action.
- Marked as triaged.

Fix - const parameters rejected when identical [#162908](https://github.com/rust-lang/rust/pull/162908) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=69bccf03c4733f57482f9691456efcd80f86a5f6&end=5f8b748b33762cfe1fbf4d6239d83d3d00937dbd&stat=instructions:u)
Merged as part of rollup [#164052](https://github.com/rust-lang/rust/pull/164052)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.2% | [0.2%, 0.2%] | 3     |
| Regressions (secondary)  | 0.2% | [0.2%, 0.2%] | 1     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.2% | [0.2%, 0.2%] | 3     |

- As noted by khyperia: A small perf regression is to be expected when compiling code that frequently implements traits with const generics, as this PR implements a more expensive, thorough, and correct check for comparing trait vs. impl const generic parameters. The bitmaps crate is indeed full of these.
- Marked as triaged.

Replace `Unique` in `Box` with a `(NonNull, PhantomData)` wrapper [#162849](https://github.com/rust-lang/rust/pull/162849) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=6e4cba3380a6f9e1e4d7672e11e40372bf04e873&end=94045822ca063b9828b580f443c55d79a36a1858&stat=instructions:u)
Merged as part of rollup [#164117](https://github.com/rust-lang/rust/pull/164117)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.4% | [0.2%, 0.5%] | 3     |
| Regressions (secondary)  | -    | -            | 0     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.4% | [0.2%, 0.5%] | 3     |

- Tiny doc regressions on hyper and syn. Changes around `Box` almost always cause perf. perturbations, I don't think that there is more to do here.
- Marked as triaged.

#### Improvements

A lot improvements from rollups #163945 and #163957

- Remove `NonOwner` variant from `AstOwner` [#163887](https://github.com/rust-lang/rust/pull/163887) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=8d1a76430406c877b35d0b627e7f796dcf0dfeca&end=a4cb38baf2dc69c82336e30b0f954cb639d5cbdd&stat=instructions:u)
Merged as part of rollup [#163945](https://github.com/rust-lang/rust/pull/163945)
- even more `tests/crashes` migration for `-Znext-solver` [#163806](https://github.com/rust-lang/rust/pull/163806) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=169ad5547eab515e48d94cd179a4e114b32998cf&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Document the `rustc_on_unimplemented` attribute. [#163508](https://github.com/rust-lang/rust/pull/163508) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=0033ef035800c023ec2e2225bc04d9cecca25a9c&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Use `target_family = "wasm"` instead of `target_arch = "wasm32"` [#163794](https://github.com/rust-lang/rust/pull/163794) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=e5eb45199898f1c297d7ff47794d8b86470ed58b&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- use the type name instead of `Self` in constructor paths again [#163863](https://github.com/rust-lang/rust/pull/163863) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=8f3ba4bc4ce5d963793f62789eb1646f6db8b911&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Remove CLAUDE.md [#163864](https://github.com/rust-lang/rust/pull/163864) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=b9226751245e740d4f5b28bcde9e271a150a3869&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Add regression test for duplicated rustdoc search results between std and core [#163877](https://github.com/rust-lang/rust/pull/163877) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=6fc5104d9170986e808eed5ccab014b97210584d&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- On name resolution error in parameter list, suggest possible `const` typo and avoid unnecessary second error [#149753](https://github.com/rust-lang/rust/pull/149753) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=726796137a00138cbecc3eff8c48ad1f965e7345&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Oneshot `is_ready` [#152557](https://github.com/rust-lang/rust/pull/152557) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=e81d8bf5f34a0095142dbfca04e078d1caa6408f&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Stabilize `optimize` attribute [#157273](https://github.com/rust-lang/rust/pull/157273) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=aab12dfcc7e422d4d9b0d5affc36539437c0d3d4&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- peel_transparent_wrappers only works on non-1ZST [#162000](https://github.com/rust-lang/rust/pull/162000) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=04881d10bd4d078a841ab5541cd7c6d6620eff34&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- `unit` and `[1 x unit]` layouts are incompatible on big-endian targets [#163343](https://github.com/rust-lang/rust/pull/163343) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=90495a8792bd6e2376b10dcfc85ab8133d57eb74&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- perf:cache FFI safety results in improper_ctypes lint [#163348](https://github.com/rust-lang/rust/pull/163348) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=e5ce1f73a1c77d9b5b422987e463a9a1c6bb8912&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Move more `rustdoc-html` tests in the right location [#163768](https://github.com/rust-lang/rust/pull/163768) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=65cf92e86b4594c0ed002b3a4e77f98c9d785143&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- check is_indirect_first_projection when replacing in RefProp [#163778](https://github.com/rust-lang/rust/pull/163778) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=feb900bfc787a99640f2bfd658db3e3a0e021ebb&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- cg_llvm: Avoid `as_c_char_ptr` in several places [#163789](https://github.com/rust-lang/rust/pull/163789) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=039c207362cb5514336f6dd2db32c2d598846935&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Switch TLS implementation for wasi and bump SDK version to 34 [#163809](https://github.com/rust-lang/rust/pull/163809) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=8c1fed70e8b872f3c6441fe67ebacca42e8882fa&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- ci: update to PowerShell 7.6.6 [#163849](https://github.com/rust-lang/rust/pull/163849) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=e7b967ab024cdf34220e5ee6664ef11a8997f9b2&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- INSTALL.md: use UCRT64 instead of MINGW64 in MSYS2 section [#163869](https://github.com/rust-lang/rust/pull/163869) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=f49df6940e3b0140110d6dfecdc1618af5859f9e&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Add if-installed:auto:spellcheck to pre-push script [#163870](https://github.com/rust-lang/rust/pull/163870) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1d81eb4ad9cd207e3e638bd32b17ec4fce8412a6&end=d709ed93c5ff39ddc26745a31551ad347c5c7009&stat=instructions:u)
Merged as part of rollup [#163957](https://github.com/rust-lang/rust/pull/163957)
- Rollup of 8 pull requests [#164132](https://github.com/rust-lang/rust/pull/164132) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=6f5da406b56c2db6607202b63daee73aa8c61297&end=7211ea594cbf137ef6118b1752b959dea7cb9088&stat=instructions:u)

#### Mixed

Upgrade `thin-vec` to 0.2.21, including fix for `.collect()` capacity [#163959](https://github.com/rust-lang/rust/pull/163959) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=65efa194201c67ba29b7384255a534d61c2aa3cb&end=ae0fe511b15ab760d7e963b13389d1bc2ab42b18&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.3%]   | 2     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.2%, -0.1%] | 5     |
| All  (primary)                 | 0.2%  | [0.1%, 0.3%]   | 2     |

- Dependency update, so not much to do here, but the perf. result is a wash anyway.
- Marked as triaged.

Shrink MIR basic-block statement vectors to fit before caching them [#163915](https://github.com/rust-lang/rust/pull/163915) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=76c90957b7e422c4b9c45192b0197214d7de5a54&end=69bccf03c4733f57482f9691456efcd80f86a5f6&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.1%  | [0.1%, 0.2%]   | 6     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.3%]   | 10    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.1%] | 3     |
| All  (primary)                 | 0.1%  | [0.1%, 0.2%]   | 6     |

- The main goal here was reducing memory usage, and there are some nice [max RSS wins](https://perf.rust-lang.org/compare.html?start=76c90957b7e422c4b9c45192b0197214d7de5a54&end=69bccf03c4733f57482f9691456efcd80f86a5f6&stat=max-rss). There seems to be a genuine tiny regression across the board in `check` builds, but those were [expected](https://github.com/rust-lang/rust/pull/163915#issuecomment-6031627305).
- Already triaged by Josh Triplett.

## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated issues this time.

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "support passing `i128` to assembly on `aarch64`" [rust#154342](https://github.com/rust-lang/rust/pull/154342) (last review activity: 5 months ago)
  - cc @**Amanieu d'Antras**
- "Fix variable deallocation order in panic unwinding paths" [rust#149435](https://github.com/rust-lang/rust/pull/149435) (last review activity: 3 months ago)
  - cc @**cjgillot** maybe ?
- "fix unused_braces suggestion for wildcard assignment" [rust#158011](https://github.com/rust-lang/rust/pull/158011) (last review activity: 3 months ago)
  - cc: @TaKO8Ki
- "Fix for implementing copy and drop trait for free alias types" [rust#158707](https://github.com/rust-lang/rust/pull/158707) (last review activity: 3 months ago)
  - cc @**León Orell Liehr (fmease)**
- "Remove a buggy cast from CheckEnums" [rust#159447](https://github.com/rust-lang/rust/pull/159447) (last review activity: 2 months ago)
  - cc @**scottmcm**

Next meetings' agenda draft: [hackmd link](https://hackmd.io/6sCraY4mR6a2dpUpb6A1VQ)
