---
tags: weekly, rustc
type: docs
note_id: vXkGez-0TlKX6BbHdWbPnQ
---

# T-compiler Meeting Agenda 2026-11-26

## Announcements

- Patch release 1.100.1 ([changelog](https://dev-doc.rust-lang.org/1.100.1/releases.html))
- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - "Support pseudo-probe based context sensitive sample profile from LLVM" [compiler-team#1048](https://github.com/rust-lang/compiler-team/issues/1048) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Support.20pseudo-probe.20based.20context.20sensi.E2.80.A6.20compiler-team.231048/with/638847965))

- Old MCPs (stale MCP might be closed as per [MCP procedure](https://forge.rust-lang.org/compiler/mcp.html#when-should-major-change-proposals-be-closed))
  - None at this time

- Old MCPs (not seconded, take a look)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 4 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 4 months ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: 2 months ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: 2 months ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: 2 months ago)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086)) (last review activity: about 34 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [Fix known alias liveness issues (rust#161154)](https://github.com/rust-lang/rust/pull/161154#issuecomment-7107332846)
    - @_**|116266** @_**|326176** @_**|216206**
    - no pending concerns
  - merge: [put guards' fake reads in the failure block and only put necessary fake reads in the success block (rust#163948)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6063423617)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - concerns: [details-and-motivation (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801) [complexity (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801)
  - merge: [error when a command line flag lowers a `-F` forbid (rust#165669)](https://github.com/rust-lang/rust/pull/165669#issuecomment-6915001737)
    - @_**|116266** @_**|125250** @_**|119031** @_**|370197** @_**|259697** @_**|343125**
    - no pending concerns
  - merge: [Stabilize stack-protector (try 2) (rust#165704)](https://github.com/rust-lang/rust/pull/165704#issuecomment-6812165869)
    - @_**|116266** @_**|124288** @_**|119031** @_**|116122** @_**|343125**
    - no pending concerns
  - merge: [Use lld by default on loongarch64-unknown-linux-gnu on all channels (rust#166499)](https://github.com/rust-lang/rust/pull/166499#issuecomment-7180018379)
    - @_**|116266** @_**|125250** @_**|116107** @_**|116122**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Promote powerpc64-unknown-linux-gnuelfv2 to tier 2 with host tools" [compiler-team#1049](https://github.com/rust-lang/compiler-team/issues/1049) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Promote.20powerpc64-unknown-linux-gnuelfv2.E2.80.A6.20compiler-team.231049/with/640134850))
    - concern: [upstream-support](https://github.com/rust-lang/compiler-team/issues/1049#issuecomment-7126053321)
  - "Store C-compatible types in the target specification" [compiler-team#1050](https://github.com/rust-lang/compiler-team/issues/1050) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Store.20C-compatible.20types.20in.20the.20target.20s.E2.80.A6.20compiler-team.231050/with/641999643))
  - "emit fake reads for indexing after every bounds-check" [rust#161857](https://github.com/rust-lang/rust/pull/161857)
  - "Stabilization of the `documentation` scope in `rustc`" [rust#163896](https://github.com/rust-lang/rust/issues/163896)
  - "debugger: stabilize trim-paths unremap file loading" [rust#163910](https://github.com/rust-lang/rust/pull/163910)
  - "don't ignore ambiguity during MIR type check" [rust#164055](https://github.com/rust-lang/rust/pull/164055)

- Accepted MCPs
  - No new accepted proposals this time.

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 5 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 3 months ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 4 months ago)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)

- Finalized FCPs (disposition merge)
  - [T-compiler] "s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers" [rust#163315](https://github.com/rust-lang/rust/pull/163315)

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-compiler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- No beta nominations for `T-compiler` this time.
- No stable nominations for `T-compiler` this time.

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- "Use lld by default on loongarch64-unknown-linux-gnu on all channels" [rust#166499](https://github.com/rust-lang/rust/pull/166499)
  - FCP recently opened ([link](https://github.com/rust-lang/rust/pull/166499#issuecomment-7180018379)), needs a fewe more checks
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [3 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [3 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [72 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [52 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 0 P-high, 1 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [1 P-critical, 0 P-high, 4 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 41 P-high, 100 P-medium, 28 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- "Cargo is not tested on `aarch64-apple` in CI" [rust#165241](https://github.com/rust-lang/rust/issues/165241)
  - Still waiting on GH support
- "`test-aarch64-msvc-{1,2}` jobs are failing when trying to build with stage 1 compiler" [rust#165953](https://github.com/rust-lang/rust/issues/165953)
  - Fixed upstream, will be released in a LLVM patch release (see [llvm-project#244652](https://github.com/llvm/llvm-project/pull/244652)). Then it needs to be merged down to us
- "`dist-x86_64-msvc` job failure: "Cannot determine host target tuple" in PGO pipeline" [rust#166301](https://github.com/rust-lang/rust/issues/166301)
  - related to the above one. Unsure if it's solved yet but it's being investigated. It looks an issue on GH. It's being taken care of, I don't see anything for T-compiler at this time

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- No `P-high` beta regressions this time.

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- No unassigned `P-high` nightly regressions this time.

## Performance logs

> [2026-11-23 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

Very positive week with many improvements in the type system, codegen, debuginfo and encoding. The biggest improvement came
perhaps surprisingly from Cargo submodule update, because Cargo recently changed
the default debuginfo level for `dev` profile to `line-tables-only`.

Triage done by **@panstromek**.
Revision range: [6ca2b346..5debe6a1](https://perf.rust-lang.org/?start=6ca2b34602bf2f3591ffa7359c166b6409a44b0a&end=5debe6a1244452beced762385f88a51857a915fc&absolute=false&stat=instructions%3Au)

**Summary**:

| (instructions:u)                   | mean  | range           | count |
|:----------------------------------:|:-----:|:---------------:|:-----:|
| Regressions (primary)    | 1.3%  | [0.2%, 11.1%]   | 65    |
| Regressions (secondary)  | 4.1%  | [0.2%, 12.1%]   | 79    |
| Improvements (primary)   | -5.2% | [-38.3%, -0.2%] | 136   |
| Improvements (secondary) | -3.4% | [-24.3%, -0.1%] | 172   |
| All  (primary)                 | -3.1% | [-38.3%, 11.1%] | 201   |


7 Regressions, 8 Improvements, 19 Mixed; 1 of them in rollups
235 artifact comparisons made in total

#### Regressions

require a consistent codegen backend when -Zllvm-target-feature is present [#160618](https://github.com/rust-lang/rust/pull/160618) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c55b900aa3e4d23bb5628a00718304b31077d619&end=bff199811259221589b6b16630bf86b814018a00&stat=instructions:u)
Merged as part of rollup [#166004](https://github.com/rust-lang/rust/pull/166004)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.3% | [0.0%, 0.5%] | 9     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

`include-blob` noise

Treat all proc macro dependencies as host dependencies in bootstrap [#165641](https://github.com/rust-lang/rust/pull/165641) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c55b900aa3e4d23bb5628a00718304b31077d619&end=7aeb1023166ae25968c8f66035b539a8d25f272a&stat=instructions:u)
Merged as part of rollup [#166004](https://github.com/rust-lang/rust/pull/166004)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.3% | [0.0%, 0.5%] | 9     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

`include-blob` noise

Under `guard_patterns` allow parenthesized guarded patterns in match arms [#164465](https://github.com/rust-lang/rust/pull/164465) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c55b900aa3e4d23bb5628a00718304b31077d619&end=37443d938796060c291330b13300a897215b665b&stat=instructions:u)
Merged as part of rollup [#166004](https://github.com/rust-lang/rust/pull/166004)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.3% | [0.0%, 0.5%] | 9     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

`include-blob` noise, already triaged by @JonathanBrouwer and @lqd.

tests: accept better behavior on underaligned accesses [#165919](https://github.com/rust-lang/rust/pull/165919) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c55b900aa3e4d23bb5628a00718304b31077d619&end=1a2f7e3d7fe4688f09f1b6ed3831cd9b38179e77&stat=instructions:u)
Merged as part of rollup [#166004](https://github.com/rust-lang/rust/pull/166004)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.3% | [0.0%, 0.5%] | 10    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

Noise, already triaged by @JonathanBrouwer.

rustdoc: Clean inlined assoc items in their own param-env [#165699](https://github.com/rust-lang/rust/pull/165699) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ac7bce92720268483c462f49fadb6cc3a01e73ce&end=6c587fd5a7f62ceb4fda4e19f0af26d2f9521ae6&stat=instructions:u)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 1.6% | [0.2%, 9.0%] | 48    |
| Regressions (secondary)  | 4.5% | [0.4%, 9.6%] | 58    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 1.6% | [0.2%, 9.0%] | 48    |

Correctness fix, justified by https://github.com/rust-lang/rust/pull/165699#issuecomment-6752851930.

Avoid using Terminator:None in simplify_cfg [#165934](https://github.com/rust-lang/rust/pull/165934) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=4b5350e87e487aed08ab2f9f0160a4b2616438bc&end=b28fe6357c7d06c161c54f83a3c53b54dd160e89&stat=instructions:u)
Merged as part of rollup [#166230](https://github.com/rust-lang/rust/pull/166230)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.2% | [0.1%, 0.3%] | 6     |
| Regressions (secondary)  | 0.2% | [0.2%, 0.3%] | 6     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.2% | [0.1%, 0.3%] | 6     |

Regression is real and unexpected, but this is building towards `Option` removal which will improve performance overall.
I will try to look into simplify_cfg again to see if there's something simple we can do as well. Otherwise, the impact
make sense because the sentinel terminator we use instead of `None` is more expensive to create.

rustdoc: add emoji icons for unstable and deprecated to search results [#153746](https://github.com/rust-lang/rust/pull/153746) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=560abf7946ae41fd210edac5dfe829d7eff86eec&end=4f340d9777d781ed0330b19ceea0332cb1f348d3&stat=instructions:u)
Merged as part of rollup [#166254](https://github.com/rust-lang/rust/pull/166254)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | -    | -            | 0     |
| Regressions (secondary)  | 0.3% | [0.0%, 0.5%] | 11    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | -    | -            | 0     |

`include-blob` noise.

#### Improvements

- rust-clippy subtree update [#165963](https://github.com/rust-lang/rust/pull/165963) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5fb8a16f5f8244f9fbfe696487a9da223168a6c7&end=4de190d26178bb0c22ed4c005679bb621f7e9c18&stat=instructions:u)
- Update cargo submodule [#165961](https://github.com/rust-lang/rust/pull/165961) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=7873354ea3ad96068868ba5f6dc8bdbaf843a09a&end=5c9cae324e6d8b9ed075e7717eabd972126b7d17&stat=instructions:u)
- Compact the previous dependency-node reverse index [#164370](https://github.com/rust-lang/rust/pull/164370) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=6f379f9f4ce517d75131ab84f9ec6ed23a51fbbb&end=806437660841bb616bb792b17d72a012dc4a8acd&stat=instructions:u)
Merged as part of rollup [#166114](https://github.com/rust-lang/rust/pull/166114)
- Perf - Separate flag computation & intern functions per `TyKind` [#165396](https://github.com/rust-lang/rust/pull/165396) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=412be32a6a189d9a28922beee178bc0abee9d492&end=8bd646e2bba5d0b9a06a82b2e4d9302f763f58cd&stat=instructions:u)
Merged as part of rollup [#166152](https://github.com/rust-lang/rust/pull/166152)
- Auto trait finder: Avoid recomputing `ParamEnv` if nothing changed [#165774](https://github.com/rust-lang/rust/pull/165774) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=412be32a6a189d9a28922beee178bc0abee9d492&end=89b1c4374f8d9dc9292a70f5bb48696adc0b5801&stat=instructions:u)
Merged as part of rollup [#166152](https://github.com/rust-lang/rust/pull/166152)
- Avoid instantiating `FnSig` when not necessary [#165863](https://github.com/rust-lang/rust/pull/165863) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=412be32a6a189d9a28922beee178bc0abee9d492&end=14824e259705414e153d3edfc9fa0b6bb0d96a0b&stat=instructions:u)
Merged as part of rollup [#166152](https://github.com/rust-lang/rust/pull/166152)
- Avoid unnecessary LLVM passes when thin LTO buffer is null [#166084](https://github.com/rust-lang/rust/pull/166084) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=412be32a6a189d9a28922beee178bc0abee9d492&end=db947ef6a92902a294883e90cfd94f4d3ca26e73&stat=instructions:u)
Merged as part of rollup [#166152](https://github.com/rust-lang/rust/pull/166152)
- Rollup of 4 pull requests [#166371](https://github.com/rust-lang/rust/pull/166371) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=fde8dfd638478da758f93f0e8d9b74d7907f0c9e&end=5debe6a1244452beced762385f88a51857a915fc&stat=instructions:u)

#### Mixed

Move doc attribute and doc comment target checking to attribute parsing [#166093](https://github.com/rust-lang/rust/pull/166093) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=6f379f9f4ce517d75131ab84f9ec6ed23a51fbbb&end=90a11b4e5d9da4436d4750bb88544af42dec2b4e&stat=instructions:u)
Merged as part of rollup [#166114](https://github.com/rust-lang/rust/pull/166114)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.3%  | [0.2%, 0.3%]   | 2     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.3% | [-0.4%, -0.2%] | 4     |
| All  (primary)                 | 0.3%  | [0.2%, 0.3%]   | 2     |

Small regression on `serde_derive doc`, I don't think we need to go deeper.

Compressed `ParamEnv`s for common marker traits [#165460](https://github.com/rust-lang/rust/pull/165460) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=c884ecfbabb04b04fa5054dafc67ec258ecde745&end=6905905bb7727fd0f9223f5fdc9ad4e62236d5a2&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.6%  | [0.1%, 2.1%]   | 95    |
| Regressions (secondary)  | 0.9%  | [0.1%, 2.4%]   | 82    |
| Improvements (primary)   | -1.4% | [-2.5%, -0.2%] | 17    |
| Improvements (secondary) | -0.7% | [-3.0%, -0.3%] | 27    |
| All  (primary)                 | 0.3%  | [-2.5%, 2.1%]  | 112   |

Detailed justification is in [this extensive comment by @JonathanBrouwer](https://github.com/rust-lang/rust/pull/165460#issuecomment-7040891663).

I think this makes sense to accept, even though I don't quite like how ambiguous the impact is.
But given this is a building block for larger piece of work that improves performance overall,
I think it's reasonable (it's also positive with the auto trait finder change).

std: two small improvements to UNIX stack overflow logic [#166195](https://github.com/rust-lang/rust/pull/166195) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5c56312f346d7cc8209d9fc0fd660c72e6fc6950&end=f5c55fb33331f81a38afa385a917331ca688caa2&stat=instructions:u)
Merged as part of rollup [#166265](https://github.com/rust-lang/rust/pull/166265)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 3     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.7% | [-1.1%, -0.0%] | 9     |
| All  (primary)                 | -     | -              | 0     |

`include-blob` regression is noise.

bootstrap: Make low priority the default [#165707](https://github.com/rust-lang/rust/pull/165707) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5c56312f346d7cc8209d9fc0fd660c72e6fc6950&end=443bc1d8375283bf4570e1bbc087b0105925525b&stat=instructions:u)
Merged as part of rollup [#166265](https://github.com/rust-lang/rust/pull/166265)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 3     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.1%, -0.1%] | 8     |
| All  (primary)                 | -     | -              | 0     |

`include-blob` regression is noise.

refactor CTFE-specific intrinsics to different file [#166160](https://github.com/rust-lang/rust/pull/166160) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5c56312f346d7cc8209d9fc0fd660c72e6fc6950&end=8094772265f33f6ae9e2d586d7aa1e91e7349f09&stat=instructions:u)
Merged as part of rollup [#166265](https://github.com/rust-lang/rust/pull/166265)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 3     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.1%, -0.1%] | 8     |
| All  (primary)                 | -     | -              | 0     |

`include-blob` regression is noise.

[PAC] Ignore run-make tests that expect static linking on `pauthtest` [#166260](https://github.com/rust-lang/rust/pull/166260) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=5c56312f346d7cc8209d9fc0fd660c72e6fc6950&end=d61a701c141a3a857e5fbf5e52571bf958edd55e&stat=instructions:u)
Merged as part of rollup [#166265](https://github.com/rust-lang/rust/pull/166265)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.1%  | [0.1%, 0.1%]   | 3     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.1%, -0.1%] | 8     |
| All  (primary)                 | -     | -              | 0     |

`include-blob` regression is noise.

Support `NonNull` pointers as `asm!` input operands [#165008](https://github.com/rust-lang/rust/pull/165008) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=01afe534803b93889b85f6028117251cfbd431da&end=4963997f6a27cab2e1744cbb709cabadd6f1f88f&stat=instructions:u)
Merged as part of rollup [#166350](https://github.com/rust-lang/rust/pull/166350)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.2%, 0.2%]   | 3     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.2%] | 1     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | 0.1%  | [-0.2%, 0.2%]  | 4     |

The regressions are in tiny `incr-patched|unchanged` runs, `incr-full` improves.
Cachegrind shows most of the change in `malloc_default`.
Changes like this are not unusual, I don't think we need to dig deeper.

Add red-green mark when dumping dep graph. Show DefIds if available [#165930](https://github.com/rust-lang/rust/pull/165930) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=01afe534803b93889b85f6028117251cfbd431da&end=07db0e244790db25c75db4e661a56c06063d181d&stat=instructions:u)
Merged as part of rollup [#166350](https://github.com/rust-lang/rust/pull/166350)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.8%  | [0.1%, 1.1%]   | 8     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.1%] | 3     |
| All  (primary)                 | -     | -              | 0     |

`include-blob` and `ctfe-stress-` results are noise.

Don't load/store a LLVM aggregate type when returning an array from a generic SIMD intrinsic [#165923](https://github.com/rust-lang/rust/pull/165923) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=01afe534803b93889b85f6028117251cfbd431da&end=0518f56cb65df6fb6649b6f86599112baa7a17ac&stat=instructions:u)
Merged as part of rollup [#166350](https://github.com/rust-lang/rust/pull/166350)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.8%  | [0.1%, 1.1%]   | 8     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.1%] | 3     |
| All  (primary)                 | -     | -              | 0     |

`include-blob` and `ctfe-stress-` results are noise.

match: Use an aggregate equality comparison for constant array/slice patterns [#155216](https://github.com/rust-lang/rust/pull/155216) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=4750a2bd7802269584865dcdaffa556c02105bf9&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -0.5% | [-1.2%, -0.2%] | 4     |
| Improvements (secondary) | -0.9% | [-1.2%, -0.1%] | 8     |
| All  (primary)                 | -0.5% | [-1.2%, -0.2%] | 4     |

Noise again, already triaged by `@JonathanBrouwer`

Lower to `hir::Param`s for extern functions [#166142](https://github.com/rust-lang/rust/pull/166142) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=72e183490080eb9bbec3374046faa7434ffc5ba0&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.2%]   | 6     |
| Regressions (secondary)  | 1.2%  | [0.1%, 3.0%]   | 15    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.1%, -0.1%] | 8     |
| All  (primary)                 | 0.2%  | [0.1%, 0.2%]   | 6     |

Already triaged by `@JonathanBrouwer`:
"The regressions on externs and libc are expected
The rest is noise, also shared by other members of the rollup"

s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers [#163315](https://github.com/rust-lang/rust/pull/163315) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=1ae83a0bab2f806de0079263a1110ae905bf66ca&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.2%] | 3     |
| Improvements (secondary) | -0.9% | [-1.2%, -0.1%] | 8     |
| All  (primary)                 | -0.2% | [-0.2%, -0.2%] | 3     |

Already triaged by `@JonathanBrouwer`:
"Improvements and regressions are noise"

make conflicting_repr_hints a hard error [#165238](https://github.com/rust-lang/rust/pull/165238) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=2f2dfcc0f4c2e104cd21b4c797e59642c71034a0&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.2%, -0.1%] | 9     |
| All  (primary)                 | -     | -              | 0     |

Already triaged by `@JonathanBrouwer`:
"Improvements and regressions are noise"

Add lint against duplicate parameter names in fns without body [#165366](https://github.com/rust-lang/rust/pull/165366) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=b290e35159f3b4545e5cf51e9197dc1dfad1e2ec&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.2%, 0.2%]   | 2     |
| Regressions (secondary)  | 0.2%  | [0.0%, 0.5%]   | 21    |
| Improvements (primary)   | -0.2% | [-0.2%, -0.2%] | 3     |
| Improvements (secondary) | -1.0% | [-1.0%, -0.9%] | 6     |
| All  (primary)                 | -0.0% | [-0.2%, 0.2%]  | 5     |

`include-blob` and `ctfe-stress` are noise. `libc` and `externs` are real regressions - it makes
sense because they contain a lot of functions without the body (`externs` is just 3k extern function definitions,
`libc` is similar but real world). This is exactly what the lint checks.
I guess there might a way to optimize the lint a bit more, but it doesn't feel super urgent to me.
I'll file an issue, maybe somebody picks it up.

Use core::ptr in implicit_provenance_casts help for no_std crates [#166287](https://github.com/rust-lang/rust/pull/166287) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=e3cc43e3190cdd76b8e8120c9bd379f81edaa370&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.9% | [-1.2%, -0.1%] | 8     |
| All  (primary)                 | -     | -              | 0     |

Already triaged by `@JonathanBrouwer`: "Improvements and regressions are noise"

bootstrap: Stop passing `-Ztrim-paths` to cargo now that it's stable in beta [#166306](https://github.com/rust-lang/rust/pull/166306) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=2f97ad02dcbcf2e9b3600659f9780d978f769e2d&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.9% | [-1.2%, -0.1%] | 8     |
| All  (primary)                 | -     | -              | 0     |

Already triaged by `@JonathanBrouwer`: "Improvements and regressions are noise"

Add `#[must_use]` to `Ip*Addr::as_octets` methods [#166309](https://github.com/rust-lang/rust/pull/166309) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=fc65b317e96f879e2998df563aac1c9cac853ed2&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.1%, -0.1%] | 8     |
| All  (primary)                 | -     | -              | 0     |

Already triaged by `@JonathanBrouwer`: "Improvements and regressions are noise"

Include Build IDs in VEX V5 executables [#166331](https://github.com/rust-lang/rust/pull/166331) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=f5b67d096e8cfafd177fffd697bb6110651ca7da&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.1%, -0.1%] | 8     |
| All  (primary)                 | -     | -              | 0     |

Already triaged by `@JonathanBrouwer`: "Improvements and regressions are noise"

compiletest: Remove some old special-case code paths [#166349](https://github.com/rust-lang/rust/pull/166349) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ce66487ebbd7541212d22d01c39a808057d69f1f&end=74956b2477263b9fe890d7025c3c726a78bdadc5&stat=instructions:u)
Merged as part of rollup [#166368](https://github.com/rust-lang/rust/pull/166368)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | -     | -              | 0     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 4     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.8% | [-1.2%, -0.1%] | 8     |
| All  (primary)                 | -     | -              | 0     |

Already triaged by `@JonathanBrouwer`: "Improvements and regressions are noise"


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated issues this time.
[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- "Clarify our intended interpretation of the `optimize` attribute" [rust#166079](https://github.com/rust-lang/rust/issues/166079)
  - Nominated to discuss the stabilization with T-compiler (@**davidtwco**  @**Boxy**)
  - For context, also the discussion on the beta backport [on Zulip](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23165592.3A.20beta-nominated/near/638354335)

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-asc+label%3AS-waiting-on-review+draft%3Afalse+label%3AT-compiler)
- "Assert redundant incremental check" [rust#156599](https://github.com/rust-lang/rust/pull/156599) (last review activity: 6 months ago)
  - cc @**cjgillot**
- "Avoid mono collection hangs from recursive type growth" [rust#156993](https://github.com/rust-lang/rust/pull/156993) (last review activity: 6 months ago)
  - rerolled, I guess it's up for grab

Next meeting's agenda draft: [hackmd link](https://hackmd.io/6JH1V5TXRouTxFEMJqXSQg)
