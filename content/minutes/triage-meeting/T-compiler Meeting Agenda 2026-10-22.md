---
tags: weekly, rustc
type: docs
note_id: 6sCraY4mR6a2dpUpb6A1VQ
---

# T-compiler Meeting Agenda 2026-10-22

## Announcements

- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086))

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - None at this time

- Old MCPs (not seconded, take a look)
  - "`{cwd}` placeholder in --remap-path-prefix" [compiler-team#998](https://github.com/rust-lang/compiler-team/issues/998) ([Zulip](@rustbot label +major-change +T-compiler)) (last review activity: 4 months ago)
  - "Add testing for lint machinery at runtime" [compiler-team#1004](https://github.com/rust-lang/compiler-team/issues/1004) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20testing.20for.20lint.20machinery.20at.20runtime.20compiler-team.231004/with/605447442)) (last review activity: 3 months ago)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 3 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 2 months ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: about 27 days ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: about 27 days ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: about 27 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [emit fake reads for indexing after every bounds-check (rust#161857)](https://github.com/rust-lang/rust/pull/161857#issuecomment-6063306787)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - no pending concerns
  - merge: [s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers (rust#163315)](https://github.com/rust-lang/rust/pull/163315#issuecomment-6195793268)
    - @_**|116266** @_**|124288** @_**|116107** @_**|370197** @_**|343125**
    - no pending concerns
  - merge: [Stabilization of the `documentation` scope in `rustc` (rust#163896)](https://github.com/rust-lang/rust/issues/163896#issuecomment-6023029407)
    - @_**|116266** @_**|116107** @_**|116122** @_**|343125**
    - no pending concerns
  - merge: [debugger: stabilize trim-paths unremap file loading (rust#163910)](https://github.com/rust-lang/rust/pull/163910#issuecomment-6046325374)
    - @**|116266** @**|125250** @**|116107** @**|119031** @**|370197** @**|343125**
    - See [comment](https://rust-lang.zulipchat.com/#narrow/channel/238009-t-compiler.2Fmeetings/topic/.5Bweekly.5D.202026-10-15/near/633758252), would be nice to get it approved so that it goes hand in hand with Cargo's `profile.trim-paths` setting (cargo#17488)
    - no pending concerns
  - merge: [put guards' fake reads in the failure block and only put necessary fake reads in the success block (rust#163948)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6063423617)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - concerns: [details-and-motivation (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801) [complexity (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801)

- Things in FCP (make sure you're good with it)
  - "Proposal for Adapt Stack Protector for Rust" [compiler-team#841](https://github.com/rust-lang/compiler-team/issues/841) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/.28My.20major.20change.20proposal.29.20compiler-team.23841))
    - concern: [impl-at-mir-level](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [lose-debuginfo-data](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [inhibit-opts](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Add support for `annotate-snippets`'s `no-graphics` output format" [compiler-team#1045](https://github.com/rust-lang/compiler-team/issues/1045) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20support.20for.20.60annotate-snippets.60.27s.20.60n.E2.80.A6.20compiler-team.231045/with/633181613))
  - "Implement `Fn` traits for safe functions of any ABI" [rust#160186](https://github.com/rust-lang/rust/pull/160186)
  - "stabilize `-Znext-solver=globally`" [rust#164209](https://github.com/rust-lang/rust/pull/164209)
  - "Add mdBook team processes" [rust-forge#1095](https://github.com/rust-lang/rust-forge/pull/1095)

- Accepted MCPs
  - "MCP: Add -Zasync-panic for binary size" [compiler-team#1016](https://github.com/rust-lang/compiler-team/issues/1016) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/MCP.3A.20Add.20-Zasync-panic.20for.20binary.20size.20compiler-team.231016/with/611239381))
  - "Upstreaming BorrowSanitizer Experimentally in Nightly Rust" [compiler-team#1041](https://github.com/rust-lang/compiler-team/issues/1041) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Upstreaming.20BorrowSanitizer.20Experimental.E2.80.A6.20compiler-team.231041/with/627894945))
  - "Move `hir::Param`s from `Body` of functions to `FnDecl`." [compiler-team#1044](https://github.com/rust-lang/compiler-team/issues/1044) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Move.20.60hir.3A.3AParam.60s.20from.20.60Body.60.20of.20functi.E2.80.A6.20compiler-team.231044/with/629209631))

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 4 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 2 months ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
  - "Query `git` state to get information on a currently ongoing rebase when encountering conflict markers" [compiler-team#955](https://github.com/rust-lang/compiler-team/issues/955) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Query.20.60git.60.20state.20to.20get.20information.20on.20a.E2.80.A6.20compiler-team.23955)) (last review activity: 8 months ago)
    - concern: [not worth the complexity](https://github.com/rust-lang/compiler-team/issues/955#issuecomment-3684138445)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 3 months ago)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)

- Finalized FCPs (disposition merge)
  - [T-types] "borrowck dataflow: respect borrow shallowness when killing borrows that conflict with assignments" [rust#160902](https://github.com/rust-lang/rust/pull/160902)
  - [T-compiler] "tier 3 target policy: target CPU and features must be supported by upstream backend" [rust#162840](https://github.com/rust-lang/rust/pull/162840)
  - [T-compiler] "Stabilize `-Zembed-metadata`" [rust#163436](https://github.com/rust-lang/rust/pull/163436)

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- :beta: "handle higher-ranked preds in imperfect derives diagnostic" [rust#164383](https://github.com/rust-lang/rust/pull/164383)
  - Authored by sjwang05, reviewed by @_**Esteban Küber**
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23164383.3A.20beta-nominated/near/633727867)
  - Fixes #164376, a crater run diag regression
  - merged and nominated by reviewer yesterday, I think it's a good one to backport. Other opinions?
<!--
@**triagebot** backport accept beta 164383
@**triagebot** backport decline beta 164383
-->
- :beta: "Add a fallback for `-static-pie` missing CRT objects" [rust#164451](https://github.com/rust-lang/rust/pull/164451)
  - Authored by cuviper
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23164451.3A.20beta-nominated/near/632426123), approved
- No stable nominations for `T-compiler` this time.
- "Update to LLVM 23.1.4 by nikic · Pull Request #164743 · rust-lang/rust" [#](https://github.com/rust-lang/rust/pull/164743)
  - Fixes a number of issues #163728, #164222, #164298, #164536
  - took the liberty of straight approving it

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [0 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [0 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [73 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [55 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 1 P-high, 0 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [0 P-critical, 0 P-high, 4 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 39 P-high, 100 P-medium, 28 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- No `P-critical` issues for `T-compiler` this time.

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- "1.100 beta regressions involving build scripts" [rust#164082](https://github.com/rust-lang/rust/issues/164082)
  - Expected regressions to the upcoming cargo build dir layout v2 (#164098)

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- No unassigned `P-high` nightly regressions this time.

## Performance logs

> [2026-10-20 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

A week dominated by changes of small magnitude. However, a number of
improvements landed that results in an overall average improvement of 1.4%,
which is a quite nice to see.

Triage done by **@simulacrum**.
Revision range: [7211ea59..bd4c6cc4](https://perf.rust-lang.org/?start=7211ea594cbf137ef6118b1752b959dea7cb9088&end=bd4c6cc4aeef0eb9919c6f73c1e690677e9c6b38&absolute=false&stat=instructions%3Au)

**Summary**:

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | 0.8%  | [0.3%, 1.4%]    | 13    |
| Regressions (secondary)  | 1.2%  | [0.3%, 2.3%]    | 18    |
| Improvements (primary)   | -1.5% | [-4.5%, -0.2%]  | 276   |
| Improvements (secondary) | -1.5% | [-12.2%, -0.2%] | 297   |
| All  (primary)                 | -1.4% | [-4.5%, 1.4%]   | 289   |

6 Regressions, 9 Improvements, 8 Mixed; 0 of them in rollups
43 artifact comparisons made in total

#### Regressions

vectorized vec::dedup  pre-scan [#162810](https://github.com/rust-lang/rust/pull/162810) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=03cbd412d98691c83227b65eddadb7b01db4a190&end=e23071e1b19191e114c7634dc42df288eaa1c717&stat=instructions:u)
Merged as part of rollup [#164187](https://github.com/rust-lang/rust/pull/164187)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.5% | [0.4%, 0.6%] | 2     |
| Regressions (secondary)  | 0.3% | [0.2%, 0.3%] | 5     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.5% | [0.4%, 0.6%] | 2     |

The regressions seem potentially real, but I don't think there's much to do
here. This kind of optimization seems likely to produce somewhat mixed
results and I don't think iterating on it is too useful.

Support function args const generics [#162727](https://github.com/rust-lang/rust/pull/162727) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2d37576c3d7134aa2d5c2f2396712a8b4a38ef6f&end=91a47b5165bdecfa3de046b07541c0e0a72596f1&stat=instructions:u)
Merged as part of rollup [#164285](https://github.com/rust-lang/rust/pull/164285)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.3%]   | 4     |
| Regressions (secondary)  | 0.3%  | [0.1%, 0.6%]   | 11    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.3% | [-0.3%, -0.3%] | 1     |
| All  (primary)                 | 0.2%  | [0.1%, 0.3%]   | 4     |

Seems pretty expected that a new feature across these data structures -- I
don't think there's likely to be much follow up warranted here.

Abby: use a smallvec for `And`/`Or` constraints [#164314](https://github.com/rust-lang/rust/pull/164314) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=8a9dd7abdf013ec10cfeaaa3685feba18ef1c90c&end=b54a26983f7c569d772854bc3d7959f78e54721e&stat=instructions:u)
Merged as part of rollup [#164355](https://github.com/rust-lang/rust/pull/164355)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.1% | [0.1%, 0.1%] | 1     |
| Regressions (secondary)  | 0.3% | [0.2%, 0.4%] | 7     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.1% | [0.1%, 0.1%] | 1     |

Given the [pre-merge](https://github.com/rust-lang/rust/pull/164314#issuecomment-6179711075)
results were neutral to positive, I'm inclined to say that follow up here
doesn't make sense. The regressions generally look like they might be just a
little outside the normal noise floor as well, so not super significant.

Output remapped paths in rustdoc JSON with the `documentation` scope [#164278](https://github.com/rust-lang/rust/pull/164278) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=8a9dd7abdf013ec10cfeaaa3685feba18ef1c90c&end=0189fb44a3fde041998da63eb4fc457989d76204&stat=instructions:u)
Merged as part of rollup [#164355](https://github.com/rust-lang/rust/pull/164355)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.4% | [0.2%, 0.8%] | 10    |
| Regressions (secondary)  | 0.4% | [0.1%, 0.8%] | 6     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.4% | [0.2%, 0.8%] | 10    |

Likely expected regression from a correctness / feature improvement to rustdoc.

rustdoc: add disambiguators for identically named method in sidebar [#162778](https://github.com/rust-lang/rust/pull/162778) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=3e014ee7cfe452be04a6b454cfb965ea3507e217&end=7278160748b23ee64190042cc8ba8ef2fd45dfcd&stat=instructions:u)
Merged as part of rollup [#164418](https://github.com/rust-lang/rust/pull/164418)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 2.4% | [2.4%, 2.4%] | 1     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

Regression is real and persists, but limited to just one doc scenario and seems
likely expected from disambiguating methods in the sidebar (more work to do,
probably slightly more output).

avoid exporting non-instantiable mono items [#164346](https://github.com/rust-lang/rust/pull/164346) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b26b4e75de6aac63fc6beeecebad5b3a5f84d2a4&end=702ef8923e6fb44eca78b32529e32ce9b69c3efc&stat=instructions:u)
Merged as part of rollup [#164575](https://github.com/rust-lang/rust/pull/164575)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.2% | [0.1%, 0.2%] | 4     |
| Regressions (secondary)  | 0.2% | [0.2%, 0.2%] | 2     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.2% | [0.1%, 0.2%] | 4     |

Asked on the PR whether the intent is for this to be a compiler perf
optimization, or if there's some other goal we're aiming to address, given that
it looks like a (small) perf regression right now.

#### Improvements

- fast path for BTreeMap::Iter::next [#163521](https://github.com/rust-lang/rust/pull/163521) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=66b293448b9b4b4cd5605054b386642db28c8fb2&end=0e75b0b0e6fe097f388bc49c80cf7fb2b7aa9f1a&stat=instructions:u)
- cg_gcc subtree sync [#164195](https://github.com/rust-lang/rust/pull/164195) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=34ca1dfc0e425a261707a6491a4eb45d58a97d38&end=0093837afdf14ec7069c81da19cd51ed7d3476d9&stat=instructions:u)
- Treat union fields as aliasing each other in value_analysis [#163425](https://github.com/rust-lang/rust/pull/163425) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d64de46d0aab619b69efe68a99d43d11434b6924&end=e89ad7274363e58179342dcf2bf96e10cd2c72dc&stat=instructions:u)
Merged as part of rollup [#164224](https://github.com/rust-lang/rust/pull/164224)
- Avoid cloning impl trait AST nodes in late resolution [#164074](https://github.com/rust-lang/rust/pull/164074) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d64de46d0aab619b69efe68a99d43d11434b6924&end=c5438cd101b090557df8d0243db47bf30a5be12c&stat=instructions:u)
Merged as part of rollup [#164224](https://github.com/rust-lang/rust/pull/164224)
- Implement `clone_from` for `BorrowckDomain` [#164089](https://github.com/rust-lang/rust/pull/164089) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d64de46d0aab619b69efe68a99d43d11434b6924&end=078dd24f1a32e3e47010e7c0b0e796621c031e7a&stat=instructions:u)
Merged as part of rollup [#164224](https://github.com/rust-lang/rust/pull/164224)
- Move `fully_perform` early return earlier [#164236](https://github.com/rust-lang/rust/pull/164236) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2d37576c3d7134aa2d5c2f2396712a8b4a38ef6f&end=2539b7d6371164c1960c53b7c13a4f56e8123d0d&stat=instructions:u)
Merged as part of rollup [#164285](https://github.com/rust-lang/rust/pull/164285)
- Document zero-sized allocations properly for `Box` and `Vec` [#163230](https://github.com/rust-lang/rust/pull/163230) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f6c1107f8be13e48465e12c0fd26e6a39fe18e4f&end=47ef034d3eba65e4bd64d56e1519b1527d5fc71c&stat=instructions:u)
Merged as part of rollup [#164322](https://github.com/rust-lang/rust/pull/164322)
- Clippy subtree update [#164358](https://github.com/rust-lang/rust/pull/164358) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=56df4595f93c41b7d956612e6211f9a274cc6a5d&end=4ebd258257737d5b7635c116fa7d281627a7e937&stat=instructions:u)
- c-variadic: support ppcf128 [#164004](https://github.com/rust-lang/rust/pull/164004) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=8006091eb71ae7d9e9bccb66c6122c9d68af4466&end=02fb0a16311c3411fa373627706da085cd8fbd3c&stat=instructions:u)

#### Mixed

directly deallocates the nodes instead of traversing every element when BTreemap dropping [#162931](https://github.com/rust-lang/rust/pull/162931) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=03cbd412d98691c83227b65eddadb7b01db4a190&end=968e7b140405135b25f3956f5d46fdcb9462533b&stat=instructions:u)
Merged as part of rollup [#164187](https://github.com/rust-lang/rust/pull/164187)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.9%  | [0.4%, 1.4%]   | 7     |
| Regressions (secondary)  | 0.9%  | [0.9%, 0.9%]   | 1     |
| Improvements (primary)   | -0.4% | [-0.6%, -0.3%] | 5     |
| Improvements (secondary) | -0.3% | [-0.5%, -0.1%] | 5     |
| All  (primary)                 | 0.3%  | [-0.6%, 1.4%]  | 12    |

Results are mixed but are dominated by opt benchmarks, which to me suggests it
may be more about LLVM optimizations (either doing more or having to do more,
haven't looked at the diff in detail), rather than necessarily slower code. I
don't think there's that much BTreeMap usage in the compiler itself either.

My sense is that there's not a need for follow up here.

New solver opts for `diesel` [#163981](https://github.com/rust-lang/rust/pull/163981) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b5427502dab50cb27d9327d2893ddf2337dd4388&end=bc8e72c9fd61a8224033a704e951b9d31c2d1567&stat=instructions:u)
Merged as part of rollup [#164193](https://github.com/rust-lang/rust/pull/164193)

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | 0.3%  | [0.2%, 0.6%]    | 4     |
| Regressions (secondary)  | 0.3%  | [0.1%, 0.7%]    | 7     |
| Improvements (primary)   | -0.2% | [-0.5%, -0.1%]  | 7     |
| Improvements (secondary) | -1.5% | [-11.1%, -0.1%] | 36    |
| All  (primary)                 | -0.0% | [-0.5%, 0.6%]   | 11    |

> The perf results show big wins for diesel and smaller wins for some other
> benchmarks, including some new solver ones. There are very small regressions
> on helloworld and a couple of other very short-running benchmarks due to
> preinterning more values at startup. I already tweaked the amount of
> interning to get a good balance here; I think a tiny bit of red is worth it
> for the additional green on the new solver benchmarks.

- per [nnethercote@](https://github.com/rust-lang/rust/pull/163981#issuecomment-6068269371)

Reserve more capacity for Symbol interner [#164150](https://github.com/rust-lang/rust/pull/164150) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d64de46d0aab619b69efe68a99d43d11434b6924&end=19d761cb1249642291660234ddd6f64645c58946&stat=instructions:u)
Merged as part of rollup [#164224](https://github.com/rust-lang/rust/pull/164224)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.9%  | [0.7%, 1.1%]   | 2     |
| Improvements (primary)   | -0.4% | [-0.7%, -0.2%] | 10    |
| Improvements (secondary) | -0.7% | [-4.4%, -0.1%] | 90    |
| All  (primary)                 | -0.4% | [-0.7%, -0.2%] | 10    |

From pre-merge results:

> Also, the regression in coercions is something unrelated based on the cachegrind diff, so I think that's just noise.

(https://github.com/rust-lang/rust/pull/164150#issuecomment-6122178027)

Post-merge results are also noted as being likely more green than they really should be:

> part of the result looks like the get_module_children noise again (see [here](https://rust-lang.zulipchat.com/#narrow/channel/247081-t-compiler.2Fperformance/topic/Suspiciously.20positive.20results.20.28noise.20in.20get_module_children.29/with/630236491)).

(https://github.com/rust-lang/rust/pull/164150#issuecomment-6141781268)

In general this seems fine, leaving triaged.

don't drop `AnyOpaqueHasInferAsHidden` when merging with `OpaqueInStorageOrAnyOpaqueHasInferAsHidden` [#164173](https://github.com/rust-lang/rust/pull/164173) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=91e426a0518d5bb3672330c5238ccda6fd26fb54&end=01251c42e315f1860208440e1c1ba92063d551da&stat=instructions:u)
Merged as part of rollup [#164256](https://github.com/rust-lang/rust/pull/164256)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 2.0%  | [1.8%, 2.1%]   | 3     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.2%] | 1     |
| All  (primary)                 | -     | -              | 0     |

This is a correctness fix per [this comment](https://github.com/rust-lang/rust/pull/164173#issuecomment-6126467921),
and sounds like it's expected to cause a bit more work in some cases. So
results are as-expected.

Overhaul span compression [#163857](https://github.com/rust-lang/rust/pull/163857) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=dc4a7c12eb7ada0fbf1c3f19dc6eccd27ca1e3f7&end=1e1669960262eb54461f7fc6b721e0fae47821f6&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 1.0%  | [0.5%, 1.8%]   | 16    |
| Improvements (primary)   | -1.0% | [-3.9%, -0.2%] | 239   |
| Improvements (secondary) | -0.9% | [-5.5%, -0.1%] | 176   |
| All  (primary)                 | -1.0% | [-3.9%, -0.2%] | 239   |

In general this is pretty much just a win. The regressions are all in the
`coercions` benchmark. I asked on PR if we understand what is special about
coercions vs. other benchmarks.

port lint attributes [#162811](https://github.com/rust-lang/rust/pull/162811) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1e1669960262eb54461f7fc6b721e0fae47821f6&end=822182db4c4a1827256881d8c7aa685f0bcf2b11&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.2%, 0.2%]   | 6     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 20    |
| Improvements (primary)   | -0.2% | [-0.4%, -0.1%] | 40    |
| Improvements (secondary) | -0.2% | [-0.4%, -0.1%] | 10    |
| All  (primary)                 | -0.2% | [-0.4%, 0.2%]  | 46    |

A few relatively small regressions. I believe these are generally expected for
attribute migrations and the improvements outweigh regressions on average.
Already marked as triaged.

move `BoundVarReplacer` into rustc_type_ir [#164040](https://github.com/rust-lang/rust/pull/164040) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=822182db4c4a1827256881d8c7aa685f0bcf2b11&end=ac815dedf54736716de64795697996c28951b774&stat=instructions:u)
Merged as part of rollup [#164280](https://github.com/rust-lang/rust/pull/164280)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.5%  | [0.5%, 0.5%]   | 1     |
| Regressions (secondary)  | 0.4%  | [0.4%, 0.4%]   | 1     |
| Improvements (primary)   | -0.3% | [-0.5%, -0.2%] | 7     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.2%] | 2     |
| All  (primary)                 | -0.2% | [-0.5%, 0.5%]  | 8     |

It looks like this is part of ongoing type_ir refactoring/movement, so not
really expecting particular followup. The changes are on-average an improvement
but generally small and mixed, unclear that there's any real signal here.

perf: drop error in `unwrap_failed` instead of `unwrap` [#164059](https://github.com/rust-lang/rust/pull/164059) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2d37576c3d7134aa2d5c2f2396712a8b4a38ef6f&end=6df81ab95af27b1fee1b958c88b432fdcd779a22&stat=instructions:u)
Merged as part of rollup [#164285](https://github.com/rust-lang/rust/pull/164285)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.9%  | [0.6%, 1.2%]   | 3     |
| Regressions (secondary)  | 0.7%  | [0.6%, 0.8%]   | 2     |
| Improvements (primary)   | -0.3% | [-1.5%, -0.1%] | 81    |
| Improvements (secondary) | -0.3% | [-0.8%, -0.1%] | 38    |
| All  (primary)                 | -0.2% | [-1.5%, 1.2%]  | 84    |

This is overall a perf improvement, though the wins are relatively small. The
PR author reports code size and MIR-inlining benefits, though perf's binaries
don't show a meaningful binary size change (averaging all benchmarks, a +0.05%
regression). It's probably a fairly situation-dependent improvement. I don't
think any follow-up is really needed.


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- "s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers" [rust#163315](https://github.com/rust-lang/rust/pull/163315)
  - nominated by @**RalfJ** in [comment](https://github.com/rust-lang/rust/pull/163315#event-33347698620)
  - Ask if T-compiler is ok to change the meaning of Cforce-frame-pointers ([comment](https://github.com/rust-lang/rust/pull/163315#issuecomment-6195791724)) for that compile target
- "Change `column!()` macro guarantees" [rust#164645](https://github.com/rust-lang/rust/pull/164645)
  - nominated by @_**Clar Fon**, FIY for T-compiler ([comment](https://github.com/rust-lang/rust/pull/164645#issuecomment-6295694258)):
    > [nominated so that they] can be aware of libs' general mentality here that this is a compiler issue, not a libs issue. Compiler diagnostic positions are not stable, and libs' opinion is the stability of this macro should be tied to the compiler diagnostics instead.

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "MC/DC Coverage re-introduction (1/3): THIR data gathering" [rust#161222](https://github.com/rust-lang/rust/pull/161222) (last review activity: 2 months ago)
- "MC/DC Coverage re-introduction (2/3): MIR instrumentation" [rust#161223](https://github.com/rust-lang/rust/pull/161223) (last review activity: 2 months ago)
- "MC/DC Coverage re-introduction (3/3): Codegen" [rust#161224](https://github.com/rust-lang/rust/pull/161224) (last review activity: 2 months ago)
  - I was looking at this series of patches. I am not sure how do we feel about them. @_**Zalathar** left a [review](https://github.com/rust-lang/rust/pull/161222#issuecomment-5404433294) about how they are not ideal
  - cc @**davidtwco** as project goal owner (IIUC)
- "[PAC] FPTR_TYPE_DISCR in ABI Version (3/8)" [rust#159075](https://github.com/rust-lang/rust/pull/159075) (last review activity: 2 months ago)
  - cc @**davidtwco** as [[https://goals.rust-lang.org/2026/aarch64_pointer_authentication_pauthtest.html][goal owner]]: same for #159084, #159086, #159081



Next meetings' agenda draft: [hackmd link](https://hackmd.io/f54vLddjTGmqKiecft0mmQ)
