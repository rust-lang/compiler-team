---
tags: weekly, rustc
type: docs
note_id: f54vLddjTGmqKiecft0mmQ
---

# T-compiler Meeting Agenda 2026-10-29

## Add notes asynchronously here

Please feel free to add notes for the next meeting

## Announcements

- No announcements this week
- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - "Add bootstrap tool to analyze compiler tests code coverage" [compiler-team#1047](https://github.com/rust-lang/compiler-team/issues/1047) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20code.20coverage.20tool.20compiler-team.231047/with/634241800))

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - "`{cwd}` placeholder in --remap-path-prefix" [compiler-team#998](https://github.com/rust-lang/compiler-team/issues/998) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/.60.7Bcwd.7D.60.20placeholder.20in.20--remap-path-prefix.20compiler-team.23998)) (last review activity: 4 months ago)

- Old MCPs (not seconded, take a look)
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 4 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 2 months ago)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 3 months ago)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 3 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 3 months ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: about 35 days ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: about 34 days ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: about 34 days ago)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086)) (last review activity: about 6 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [emit fake reads for indexing after every bounds-check (rust#161857)](https://github.com/rust-lang/rust/pull/161857#issuecomment-6063306787)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - no pending concerns
  - merge: [s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers (rust#163315)](https://github.com/rust-lang/rust/pull/163315#issuecomment-6195793268)
    - @_**|116266** @_**|116107** @_**|343125**
    - no pending concerns
  - merge: [Stabilization of the `documentation` scope in `rustc` (rust#163896)](https://github.com/rust-lang/rust/issues/163896#issuecomment-6023029407)
    - @_**|116266** @_**|116107** @_**|343125**
    - no pending concerns
  - merge: [debugger: stabilize trim-paths unremap file loading (rust#163910)](https://github.com/rust-lang/rust/pull/163910#issuecomment-6046325374)
    - @_**|116266** @_**|116107** @_**|370197** @_**|343125**
    - no pending concerns
  - merge: [put guards' fake reads in the failure block and only put necessary fake reads in the success block (rust#163948)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6063423617)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - concerns: [details-and-motivation (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801) [complexity (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801)

- Things in FCP (make sure you're good with it)
  - "Proposal for Adapt Stack Protector for Rust" [compiler-team#841](https://github.com/rust-lang/compiler-team/issues/841) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/.28My.20major.20change.20proposal.29.20compiler-team.23841))
    - concern: [impl-at-mir-level](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [inhibit-opts](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
    - concern: [lose-debuginfo-data](https://github.com/rust-lang/compiler-team/issues/841#issuecomment-2683562830)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add testing for lint machinery at runtime" [compiler-team#1004](https://github.com/rust-lang/compiler-team/issues/1004) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20testing.20for.20lint.20machinery.20at.20runtime.20compiler-team.231004/with/605447442))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Add support for `annotate-snippets`'s `no-graphics` output format" [compiler-team#1045](https://github.com/rust-lang/compiler-team/issues/1045) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20support.20for.20.60annotate-snippets.60.27s.20.60n.E2.80.A6.20compiler-team.231045/with/633181613))
  - "cmse: lint on unions crossing the secure boundary" [rust#147697](https://github.com/rust-lang/rust/pull/147697)
  - "Implement `Fn` traits for safe functions of any ABI" [rust#160186](https://github.com/rust-lang/rust/pull/160186)

- Accepted MCPs
  - No new accepted proposals this time.

- MCPs blocked on unresolved concerns
  - <Here group MCPs blocked on unresolved concerns>

- Finalized FCPs (disposition merge)
  - No new finished FCP (disposition merge) this time.

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- :beta: "Fix the floating point clobbers of RISC-V `clobber_abi`" [rust#163839](https://github.com/rust-lang/rust/pull/163839)
  - Authored by beetrees
  - Voting [Zulip topic](#)
<!--
@**triagebot** backport accept beta 163839
@**triagebot** backport decline beta 163839
-->
- :beta: "handle higher-ranked preds in imperfect derives diagnostic" [rust#164383](https://github.com/rust-lang/rust/pull/164383)
  - Authored by sjwang05
  - Voting [Zulip topic](#)
<!--
@**triagebot** backport accept beta 164383
@**triagebot** backport decline beta 164383
-->
- :beta: "Gate `z` inline asm template modifier" [rust#165083](https://github.com/rust-lang/rust/pull/165083)
  - Authored by lqd
  - Voting [Zulip topic](#)
<!--
@**triagebot** backport accept beta 165083
@**triagebot** backport decline beta 165083
-->
- No stable nominations for `T-compiler` this time.

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- "library: core: document layout guarantee of `TypeId`" [rust#148265](https://github.com/rust-lang/rust/pull/148265)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [0 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [0 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [74 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [54 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 2 P-high, 0 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [0 P-critical, 0 P-high, 3 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 38 P-high, 100 P-medium, 29 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- No `P-critical` issues for `T-compiler` this time.

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- "[ICE]: is not an owner" [rust#163374](https://github.com/rust-lang/rust/issues/163374)
- "1.100 beta regressions involving build scripts" [rust#164082](https://github.com/rust-lang/rust/issues/164082)

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- No unassigned `P-high` nightly regressions this time.

## Issues needing triage ([list](https://github.com/rust-lang/rust/issues/views/MDI0OlJlcG9zaXRvcnlTZWFyY2hTaG9ydGN1dDIwOTUw))

Issues that I am no sure about impact and priority

- "Regression in 1.99: exponential coherence time for impl headers that name an associated-type projection whose impl has HasComponent-style bounds (hangs shaku-based crates)" [rust#164727](https://github.com/rust-lang/rust/issues/164727)
  - Probably needs T-types discussion
- "rustc ignores ABI global variable alignment requirements" [rust#164670](https://github.com/rust-lang/rust/issues/164670)
  - maybe more a t-lang question?
  - From the opening comment:
    > In the x86-64 SysV ABI, "a [..] global array variable of length at least 16 bytes … always has alignment of at least 16 bytes."
    > This causes UB if the variables are not so aligned. In practice on x86-64 this means that `movaps` instructions get emitted instead of `movups` instructions.

## Performance logs

> [2026-10-26 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

Another week of positive changes. Few unexpected improvements from cleanups and a handful of targeted optimizations.
Apart from instruction count improvements, we also merged a large reduction of query cache size in [#164300](https://github.com/rust-lang/rust/pull/164300).
Negative changes come mostly from unexpected `doc` regression, which is currently under investigation.

Triage done by **@panstromek**.
Revision range: [bd4c6cc4..019b59d8](https://perf.rust-lang.org/?start=bd4c6cc4aeef0eb9919c6f73c1e690677e9c6b38&end=019b59d8101bb3e141f1b880684747b4217beeb6&absolute=false&stat=instructions%3Au)

**Summary**:

|     (instructions:u)     | mean  |      range      | count |
|:------------------------:|:-----:|:---------------:|:-----:|
|  Regressions (primary)   | 0.8%  |  [0.2%, 6.8%]   |  25   |
| Regressions (secondary)  | 6.8%  | [0.0%, 189.1%]  |  34   |
|  Improvements (primary)  | -0.8% | [-12.6%, -0.1%] |  195  |
| Improvements (secondary) | -1.2% | [-10.6%, -0.1%] |  157  |
|      All  (primary)      | -0.6% | [-12.6%, 6.8%]  |  220  |


3 Regressions, 6 Improvements, 3 Mixed
32 artifact comparisons made in total

#### Regressions

Rollup of 5 pull requests [#164788](https://github.com/rust-lang/rust/pull/164788) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=a0326caa8961d2900534b29e10a57afcdcf65135&end=fe2b43dd212769ef40ae2e32e5c5f5364642b82b&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.0%, 0.4%]   | 14    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.2%] | 1     |
| All  (primary)                 | -     | -              | 0     |

`include-blob` and other small things look like noise to me. `many-assoc-items` persisted, but that's just `incr-unchanged`, I think we don't need to care dig into this.

Rollup of 20 pull requests [#164894](https://github.com/rust-lang/rust/pull/164894) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=dc44e7f2c436b6041742e138b9c2176f093196d5&end=7d0f9b4ec5b8de471b47bd554c788f05dab55713&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.8%  | [0.1%, 7.9%]   | 23    |
| Regressions (secondary)  | 22.1% | [0.1%, 189.6%] | 10    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | 0.8%  | [0.1%, 7.9%]   | 23    |


From unrolled results:

 - `include-blob` on various PRs is mostly noise

 - rustdoc: Correctly handle reexports when --document-private-items is used [#161362](https://github.com/rust-lang/rust/pull/161362)
   - Regression is real, @GuillaumeGomez is looking into addresssing it in https://github.com/rust-lang/rust/pull/164989

 - Optimize str.escape_default().to_string() [#159916](https://github.com/rust-lang/rust/pull/159916)

`unicode-normalization` is noise (came back the next commit and Cachegrind diff doesn't show anything related), but `include-blob` looks real. Cachegrind diff for `include-blob` opt shows the regression in `String::write_str`, which seems fairly related:

```
60,231,482 (100.0%)  PROGRAM TOTALS

  Ir____________________________  file:function

<   60,240,165  (100.0%, 100.0%)  ???:
   314,576,302  (522.3%)            <rustc_expand::base::ExtCtxt>::expr_str // inlining change
  -314,576,180 (-522.3%)            rustc_ast::util::literal::escape_string_symbol // inlining change
    60,088,296   (99.8%)            <alloc::string::String as core::fmt::Write>::write_str // -> regression

```

The regression also persisted since then.

Left a note on the PR


Rollup of 6 pull requests [#164957](https://github.com/rust-lang/rust/pull/164957) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=859220648edee0282af5b56f0b490cd4beb074db&end=aaf324d50a7dcb17aae7f2a37e15ff143d980c6e&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.3% | [0.0%, 0.5%] | 12    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

`inlude-blob` noise, already triaged by @JonathanBrouwer

#### Improvements

- Optimize Span operations, especially the hot Span::to [#163971](https://github.com/rust-lang/rust/pull/163971) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=a7c37f9f0ee5e93396106e9de20f4a86b4154e63&end=19833af7224424e8b53e288097d56b6af43d5bcf&stat=instructions:u)
- Rollup of 20 pull requests [#164662](https://github.com/rust-lang/rust/pull/164662) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=19833af7224424e8b53e288097d56b6af43d5bcf&end=1731faea0da5b4ebf881d8e53f98066c17a74711&stat=instructions:u)
- Rollup of 13 pull requests [#164699](https://github.com/rust-lang/rust/pull/164699) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=6a58677913ae3e443146503de3933abef0b2eda3&end=fa0b453578933678d3cee100069aab45876e6be6&stat=instructions:u)
- Rollup of 6 pull requests [#164713](https://github.com/rust-lang/rust/pull/164713) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=1a2c4797ef2570bd76ca5dee34449169bc7dc457&end=2b548e49fcdf52bed4446b3e245563681f5bc45d&stat=instructions:u)
- Rollup of 9 pull requests [#164804](https://github.com/rust-lang/rust/pull/164804) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=fe2b43dd212769ef40ae2e32e5c5f5364642b82b&end=e481b820663a10f5dad2478b2246daf73482ba82&stat=instructions:u)
- Rollup of 5 pull requests [#164964](https://github.com/rust-lang/rust/pull/164964) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=aaf324d50a7dcb17aae7f2a37e15ff143d980c6e&end=019b59d8101bb3e141f1b880684747b4217beeb6&stat=instructions:u)

#### Mixed

skip impossible-clause checks for items excluded from symbol export [#164689](https://github.com/rust-lang/rust/pull/164689) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=2b548e49fcdf52bed4446b3e245563681f5bc45d&end=f8125e48dc669320b4e5e83487dcbfb681957961&stat=instructions:u)

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   | 0.3%  |  [0.3%, 0.3%]  |   1   |
| Regressions (secondary)  |   -   |       -        |   0   |
|  Improvements (primary)  | -0.1% | [-0.2%, -0.1%] |   5   |
| Improvements (secondary) | -0.2% | [-0.2%, -0.1%] |   4   |
|      All  (primary)      | -0.1% | [-0.2%, 0.3%]  |   6   |

Improvements outweigh regressions (regression is `incr-unchanged` with 4 threads, so not particularly particularly important case).

Rollup of 12 pull requests [#164757](https://github.com/rust-lang/rust/pull/164757) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=7189d39d9ce936881b8132c6addeaf3e295cd455&end=0cefa27fe3deee26fc98ee44249406358d9f0d26&stat=instructions:u)

|     (instructions:u)     | mean  |     range      | count |
|:------------------------:|:-----:|:--------------:|:-----:|
|  Regressions (primary)   |   -   |       -        |   0   |
| Regressions (secondary)  | 0.4%  |  [0.3%, 0.5%]  |   7   |
|  Improvements (primary)  | -0.2% | [-0.2%, -0.2%] |   3   |
| Improvements (secondary) | -0.4% | [-0.7%, -0.2%] |  14   |
|      All  (primary)      | -0.2% | [-0.2%, -0.2%] |   3   |

Caused by

 - Declare SyntaxContext through rustc_index::newtype_index!
   - another SyntaxContext change that improved perf unexpectedly. We didn't figure out why.
 - Avoid stdlib's impl Hash for Path for stable hashing [#164458](https://github.com/rust-lang/rust/pull/164458)
   - tiny regression in `large-workspace`, but this is an important correctness fix.

Rollup of 5 perf-sensitive pull requests [#164931](https://github.com/rust-lang/rust/pull/164931) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=7d0f9b4ec5b8de471b47bd554c788f05dab55713&end=76456a688bc0ed897fa23a677d4ddb5b3fdb575a&stat=instructions:u)

|     (instructions:u)     | mean  |      range      | count |
|:------------------------:|:-----:|:---------------:|:-----:|
|  Regressions (primary)   | 0.7%  |  [0.1%, 2.5%]   |  88   |
| Regressions (secondary)  | 0.7%  |  [0.1%, 2.2%]   |  64   |
|  Improvements (primary)  | -0.8% | [-12.7%, -0.1%] |  110  |
| Improvements (secondary) | -1.0% | [-3.4%, -0.1%]  |  36   |
|      All  (primary)      | -0.2% | [-12.7%, 2.5%]  |  198  |

perf rollup, all the impacts were already accepted pre-merge. Nothing surprising after merge.

Most are just optimizations with clear wins:

 - [#163845](https://github.com/rust-lang/rust/pull/163845) (Add various `#[inline]` annotations for simple functions on hot paths that don't get inlined)
 - [#164122](https://github.com/rust-lang/rust/pull/164122) (Don't emit allow attributes in try/contract desugaring)
 - [#164260](https://github.com/rust-lang/rust/pull/164260) (create fast path for attributes created in builtin macro expansions)

Just one note on:

 - [#164300](https://github.com/rust-lang/rust/pull/164300) (Deduplicate DefId encodings in the query cache)

This PR trades some (fairly small) icount regressions
[for large reductions on query cache size](https://perf.rust-lang.org/compare.html?start=7d0f9b4ec5b8de471b47bd554c788f05dab55713&end=69cf1614881cbb8da5bb9f31876f2f52c6cb2d76&stat=size%3Aquery_cache)
and some Max RSS improvements.

## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- None

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

## Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "some cleanup in rustc_session" [rust#159398](https://github.com/rust-lang/rust/pull/159398) (last review activity: 3 months ago)
  - cc @**RalfJ** do you have capacity to take over the review?
- "Stop suggesting missing semicolon with multiline indexing" [rust#161207](https://github.com/rust-lang/rust/pull/161207) (last review activity: 2 months ago)
  - cc @**Wesley Wiser** (I forgot if we have a sort of "policy" about these sort of things being clippy lints first)
- "Move personality function to the unwind crate" [rust#161534](https://github.com/rust-lang/rust/pull/161534) (last review activity: 2 months ago)
  - Does it need some kind of T-lang approval?
- "turn ABI-controlling target features into a target modifier" [rust#160593](https://github.com/rust-lang/rust/pull/160593) (last review activity: 2 months ago)
  - sort of blocked on #160167
- "sess: target modifiers under `-T`" [rust#160167](https://github.com/rust-lang/rust/pull/160167)
  - What's the status of the discussion? [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/131828-t-compiler/topic/Using.20-T.20for.20target.20modifiers.20and.20forwards.20compatibility/near/617743584). It's sort of blocking #160593

Next meetings' agenda draft: [hackmd link](https://hackmd.io/ZrnXyqK9SRyy4kRJRbxwsw)
