---
tags: weekly, rustc
type: docs
note_id: ZrnXyqK9SRyy4kRJRbxwsw
---

# T-compiler Meeting Agenda 2026-11-05

## Announcements

- Rust stable 1.100 next week, on Friday branching main->beta-next
- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - No new proposals this time.

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - None at this time

- Old MCPs (not seconded, take a look)
  - "Query `git` state to get information on a currently ongoing rebase when encountering conflict markers" [compiler-team#955](https://github.com/rust-lang/compiler-team/issues/955) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Query.20.60git.60.20state.20to.20get.20information.20on.20a.E2.80.A6.20compiler-team.23955)) (last review activity: 9 months ago)
    - concern: [not worth the complexity](https://github.com/rust-lang/compiler-team/issues/955#issuecomment-3684138445)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 4 months ago)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 3 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 3 months ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: about 41 days ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: about 41 days ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: about 41 days ago)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086)) (last review activity: about 13 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [emit fake reads for indexing after every bounds-check (rust#161857)](https://github.com/rust-lang/rust/pull/161857#issuecomment-6063306787)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - no pending concerns
  - merge: [Stabilization of the `documentation` scope in `rustc` (rust#163896)](https://github.com/rust-lang/rust/issues/163896#issuecomment-6023029407)
    - @_**|116266** @_**|116107** @_**|343125**
    - no pending concerns
  - merge: [debugger: stabilize trim-paths unremap file loading (rust#163910)](https://github.com/rust-lang/rust/pull/163910#issuecomment-6046325374)
    - @**|116266** @**|116107** @**|370197** @**|343125**
    - Hello mentioned people, please have a look at that, it would be nice to ship with cargo (see [comment](https://rust-lang.zulipchat.com/#narrow/channel/238009-t-compiler.2Fmeetings/topic/.5Bweekly.5D.202026-10-15/near/633758252))
  - merge: [put guards' fake reads in the failure block and only put necessary fake reads in the success block (rust#163948)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6063423617)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - concerns: [details-and-motivation (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801) [complexity (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801)

- Things in FCP (make sure you're good with it)
  - "Proposal for Adapt Stack Protector for Rust" [compiler-team#841](https://github.com/rust-lang/compiler-team/issues/841) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/.28My.20major.20change.20proposal.29.20compiler-team.23841))
    - concern: [inhibit-opts](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [impl-at-mir-level](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [lose-debuginfo-data](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add testing for lint machinery at runtime" [compiler-team#1004](https://github.com/rust-lang/compiler-team/issues/1004) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20testing.20for.20lint.20machinery.20at.20runtime.20compiler-team.231004/with/605447442))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Add bootstrap tool to analyze compiler tests code coverage" [compiler-team#1047](https://github.com/rust-lang/compiler-team/issues/1047) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20code.20coverage.20tool.20compiler-team.231047/with/634241800))
  - "s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers" [rust#163315](https://github.com/rust-lang/rust/pull/163315)
  - "lexer: Update to Unicode 18" [rust#165289](https://github.com/rust-lang/rust/pull/165289)

- Accepted MCPs
  - "Add support for `annotate-snippets`'s `no-graphics` output format" [compiler-team#1045](https://github.com/rust-lang/compiler-team/issues/1045) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20support.20for.20.60annotate-snippets.60.27s.20.60n.E2.80.A6.20compiler-team.231045/with/633181613))

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 5 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 2 months ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)

- Finalized FCPs (disposition merge)
  - No new finished FCP (disposition merge) this time.

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- "fix unsoundness when compiling `[diverging\_const; 0]`" [rust#165416](https://github.com/rust-lang/rust/pull/165416)
  - ([Zulip discussion](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23165416.3A.20beta-nominated/near/637239047)) Was approved but probably it makese sense to revert the decision
- "fix unsoundness when compiling `[diverging_const; _]`" [rust#165497](https://github.com/rust-lang/rust/pull/165497)
  - Waffle submitted a patch after Boxy's review, but tbh feels rushed (see [discussion](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23165497.3A.20beta-nominated/near/637798124))
  - in favor to decline
- "[beta] Revert "riscv: stabilize 'd' and 'f' target features" [rust#165333](https://github.com/rust-lang/rust/pull/165333)
  - approved
- "Update LLVM submodule" [rust#165133](https://github.com/rust-lang/rust/pull/165133)
  - approved
- "Update to LLVM 23.1.4" [rust#164743](https://github.com/rust-lang/rust/pull/164743)
  - approved
- "Fix ICE in prelude edition lint by oli-obk · Pull Request #165129 · rust-lang/rust" [rust#165129](https://github.com/rust-lang/rust/pull/165129)
  - approved
- "Gate `z` inline asm template modifier" [rust#165083](https://github.com/rust-lang/rust/pull/165083)
  - approved
- "handle higher-ranked preds in imperfect derives diagnostic" [rust#164383](https://github.com/rust-lang/rust/pull/164383)
  - approved
- "Add a fallback for `-static-pie` missing CRT objects" [rust#164451](https://github.com/rust-lang/rust/pull/164451)
  - approved
- "Fix the floating point clobbers of RISC-V `clobber_abi`" [rust#163839](https://github.com/rust-lang/rust/pull/163839)
  - ([zulip discussion](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23163839.3A.20beta-nominated/near/629348685)): declined

- No stable nominations for `T-compiler` this time.


## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [0 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [0 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [74 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [54 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 0 P-high, 0 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [1 P-critical, 0 P-high, 3 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 38 P-high, 100 P-medium, 29 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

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

> [2026-11-02 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

This week a 0.4% increase in instructions is traded for a 33% reduction in `rmeta` size on some real benchmarks.
Even with that regression, this week's average is still very positive thanks to a refactoring around `AttrTokenStream`,
by using `Symbol`s instead of `String`s in the lint infrastructure,
and by avoiding an extra AST walk for lang item collection, among other things.
A lot of noise this week, which is mostly caused by two large rollups whose base PR was noise.

Triage done by **@JonathanBrouwer**.
Revision range: [019b59d8..4c46afa6](https://perf.rust-lang.org/?start=019b59d8101bb3e141f1b880684747b4217beeb6&end=4c46afa63688fb473618f9b3553d70b0c15a88eb&absolute=false&stat=instructions%3Au)

**Summary**:

|     (instructions:u)     | mean  |      range      | count |
|:------------------------:|:-----:|:---------------:|:-----:|
|  Regressions (primary)   | 0.7%  |  [0.2%, 4.0%]   |  19   |
| Regressions (secondary)  | 1.0%  |  [0.1%, 2.6%]   |  66   |
|  Improvements (primary)  | -0.7% | [-5.3%, -0.2%]  |  238  |
| Improvements (secondary) | -3.1% | [-59.8%, -0.0%] |  170  |
|      All  (primary)      | -0.6% |  [-5.3%, 4.0%]  |  257  |

3 Regressions, 11 Improvements, 27 Mixed; 2 of them in rollups
195 artifact comparisons made in total

#### Regressions

Unstably introduce MVP edition migration lint `unmarked_unchecked_type_aliases` together with bikeshed attribute `#[rustc_unchecked_type_alias]` [#164766](https://github.com/rust-lang/rust/pull/164766) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=96a18bf5ffa2b24f9cf3d1c731a9eb121c1acad9&end=f568e353baf2c7666789b3ec7211d43fe326151d&stat=instructions:u)
Merged as part of rollup [#165151](https://github.com/rust-lang/rust/pull/165151)

|     (instructions:u)     | mean |    range     | count |
|:------------------------:|:----:|:------------:|:-----:|
|  Regressions (primary)   | 0.2% | [0.2%, 0.2%] |  11   |
| Regressions (secondary)  | 0.1% | [0.1%, 0.1%] |   3   |
|  Improvements (primary)  |  -   |      -       |   0   |
| Improvements (secondary) |  -   |      -       |   0   |
|      All  (primary)      | 0.2% | [0.2%, 0.2%] |  11   |

This is a new lint, so some performance regressions could be expected.
The regressions seems to be mostly in attributes though, which is unexpected.
I tried a fix here: https://github.com/rust-lang/rust/pull/165395

MIR move elimination [1.5/6]: Ensure ZSTs are always initialized [#163359](https://github.com/rust-lang/rust/pull/163359) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f9ceb4a4d45a471eed7bd8c40dddb7c38e749e21&end=c00686cd30dfffda3bc72295583573b85d4bc6f0&stat=instructions:u)
Merged as part of rollup [#165244](https://github.com/rust-lang/rust/pull/165244)

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   | 0.8%  |  [0.2%, 4.2%]  |  13   |
| Regressions (secondary)  | 0.4%  |  [0.0%, 2.6%]  |  19   |
|  Improvements (primary)  | -0.4% | [-0.6%, -0.2%] |   2   |
| Improvements (secondary) | -0.6% | [-0.6%, -0.6%] |   1   |
|      All  (primary)      | 0.7%  | [-0.6%, 4.2%]  |  15   |

The performance regressions were expected before merge, but not explicitly addressed by the author.
I've asked them to clarify what causes the regressions.

Use adaptive sparse encoding for metadata tables [#164484](https://github.com/rust-lang/rust/pull/164484) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f9ceb4a4d45a471eed7bd8c40dddb7c38e749e21&end=e9522e30768ebf0b779e27bfe172b8c48426ab0c&stat=instructions:u)
Merged as part of rollup [#165244](https://github.com/rust-lang/rust/pull/165244)

|     (instructions:u)     | mean |    range     | count |
|:------------------------:|:----:|:------------:|:-----:|
|  Regressions (primary)   | 0.4% | [0.1%, 2.2%] |  74   |
| Regressions (secondary)  | 0.9% | [0.0%, 2.2%] |  89   |
|  Improvements (primary)  |  -   |      -       |   0   |
| Improvements (secondary) |  -   |      -       |   0   |
|      All  (primary)      | 0.4% | [0.1%, 2.2%] |  74   |

This increased instructions counts a bit but greatly decreased metadata size and also reduced max-rss. Cycles and wall-time were neutral.
To be precise, a 0.4% increase in instructions is traded for a 33% reduction in `rmeta` size on some real benchmarks.
We decided before merging that this trade-off was reasonable.

#### Improvements

- Update cargo submodule [#165058](https://github.com/rust-lang/rust/pull/165058) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92ffebeceaa0a071066f233873c2438e73d70fe7&end=ce37c4ff837c5c5dc45cddf9e1e3704e42ca67ea&stat=instructions:u)
- New solver opts for `diesel` (part 2) [#164234](https://github.com/rust-lang/rust/pull/164234) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce37c4ff837c5c5dc45cddf9e1e3704e42ca67ea&end=b09da0c0d57bc165d4cea14d145e8bdcb7868426&stat=instructions:u)
Merged as part of rollup [#165107](https://github.com/rust-lang/rust/pull/165107)
- perf: emit field names as a concatenated string in derive(Debug) for structs [#164726](https://github.com/rust-lang/rust/pull/164726) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce37c4ff837c5c5dc45cddf9e1e3704e42ca67ea&end=fba03b9a303c2d6b3c051025ec609c4413713a74&stat=instructions:u)
Merged as part of rollup [#165107](https://github.com/rust-lang/rust/pull/165107)
- Avoid stdlib's `impl Hash for Discriminant` for stable hashing [#164953](https://github.com/rust-lang/rust/pull/164953) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce37c4ff837c5c5dc45cddf9e1e3704e42ca67ea&end=e2eb557e074eda84bc943fdecfbf192bc4fc9566&stat=instructions:u)
Merged as part of rollup [#165107](https://github.com/rust-lang/rust/pull/165107)
- Avoid unnecessary numeric type vars [#164965](https://github.com/rust-lang/rust/pull/164965) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce37c4ff837c5c5dc45cddf9e1e3704e42ca67ea&end=28ca19205d04e6fa38c9262f43f03891f801c570&stat=instructions:u)
Merged as part of rollup [#165107](https://github.com/rust-lang/rust/pull/165107)
- use adt_async_drop_tys for nested ADTs in needs_async_drop [#164987](https://github.com/rust-lang/rust/pull/164987) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=8465957442411717fd22366e6d219c2961e92dd4&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)
- Move lang item collection to the resolver [#163525](https://github.com/rust-lang/rust/pull/163525) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f9ceb4a4d45a471eed7bd8c40dddb7c38e749e21&end=b2696b21388c730c25eac0ee052eb44a7522af88&stat=instructions:u)
Merged as part of rollup [#165244](https://github.com/rust-lang/rust/pull/165244)
- Expand an early return case in `coerce_unsized` [#164341](https://github.com/rust-lang/rust/pull/164341) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f9ceb4a4d45a471eed7bd8c40dddb7c38e749e21&end=a274b3878d994eda9eac73c3963814b8ffa2a9b5&stat=instructions:u)
Merged as part of rollup [#165244](https://github.com/rust-lang/rust/pull/165244)
- Add bootstrap step to test compiler-builtins [#164162](https://github.com/rust-lang/rust/pull/164162) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=3e92e1a2d20b991ef23a6c6064c34d57ee8c98d3&end=48dfc3a4e0e5ddbb0896c2a37bf51c8505d53450&stat=instructions:u)
- Rollup of 2 pull requests [#165320](https://github.com/rust-lang/rust/pull/165320) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2a01bd6f8ba2b81badc578a7fa927d4ff00f8c71&end=4c46afa63688fb473618f9b3553d70b0c15a88eb&stat=instructions:u)
- Rollup of 14 pull requests [#165350](https://github.com/rust-lang/rust/pull/165350) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=4c46afa63688fb473618f9b3553d70b0c15a88eb&end=ae36fe22c7e590df40ffd53ac25fea35597c3f3d&stat=instructions:u)

#### Mixed

compiler-builtins subtree update [#165016](https://github.com/rust-lang/rust/pull/165016) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ab019e71a1a1f4688bcc4d5bf06d2c5a424a31a5&end=92ffebeceaa0a071066f233873c2438e73d70fe7&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.5%  | [0.5%, 0.5%]   | 1     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.2%]   | 7     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.1%] | 3     |
| All  (primary)                 | 0.5%  | [0.5%, 0.5%]   | 1     |

Cachegrind diff for helloworld shows increase in metadata loading.
This makes sense if there are new functions in dependencies. Those benchmarks are small, so it's more visible on them.
Regression is very small and not worth investigating.

Remove `AttrTokenStream` and `AttrTokenTree` [#165022](https://github.com/rust-lang/rust/pull/165022) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce37c4ff837c5c5dc45cddf9e1e3704e42ca67ea&end=3449b8a29190e3e60c974e7b80de20162fcab04a&stat=instructions:u)
Merged as part of rollup [#165107](https://github.com/rust-lang/rust/pull/165107)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.1%  | [0.1%, 0.2%]   | 2     |
| Regressions (secondary)  | 0.4%  | [0.0%, 0.7%]   | 13    |
| Improvements (primary)   | -0.3% | [-0.7%, -0.1%] | 30    |
| Improvements (secondary) | -2.5% | [-4.1%, -1.5%] | 17    |
| All  (primary)                 | -0.3% | [-0.7%, 0.2%]  | 32    |

Remove `AttrTokenStream` and `AttrTokenTree`, in favor of their cousins `TokenStream` and `TokenTree`.
The latter are better optimized, explaining the performance improvement.

Temporarily drop macos-26 jobs [#165123](https://github.com/rust-lang/rust/pull/165123) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=96a18bf5ffa2b24f9cf3d1c731a9eb121c1acad9&end=beaebdfe13ea258e803da1fb1b03fbec7a25a497&stat=instructions:u)
Merged as part of rollup [#165151](https://github.com/rust-lang/rust/pull/165151)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.2%]   | 5     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.3%, -0.2%] | 16    |
| All  (primary)                 | 0.2%  | [0.1%, 0.2%]   | 5     |

This is noise, similar to the 5 next PRs in this list.
These 6 PRs are all from the same rollup. The noise is caused by the base PR of the rollup having noise,
which is then observed returning from normal in all rollup members.

std: Test the exit behavior of `abort` and `abort_immediate` [#163909](https://github.com/rust-lang/rust/pull/163909) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=96a18bf5ffa2b24f9cf3d1c731a9eb121c1acad9&end=d758327503dcb24dd25e9431c34a8a738e15fa6d&stat=instructions:u)
Merged as part of rollup [#165151](https://github.com/rust-lang/rust/pull/165151)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.2%]   | 4     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.3%, -0.2%] | 16    |
| All  (primary)                 | 0.2%  | [0.1%, 0.2%]   | 4     |

Noise, see above.

Gate `z` inline asm template modifier [#165083](https://github.com/rust-lang/rust/pull/165083) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=96a18bf5ffa2b24f9cf3d1c731a9eb121c1acad9&end=58d9fe139c89da6f1699a3b315bf8fc268423c40&stat=instructions:u)
Merged as part of rollup [#165151](https://github.com/rust-lang/rust/pull/165151)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.2%]   | 5     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.3%, -0.2%] | 16    |
| All  (primary)                 | 0.2%  | [0.1%, 0.2%]   | 5     |

Noise, see above.

Fix flaky CI test `named_temp_file_new_creates_file` [#165087](https://github.com/rust-lang/rust/pull/165087) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=96a18bf5ffa2b24f9cf3d1c731a9eb121c1acad9&end=4577da8e32224c16704a703aa38dfaf0086ce590&stat=instructions:u)
Merged as part of rollup [#165151](https://github.com/rust-lang/rust/pull/165151)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.2%]   | 5     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.3%, -0.2%] | 16    |
| All  (primary)                 | 0.2%  | [0.1%, 0.2%]   | 5     |

Noise, see above.

give next-solver's `evaluate_const` its own `try_evaluate_const` logic [#161418](https://github.com/rust-lang/rust/pull/161418) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=96a18bf5ffa2b24f9cf3d1c731a9eb121c1acad9&end=876a209cf131e9667494ba9b9b8f251d2435485c&stat=instructions:u)
Merged as part of rollup [#165151](https://github.com/rust-lang/rust/pull/165151)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.2%]   | 5     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.3%, -0.2%] | 16    |
| All  (primary)                 | 0.2%  | [0.1%, 0.2%]   | 5     |

Noise, see above.

Bless mir-opt panic-abort tests [#165020](https://github.com/rust-lang/rust/pull/165020) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=96a18bf5ffa2b24f9cf3d1c731a9eb121c1acad9&end=afc7815e77106e1c350a1ecf6f414bd47d6f6757&stat=instructions:u)
Merged as part of rollup [#165151](https://github.com/rust-lang/rust/pull/165151)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.2%]   | 5     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.3%, -0.2%] | 16    |
| All  (primary)                 | 0.2%  | [0.1%, 0.2%]   | 5     |

Noise, see above.

Add behavior tests for `Arc` and `Rc` [#164851](https://github.com/rust-lang/rust/pull/164851) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=dd2f9858f8f0ac1a7e0e44ed4e6f60fbd0676792&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

And exactly the same story here, there was noise in the base PR of the rollup, and rollup members observe this returning to the baseline.

rustdoc: Fix performance regression for private documented items [#164989](https://github.com/rust-lang/rust/pull/164989) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=9c3416dee949b00bf6caa35190cf0dc47a54c290&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean   | range           | count |
|:----------------------------------:|:------:|:---------------:|:-----:|
| Regressions (primary)    | -      | -               | 0     |
| Regressions (secondary)  | 0.2%   | [0.2%, 0.2%]    | 4     |
| Improvements (primary)   | -1.1%  | [-5.1%, -0.1%]  | 7     |
| Improvements (secondary) | -30.8% | [-59.8%, -1.7%] | 2     |
| All  (primary)                 | -1.1%  | [-5.1%, -0.1%]  | 7     |

Improvements are real `doc` improvements, caused by not (doc) inlining private reexports by default.
That will save us a lot of cleaning for external items and for html pages generation.
Regressions are noise, see the explanation of #164851.


Remove GenericArgRef [#165079](https://github.com/rust-lang/rust/pull/165079) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=bd935ff22cd9643aabc5a350f83202f1b3f2a4a4&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.2%, 0.2%]   | 4     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.3%]   | 7     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -0.6% | [-1.3%, -0.2%] | 20    |
| All  (primary)                 | -0.0% | [-0.2%, 0.2%]  | 9     |

Improvements slightly outweigh regressions.
This PR changes a lot of code in the compiler in a way that might subtly affect codegen, so some minor changes either way are unavoidable.

optimize large elements for slice rotating [#162754](https://github.com/rust-lang/rust/pull/162754) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=14ef1ddc775d59ad584abc9e534054df72ce5ed9&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

Fix the floating point clobbers of RISC-V `clobber_abi` [#163839](https://github.com/rust-lang/rust/pull/163839) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=b614c5b4d150b00c572fd2c367e728a64ba06328&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

Use getrandom instead of /scheme/rand on Redox OS [#165104](https://github.com/rust-lang/rust/pull/165104) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=c9cf70b4f7e232b287c0e33c51c18884c38f22fc&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

Implement `advance_back_by` on `Fuse` [#165132](https://github.com/rust-lang/rust/pull/165132) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=6c301a7929234b068dbfa2e0d164799c767ea28a&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

Remove test-aarch64-apple-* jobs temporarily [#165233](https://github.com/rust-lang/rust/pull/165233) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=1c05c270fd4a4f763ac410a449a3b7a638488585&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.3%]   | 5     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

Don't suggest replacing foreign format specifiers in `concat!` output [#163371](https://github.com/rust-lang/rust/pull/163371) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=b9117b688292e11afcb943c89a068361967e2bba&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.3%]   | 5     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

fix RegionEq direction in canonical query responses [#163802](https://github.com/rust-lang/rust/pull/163802) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=b47728ebf29f52283f76beb1d7bf52ca47943c22&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -0.3% | [-0.4%, -0.3%] | 3     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

omit unconditionally invoking crate level limits query [#163986](https://github.com/rust-lang/rust/pull/163986) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=eba0517aaa55bd471f599e071a0a92e1a784204b&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

use native interpreter impl for funnel shifts intrinsics [#165114](https://github.com/rust-lang/rust/pull/165114) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=22c2a7420ad80b0ff170017d5826b400937639e4&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

fix MaybeDangling validity logic for ZST at usize::MAX [#165122](https://github.com/rust-lang/rust/pull/165122) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=14562176b1ec32ce454448d5cd1d6507611e35f6&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

Move `doc(keyword)` and `doc(attribute)` attributes checks from `rustc_passes` to `rustc_attr_parsing` [#165128](https://github.com/rust-lang/rust/pull/165128) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=e8611ee15cfb22f30f7cf19f2eab8c0cc2e4f126&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.4%]   | 5     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 4     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 4     |

Noise, see the explanation of #164851.

Fix ICE in prelude edition lint [#165129](https://github.com/rust-lang/rust/pull/165129) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=92b5b8c87c61b20adc9001b41baf587634a74734&end=67c3d9df62a57c379642b7cac560d7a2200b1751&stat=instructions:u)
Merged as part of rollup [#165234](https://github.com/rust-lang/rust/pull/165234)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.2%, 0.2%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.1%] | 5     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.2% | [-0.2%, -0.1%] | 5     |

Noise, see the explanation of #164851.

Clippy subtree update [#165188](https://github.com/rust-lang/rust/pull/165188) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5a2a7952ae19ceb9ee1056291a6a3ea9a998d844&end=2687a5023568f1e469910a54abf2e42d979d9ab4&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.2%]   | 4     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.2%] | 4     |
| All  (primary)                 | 0.2%  | [0.1%, 0.2%]   | 4     |

This PR does not affect the compiler, so changes must be noise.

do not prefer trivially true candidates with `-Znext-solver`  [#163928](https://github.com/rust-lang/rust/pull/163928) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f9ceb4a4d45a471eed7bd8c40dddb7c38e749e21&end=ba762b489783d16e461b5eec5ccef13408d64614&stat=instructions:u)
Merged as part of rollup [#165244](https://github.com/rust-lang/rust/pull/165244)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.3%  | [0.2%, 0.4%]   | 6     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.2%] | 1     |
| Improvements (secondary) | -1.5% | [-2.1%, -0.2%] | 9     |
| All  (primary)                 | -0.2% | [-0.2%, -0.2%] | 1     |

Improvements outweigh regressions and all changes are relatively small.

destringlyfy lint infrastructure [#164607](https://github.com/rust-lang/rust/pull/164607) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=f9ceb4a4d45a471eed7bd8c40dddb7c38e749e21&end=0da2fc34007bc0273362d79d9c7d4103e04c2c2e&stat=instructions:u)
Merged as part of rollup [#165244](https://github.com/rust-lang/rust/pull/165244)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.3%  | [0.0%, 0.6%]   | 12    |
| Improvements (primary)   | -0.4% | [-1.4%, -0.1%] | 52    |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.4% | [-1.4%, -0.1%] | 52    |

Improvements strongly outweigh regressions, and regressions seem to be noise.
Improvements are caused by using interned `Symbols` rather than `String`s in the lint infrastructure,
which are smaller and cheaper to allocate and compare, though slightly more expensive to read, which is rarely done for lints.

lib: specialize vec extend_with [#163757](https://github.com/rust-lang/rust/pull/163757) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=3b5aab2cea0711a2cc87a5a71338b5dba241b6a9&end=140dcfff07c473fc809777bce0f7cd0458a96264&stat=instructions:u)
Merged as part of rollup [#165286](https://github.com/rust-lang/rust/pull/165286)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.8%  | [0.8%, 0.8%]   | 1     |
| Regressions (secondary)  | 0.8%  | [0.8%, 0.8%]   | 2     |
| Improvements (primary)   | -0.3% | [-0.6%, -0.1%] | 12    |
| Improvements (secondary) | -0.1% | [-0.2%, -0.0%] | 2     |
| All  (primary)                 | -0.2% | [-0.6%, 0.8%]  | 13    |

Improvements strongly outweigh regressions.
Specializes `Vec::extend_with` for `T: TrivialClone`, which in turn affects `Vec::resize`, `alloc::vec::from_elem`, and the `vec![]` macro.
This specialization improves generated code for these functions, by using `memcopy` rather than individually cloning each item.

## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated issues this time.

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "debuginfo: emit DW_TAG_call_site entries on optimized builds" [rust#154532](https://github.com/rust-lang/rust/pull/154532) (last review activity: 2 months ago)
  - cc: @**Ding Xiang Fei (wieDasDing)**
"Avoid dropping losing rustc\_thread\_pool scope panic payloads" [rust#157971](https://github.com/rust-lang/rust/pull/157971)
    - cc @**bjorn3**
- "Enable split_debuginfo=packed/unpacked for RISC-V" [rust#155135](https://github.com/rust-lang/rust/pull/155135) (last review activity: 2 months ago)
  - cc @**TaKO8Ki** (pinged on GH)
- "Enum Layout Optimization: Variant fields reordering around niche." [rust#157283](https://github.com/rust-lang/rust/pull/157283) (last review activity: 4 months ago)
  - cc @**Ding Xiang Fei (wieDasDing)**
- "fulfill `#[expect]` expectations from derive generated code" [rust#158943](https://github.com/rust-lang/rust/pull/158943) (last review activity: 3 months ago)
  - cc @**Vadim Petrochenkov**

Next meetings' agenda draft: [hackmd link](https://hackmd.io/ZzEsZsVBRSyJjFSS9yqNTg)
