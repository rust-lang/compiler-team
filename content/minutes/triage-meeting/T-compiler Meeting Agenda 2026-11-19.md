---
tags: weekly, rustc
type: docs
note_id: XXX-NOTEID-XXX
---

# T-compiler Meeting Agenda 2026-11-19

## Add notes asynchronously here


## Announcements

- Reminder: if you see a PR/issue that seems like there might be legal implications due to copyright/IP/etc, please let us know (or at least message @_**davidtwco** or @_**Boxy** so we can pass it along).

## MCPs/FCPs

- New MCPs (take a look, see if you like them!)
  - "Support pseudo-probe based context sensitive sample profile from LLVM" [compiler-team#1048](https://github.com/rust-lang/compiler-team/issues/1048) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Support.20pseudo-probe.20based.20context.20sensi.E2.80.A6.20compiler-team.231048/with/638847965))

- Old MCPs (not seconded, take a look)
  - "More strongly point people to link to Tracking Issues in the PR template" [compiler-team#1009](https://github.com/rust-lang/compiler-team/issues/1009) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/More.20strongly.20point.20people.20to.20link.20to.20Tr.E2.80.A6.20compiler-team.231009/with/608085127)) (last review activity: 4 months ago)
  - "Add -Z stack-protector-guard" [compiler-team#1013](https://github.com/rust-lang/compiler-team/issues/1013) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20-Z.20stack-protector-guard.20compiler-team.231013/with/609661756)) (last review activity: 3 months ago)
  - "LLVM AllocToken and Heap Partitioning Support for Rust" [compiler-team#1032](https://github.com/rust-lang/compiler-team/issues/1032) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/LLVM.20AllocToken.20and.20Heap.20Partitioning.20Su.E2.80.A6.20compiler-team.231032/with/616646338)) (last review activity: about 55 days ago)
  - "Expose `target_abi = "pauthtest"`" [compiler-team#1033](https://github.com/rust-lang/compiler-team/issues/1033) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Retroactive.20MCP.20for.20the.20addition.20of.20.60Llv.E2.80.A6.20compiler-team.231033/with/617152754)) (last review activity: about 55 days ago)
  - "Group similar `target_arch`es with `target_family`" [compiler-team#1034](https://github.com/rust-lang/compiler-team/issues/1034) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Group.20similar.20.60target_arch.60es.20with.20.60targ.E2.80.A6.20compiler-team.231034/with/621943054)) (last review activity: about 55 days ago)
  - "Restructure the unstable PowerPC target features" [compiler-team#1046](https://github.com/rust-lang/compiler-team/issues/1046) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Restructure.20the.20unstable.20PowerPC.20target.20.E2.80.A6.20compiler-team.231046/with/633217086)) (last review activity: about 27 days ago)

- Pending FCP requests (check your boxes!)
  - merge: [emit fake reads for indexing after every bounds-check (rust#161857)](https://github.com/rust-lang/rust/pull/161857#issuecomment-6063306787)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - no pending concerns
  - merge: [put guards' fake reads in the failure block and only put necessary fake reads in the success block (rust#163948)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6063423617)
    - @_**|116266** @_**|124288** @_**|326176** @_**|216206** @_**|232957**
    - concerns: [details-and-motivation (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801) [complexity (by jackh726)](https://github.com/rust-lang/rust/pull/163948#issuecomment-6184460801)
  - merge: [don't ignore ambiguity during MIR type check (rust#164055)](https://github.com/rust-lang/rust/pull/164055#issuecomment-6773021745)
    - @_**|116266** @_**|124288** @_**|326176**
    - no pending concerns
  - merge: [error when a command line flag lowers a `-F` forbid (rust#165669)](https://github.com/rust-lang/rust/pull/165669#issuecomment-6915001737)
    - @_**|116266** @_**|124288** @_**|125250** @_**|119031** @_**|116122** @_**|370197** @_**|259697** @_**|343125**
    - no pending concerns
  - merge: [Stabilize stack-protector (try 2) (rust#165704)](https://github.com/rust-lang/rust/pull/165704#issuecomment-6812165869)
    - @_**|116266** @_**|124288** @_**|119031** @_**|116122** @_**|343125**
    - no pending concerns

- Things in FCP (make sure you're good with it)
  - "Optimize `repr(Rust)` enums by omitting tags in more cases involving uninhabited variants." [compiler-team#922](https://github.com/rust-lang/compiler-team/issues/922) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Optimize.20.60repr.28Rust.29.60.20enums.20by.20omitting.20t.E2.80.A6.20compiler-team.23922))
  - "Add `target_feature_available_at_call_site`" [compiler-team#1010](https://github.com/rust-lang/compiler-team/issues/1010) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Add.20.60target_feature_available_at_call_si.E2.80.A6.20compiler-team.231010/with/608364780))
    - concern: [debugging-the-llvmir](https://github.com/rust-lang/compiler-team/issues/1010#issuecomment-4897007445)
  - "Promote powerpc64-unknown-linux-gnuelfv2 to tier 2 with host tools" [compiler-team#1049](https://github.com/rust-lang/compiler-team/issues/1049) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Promote.20powerpc64-unknown-linux-gnuelfv2.E2.80.A6.20compiler-team.231049/with/640134850))
  - "Stabilization of the `documentation` scope in `rustc`" [rust#163896](https://github.com/rust-lang/rust/issues/163896)
  - "debugger: stabilize trim-paths unremap file loading" [rust#163910](https://github.com/rust-lang/rust/pull/163910)

- Accepted MCPs
  - None

- MCPs blocked on unresolved concerns
  - "Relative VTables for Rust" [compiler-team#903](https://github.com/rust-lang/compiler-team/issues/903) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Relative.20VTables.20for.20Rust.20compiler-team.23903)) (last review activity: 5 months ago)
    - concern: [needs-champion](https://github.com/rust-lang/compiler-team/issues/903#issuecomment-4613446775)
  - "Publish `rustc_public` crate v0.1 to crates.io" [compiler-team#949](https://github.com/rust-lang/compiler-team/issues/949) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Publish.20.60rustc_public.60.20crate.20v0.2E1.20to.20crat.E2.80.A6.20compiler-team.23949)) (last review activity: 3 months ago)
    - concern: [ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-4106240317)
    - concern: [resolve ease of refreshing in tree rustc_public to match actual rustc](https://github.com/rust-lang/compiler-team/issues/949#issuecomment-5330480749)
  - "Single-byte counter support in coverage instrumentation" [compiler-team#1002](https://github.com/rust-lang/compiler-team/issues/1002) ([Zulip](https://rust-lang.zulipchat.com/#narrow/stream/233931-xxx/topic/Single-byte.20counter.20support.20in.20coverage.20.E2.80.A6.20compiler-team.231002)) (last review activity: 4 months ago)
    - concern: [state-of-the-impl](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4905511221)
    - concern: [question-boolean-valued-counters](https://github.com/rust-lang/compiler-team/issues/1002#issuecomment-4807853132)

- Finalized FCPs (disposition merge)
  - [T-compiler] "s390x: replace -Ctarget-feature=+backchain with -Cforce-frame-pointers" [rust#163315](https://github.com/rust-lang/rust/pull/163315)

## Backport nominations

[T-compiler beta](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Abeta-nominated+-label%3Abeta-accepted+label%3AT-comp
iler) / [T-compiler stable](https://github.com/rust-lang/rust/issues?q=is%3Apr+label%3Astable-nominated+-label%3Astable-accepted+label%3AT-compiler)
- :beta: "Update LLVM submodule" [rust#166058](https://github.com/rust-lang/rust/pull/166058)
  - Authored by nikic
  - Voting [Zulip topic](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23166058.3A.20beta-nominated/near/640761294), approved
 - Potential beta-backport of [#163910](https://github.com/rust-lang/rust/pull/163910): debugger: stabilize trim-paths unremap file loading
     - It's now [in FCP](https://github.com/rust-lang/rust/pull/163910#issuecomment-6949593511), it will land in 1.102
     - How do we feel about a beta-backport so it lands in 1.101? the version where the Cargo side landed ([cargo#17488](https://github.com/rust-lang/cargo/pull/17488))
     - It's a nice to have, it's not required, users that really wants it can copy our python [scr](https://github.com/rust-lang/rust/blob/646bb8409b143093219faff19f3a685b874109d6/src/etc/gdb_trim_paths.py)[ipts](https://github.com/rust-lang/rust/blob/646bb8409b143093219faff19f3a685b874109d6/src/etc/lldb_trim_paths.py)
- No stable nominations for `T-compiler` this time.

## PRs S-waiting-on-t-compiler

[T-compiler](https://github.com/rust-lang/rust/pulls?q=is%3Aopen+label%3AS-waiting-on-t-compiler)
- [Issues in progress or waiting on other teams](https://hackmd.io/XYr1BrOWSiqCrl8RCWXRaQ)

## Issues of Note

### Short Summary

- [2 T-compiler P-critical issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical)
  - [1 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-critical+no%3Aassignee)
- [71 T-compiler P-high issues](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high)
  - [50 of those are unassigned](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AT-compiler+label%3AP-high+no%3Aassignee)
- [1 P-critical, 0 P-high, 0 P-medium, 0 P-low regression-from-stable-to-beta](https://github.com/rust-lang/rust/labels/regression-from-stable-to-beta)
- [1 P-critical, 1 P-high, 3 P-medium, 2 P-low regression-from-stable-to-nightly](https://github.com/rust-lang/rust/labels/regression-from-stable-to-nightly)
- [0 P-critical, 39 P-high, 100 P-medium, 28 P-low regression-from-stable-to-stable](https://github.com/rust-lang/rust/labels/regression-from-stable-to-stable)

### P-critical

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-compiler)
- "Cargo is not tested on `aarch64-apple` in CI" [rust#165241](https://github.com/rust-lang/rust/issues/165241)
  - From [comment](https://github.com/rust-lang/rust/issues/165241#issue-6136816949):
    > As a temporary measure so that things can get merged, #165233 disables testing the aarch64-apple target on CI.
  - Asked if this can be closed
- "`test-aarch64-msvc-{1,2}` jobs are failing when trying to build with stage 1 compiler" [rust#165953](https://github.com/rust-lang/rust/issues/165953)
  - Will be fixed on the LLVM side in https://github.com/rust-lang/rust/issues/165953#issuecomment-6925594391 (see [comment](https://github.com/rust-lang/rust/issues/165953#issuecomment-6925594391))

[T-types](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AP-critical+label%3AT-types)
- No `P-critical` issues for `T-types` this time.

### P-high regressions

[P-high beta regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-beta+label%3AP-high+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc)
- No `P-high` beta regressions this time.

[Unassigned P-high nightly regressions](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3Aregression-from-stable-to-nightly+label%3AP-high+no%3Aassignee+-label%3AT-infra+-label%3AT-libs+-label%3AT-release+-label%3AT-rustdoc+-label%3AT-bootstrap)
- No unassigned `P-high` nightly regressions this time.

## Performance logs

> [2026-11-16 Triage Log](https://github.com/rust-lang/rustc-perf/tree/master/triage/2026)

A generally positive week, with improvements significantly outweighing
regressions for an average of -1.1% instructions on primary benchmarks.

Triage done by **@simulacrum**.
Revision range: [54d0b7ed..6ca2b346](https://perf.rust-lang.org/?start=54d0b7edad511e84181ad50ec8413ef10f93b367&end=6ca2b34602bf2f3591ffa7359c166b6409a44b0a&absolute=false&stat=instructions%3Au)

**Summary**:

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.8%  | [0.2%, 6.0%]   | 21    |
| Regressions (secondary)  | 0.3%  | [0.2%, 0.4%]   | 35    |
| Improvements (primary)   | -1.3% | [-5.3%, -0.2%] | 154   |
| Improvements (secondary) | -1.2% | [-4.2%, -0.1%] | 192   |
| All  (primary)                 | -1.1% | [-5.3%, 6.0%]  | 175   |

5 Regressions, 12 Improvements, 4 Mixed; 0 of them in rollups
147 artifact comparisons made in total

#### Regressions

Prepare to make `rustc_trivial_field_reads` usable in user code [#164217](https://github.com/rust-lang/rust/pull/164217) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b6c79e88af6825838aed7c6a159e7e0b00259443&end=b076b102716c2faf55d3d88e74b01bb431def7eb&stat=instructions:u)
Merged as part of rollup [#165760](https://github.com/rust-lang/rust/pull/165760)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.1%, 0.3%]   | 16    |
| Regressions (secondary)  | 0.3%  | [0.1%, 0.9%]   | 21    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.3% | [-0.3%, -0.3%] | 2     |
| All  (primary)                 | 0.2%  | [0.1%, 0.3%]   | 16    |

Not entirely clear how real the regressions are -- the rollup this landed in
contained other regressing PRs, so hard to look at history and tell. The
regressions seem likely to be unavoidable if we are polishing a new user-facing
feature used by Debug and other common derives, though, if I'm interpreting
what this PR does correctly (the description is not super clear IMO). As such
going to mark this as triaged from a perf perspective, I don't see follow up
yielding interesting results.

`Move` trait feature gate [#165569](https://github.com/rust-lang/rust/pull/165569) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b6c79e88af6825838aed7c6a159e7e0b00259443&end=98ea6740c5e0b398dfca2cb0deb5995886291c1c&stat=instructions:u)
Merged as part of rollup [#165760](https://github.com/rust-lang/rust/pull/165760)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 0.3% | [0.1%, 0.6%] | 13    |
| Regressions (secondary)  | 0.3% | [0.2%, 0.5%] | 8     |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 0.3% | [0.1%, 0.6%] | 13    |

Regressions seem expected and largely unavoidable for touching code that's
commonly exercised without the feature gate, and magnitude is not particularly
large.

fix incorrect byte count suffix on MSVC [#165458](https://github.com/rust-lang/rust/pull/165458) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b6c79e88af6825838aed7c6a159e7e0b00259443&end=ceb2a180e363ac2effac67b53cc18e35bd9935f0&stat=instructions:u)
Merged as part of rollup [#165760](https://github.com/rust-lang/rust/pull/165760)

| (instructions:u)                   | mean | range        | count |
|:----------------------------------:|:----:|:------------:|:-----:|
| Regressions (primary)    | 1.1% | [0.2%, 3.6%] | 35    |
| Regressions (secondary)  | 1.4% | [0.1%, 9.1%] | 48    |
| Improvements (primary)   | -    | -            | 0     |
| Improvements (secondary) | -    | -            | 0     |
| All  (primary)                 | 1.1% | [0.2%, 3.6%] | 35    |

Correctness fix, but shouldn't have had impact on Linux. This has since been
reverted in [#165856](https://github.com/rust-lang/rust/pull/165856) pending a
performance fix.

Revert #164014 (noop &T -> &T reborrows) [#165801](https://github.com/rust-lang/rust/pull/165801) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=e88737b98536eae309f98e207b8af6a2cafa0350&end=9f5e966d58e5cdf21160ba12907661b0720e8c69&stat=instructions:u)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.7%  | [0.2%, 4.1%]   | 158   |
| Regressions (secondary)  | 1.5%  | [0.1%, 7.5%]   | 106   |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.6% | [-0.6%, -0.5%] | 2     |
| All  (primary)                 | 0.7%  | [0.2%, 4.1%]   | 158   |

Revert carries expected regression; a future re-land will reintroduce
improvements once the remaining blockers are resolved.

view-types: lower view types from HIR [#165565](https://github.com/rust-lang/rust/pull/165565) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d3622156fd2c96d8653efd3868341978763d63bc&end=885e31b6687683b7920d3ae8d25f6bdcc4ba850c&stat=instructions:u)
Merged as part of rollup [#165918](https://github.com/rust-lang/rust/pull/165918)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.2%, 0.3%]   | 2     |
| Regressions (secondary)  | 0.2%  | [0.1%, 0.3%]   | 26    |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.2% | [-0.2%, -0.2%] | 1     |
| All  (primary)                 | 0.2%  | [0.2%, 0.3%]   | 2     |

This is making only rustdoc a little slower. It's not clear why at this time,
but given the magnitude of the regressions and being limited mostly to
secondary benchmarks (with exception of helloworld), likely not worth further
investigation.

#### Improvements

- skip reachable_set calculation during metadata encoding when unused [#165602](https://github.com/rust-lang/rust/pull/165602) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=4de0e38612353dc524009a12ad43f0c05a5f8c6e&end=fd4400dce238d263ff4239ac9eb902cb9547daf2&stat=instructions:u)
- Restore the fast path of `QueryTypeOp` [#165672](https://github.com/rust-lang/rust/pull/165672) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=495625e3cba369dad96c4d1e8030e8fe1816ab2c&end=fefe61bee03e8d6ff1f3f16bcedc8cb05e3f7bf3&stat=instructions:u)
- Avoid repeated gated spans snapshots during macro matching [#165663](https://github.com/rust-lang/rust/pull/165663) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=fefe61bee03e8d6ff1f3f16bcedc8cb05e3f7bf3&end=713ca2a7751f287b4a6a65bc09486df2e5c07719&stat=instructions:u)
Merged as part of rollup [#165698](https://github.com/rust-lang/rust/pull/165698)
- Don't emit no-op `&T` → `&T` reborrows [#164014](https://github.com/rust-lang/rust/pull/164014) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=ac8310ba643a3796cbe77d2e06944d7c8513999f&end=b6c79e88af6825838aed7c6a159e7e0b00259443&stat=instructions:u)
- Move `check_attr` to attribute parsing [#165693](https://github.com/rust-lang/rust/pull/165693) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b6c79e88af6825838aed7c6a159e7e0b00259443&end=35009185033f8f7f7dcc1b6bfe7b68c3d1bf891b&stat=instructions:u)
Merged as part of rollup [#165760](https://github.com/rust-lang/rust/pull/165760)
- Replace `match_span_kind` macro with `SpanKind` [#165805](https://github.com/rust-lang/rust/pull/165805) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=9f5e966d58e5cdf21160ba12907661b0720e8c69&end=acd4224e578033cb6a801874f8ef1b6b693e2f7d&stat=instructions:u)
Merged as part of rollup [#165821](https://github.com/rust-lang/rust/pull/165821)
- Add support for `annotate-snippets`'s `no-graphics` output format [#165708](https://github.com/rust-lang/rust/pull/165708) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=6b05f82b4f2d1309cdbddece388c9e4d26f481fc&end=b4fe65c19d1bb6e720c843086b785493c453028d&stat=instructions:u)
- Revert "fix incorrect byte count suffix on MSVC" [#165856](https://github.com/rust-lang/rust/pull/165856) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b4fe65c19d1bb6e720c843086b785493c453028d&end=29a5d066d98b58d948d285ba22390a5f849f5938&stat=instructions:u)
- avoid deep resolution for trivially sized goals [#164349](https://github.com/rust-lang/rust/pull/164349) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=75bb7a374ff3f5363432a17e8000b50a60a4530c&end=d3622156fd2c96d8653efd3868341978763d63bc&stat=instructions:u)
- reflection: reflect attributes from adts, fields, and variants [#165810](https://github.com/rust-lang/rust/pull/165810) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d3622156fd2c96d8653efd3868341978763d63bc&end=9b241afb57118d4bdf485a8a147cdcf159abd3da&stat=instructions:u)
Merged as part of rollup [#165918](https://github.com/rust-lang/rust/pull/165918)
- Some attribute related cleanups [#165872](https://github.com/rust-lang/rust/pull/165872) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=d3622156fd2c96d8653efd3868341978763d63bc&end=1c1aa3f6324c697d2d5b78f3d3df161f5c8cce15&stat=instructions:u)
Merged as part of rollup [#165918](https://github.com/rust-lang/rust/pull/165918)

#### Mixed

`rustc_builtin_macros` cleanup, part 9 [#165161](https://github.com/rust-lang/rust/pull/165161) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=fefe61bee03e8d6ff1f3f16bcedc8cb05e3f7bf3&end=f91f1a6db568fd9e9f2bfc69f344eba48f6435f2&stat=instructions:u)
Merged as part of rollup [#165698](https://github.com/rust-lang/rust/pull/165698)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.3%  | [0.2%, 0.3%]   | 4     |
| Regressions (secondary)  | 0.0%  | [0.0%, 0.0%]   | 1     |
| Improvements (primary)   | -0.2% | [-0.2%, -0.2%] | 3     |
| Improvements (secondary) | -0.3% | [-0.4%, -0.1%] | 8     |
| All  (primary)                 | 0.1%  | [-0.2%, 0.3%]  | 7     |

Already triaged:

> Matches expectation
> The libc incremental regressions weren't present in the original benchmark run, but I don't think those are worth looking in to.

- <https://github.com/rust-lang/rust/pull/165161#issuecomment-6751676933>

[rustdoc] Render `Deref` methods on aliased items [#163571](https://github.com/rust-lang/rust/pull/163571) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=fefe61bee03e8d6ff1f3f16bcedc8cb05e3f7bf3&end=55d4d536c7affe668cf7c841b69639a26fc3c00f&stat=instructions:u)
Merged as part of rollup [#165698](https://github.com/rust-lang/rust/pull/165698)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 2.6%  | [0.7%, 6.0%]   | 5     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -1.7% | [-1.7%, -1.7%] | 1     |
| All  (primary)                 | 2.6%  | [0.7%, 6.0%]   | 5     |

Seems expected that this would cause regressions for (presumably) crates containing such items. Marking as triaged.

add `core::arch::{x86, x86_64}::x87_f80` [#163992](https://github.com/rust-lang/rust/pull/163992) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b6c79e88af6825838aed7c6a159e7e0b00259443&end=ff26eab81ea83c3cd8f47c2f36b03ca18ec4c751&stat=instructions:u)
Merged as part of rollup [#165760](https://github.com/rust-lang/rust/pull/165760)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.2%, 0.2%]   | 3     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -0.2% | [-0.3%, -0.2%] | 4     |
| Improvements (secondary) | -     | -              | 0     |
| All  (primary)                 | -0.0% | [-0.3%, 0.2%]  | 7     |

Standard-ish sporadic regressions from larger standard library API surface area
and slightly more complex code in various float-touching paths in the compiler
to support the new types.

Change the span building of paths from first-to-last to chained [#165047](https://github.com/rust-lang/rust/pull/165047) [(Comparison Link)](https://perf.rust-lang.org/compare.html?start=b6c79e88af6825838aed7c6a159e7e0b00259443&end=6842318cddf906241ca2f42dac8e806ac7d6a8ec&stat=instructions:u)
Merged as part of rollup [#165760](https://github.com/rust-lang/rust/pull/165760)

| (instructions:u)                   | mean  | range          | count |
|:----------------------------------:|:-----:|:--------------:|:-----:|
| Regressions (primary)    | 0.2%  | [0.2%, 0.2%]   | 3     |
| Regressions (secondary)  | -     | -              | 0     |
| Improvements (primary)   | -     | -              | 0     |
| Improvements (secondary) | -0.1% | [-0.1%, -0.1%] | 1     |
| All  (primary)                 | 0.2%  | [0.2%, 0.2%]   | 3     |

Regressions are acceptably small for what looks like a correctness fix.


## Nominated Issues

[T-compiler](https://github.com/rust-lang/rust/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- "Clarify our intended interpretation of the `optimize` attribute" [rust#166079](https://github.com/rust-lang/rust/issues/166079)
  - Nominated to discuss the stabilization with T-compiler (@**davidtwco**  @**Boxy**)
  - For context, also the discussion on the beta backport [on Zulip](https://rust-lang.zulipchat.com/#narrow/channel/474880-t-compiler.2Fbackports/topic/.23165592.3A.20beta-nominated/near/638354335)

[RFC](https://github.com/rust-lang/rfcs/issues?q=is%3Aopen+label%3AI-compiler-nominated)
- No I-compiler-nominated RFCs this time.

### Oldest PRs waiting for review

None this week

Next meetings' agenda draft: [hackmd link](https://hackmd.io/vXkGez-0TlKX6BbHdWbPnQ)
