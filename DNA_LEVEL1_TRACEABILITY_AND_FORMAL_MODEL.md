# DNA Level 1 — constitution, implementation traceability and formal research model

**Scope:** MECH-ENG-DNA, beam-wall-mount V2 development, not an engineering release.  
**Inspected implementation baseline:** [efd82d7b33b226e736ee28fe08d0a2bf2fd195a7](https://github.com/seyeala/MECH-ENG-DNA/commit/efd82d7b33b226e736ee28fe08d0a2bf2fd195a7), originally transferred from V2.  
**Authority:** [DNA Assurance Constitution and Control Framework: Consolidated Levels 1 and 2 with a Formal Research Model, November 28, 2026](https://drive.google.com/file/d/1cmtugIm8e-0EKqsLx1lg1K-robteGH8n/view), LaTeX source SHA-256: ed34bd441c465793c3f979159c846501439a83fea2cae7bc9e3e2a87a8c8d4c8. See “Level 1 DNA: Assurance Policy and Principles” and “Formal Objective and Mathematical Research Model.” The source manuscript, not this mapping, is the constitutional authority.

## 1. What Level 1 DNA is

Level 1 (D1) is the technology-independent constitutional core governing how knowledge is constructed, checked, admitted, revised and preserved. It constrains claims, evidence, authority, uncertainty, history and evolution independently of the model, software stack or engineering domain. Level 2 (D2) provides reusable, revisable control mechanisms implementing those constraints; Level 3 (P) specializes them to the domain and problem. The runtime (FreeCAD, CadQuery/Open CASCADE, Gmsh, CalculiX, Python, GitHub, human reviewers and AI models) is outside the DNA. A model's proposal, a successful command or a passing calculation does not automatically become accepted project knowledge.

The 19 constitutional principles below follow the manuscript's numbered headings and summarize their normative meaning. These are **not** the project's R01–R19 engineering requirements, even though both sets have 19 entries. R01–R19 remain separately frozen in [requirement.md](requirement.md). Level 1 is not a system-specific grading rubric or a new numerical safety factor.

### How to read this map

- **D** = deterministic executable check; **S** = semantic or competent-human judgment; **H** = hybrid, automated structure with semantic judgment; **P** = procedural/documented control.
- **Implemented (bounded)** = a concrete mechanism exists in the named scope, not certification of every constitutional clause. **Partial** = some material enforcement or evidence is absent. **Not established** = the required general mechanism is not demonstrated by reviewed files. Never interpret partial, unmeasured or not established as PASS.
- The paths and symbol names are anchored to the inspected commit above. Evidence entries name *retained* tests or results, not executions performed for this documentation change. A missing or stale result remains blocked/error as appropriate. Negative-test fixtures are not physical observations.
- When revising this document, inspect the changes and their dependencies rather than rereading and regrading every unchanged artifact. Reuse a previous assurance record only if its exact target identity, methodology, material dependencies, context and scope remain applicable (L1-04/L1-06/L1-10). Unknown dependency coverage requires explicit impact uncertainty. This is a proposed operating rule here, not a claim that a general incremental scheduler already exists.

## 2. Level 1 constitutional principles → actual repository mechanisms

| ID and constitutional principle | What must remain true | Where implemented (files and symbols; Level 2 controls) | Evidence, limits and required work | Status |
| --- | --- | --- | --- | --- |
| L1-01 Evidence-bounded claims | Claims may not exceed their evidence or omit assumptions, alternatives and limits; mere registration, retrieval or grading proves nothing. | [requirement.md](requirement.md) R03/R05/R06/R08/R13; [scripts/audit_acceptance.py](scripts/audit_acceptance.py) bound_record, measured_fit_status, proof_status (H); [scripts/run_ci.py](scripts/run_ci.py) CI.evidence_checks, CI.physical, CI.corrective_audit (D/H); [scripts/run_fem.py](scripts/run_fem.py) audit (D). L2-7/9/12. | [V2_CORRECTIVE_AUDIT.md](V2_CORRECTIVE_AUDIT.md) A08–A18 rejects unsubstantiated contact/anchor/physical claims; [config/physical_acceptance.json](config/physical_acceptance.json) has null observations. A source hash proves identity, not relevance/truth. Formal per-claim arguments, counterevidence and alternative hypotheses are not generalized. | Partial |
| L1-02 Semantic and artifact-type separation | Separate evidence, observation, fact, assumption, method, interpretation, prediction, grade, authority and decision; never silently convert between classes. | [scripts/ci_support.py](scripts/ci_support.py) check creates observed, criterion, category, status, evidence, next_action and requirements; [scripts/run_ci.py](scripts/run_ci.py) CI.finish separates execution, artifact, numerical, physical and project verdicts; [config/design.json](config/design.json) vs [config/physical_acceptance.json](config/physical_acceptance.json) (D/P). L2-1/7/9/12. | [AI_REFERENCE.md](AI_REFERENCE.md) explicitly distinguishes functional CI from engineering pass. No canonical ontology/typed relation registry covering all artifact kinds. | Partial |
| L1-03 Lifecycle-state separation | Keep proposed, candidate, provisional, validated, qualified, accepted, finalized, blocked, unresolved, rejected, superseded and dead distinct; execution alone does not promote. | [scripts/ci_support.py](scripts/ci_support.py) STATUSES, summarize_checks (D); [scripts/run_ci.py](scripts/run_ci.py) CI.finish, CI.corrective_audit; [config/design_v2_candidate.json](config/design_v2_candidate.json) remains separate from active config; [V2_PUBLICATION.md](V2_PUBLICATION.md) (P). L2-2/12/13. | V2 explicitly development-only; inherited summary BLOCKED. No general transition machine, authority guards or formal state vocabulary for every artifact. | Partial |
| L1-04 Exact-scope applicability | Assurance is bound to exact object, version, capability, configuration, context, intended use and decision; changes require re-evaluation of affected basis. | [scripts/ci_support.py](scripts/ci_support.py) audit_hashes, read_result, require_fresh_result (D); [scripts/audit_acceptance.py](scripts/audit_acceptance.py) bound_record binds design SHA-256, measured_fit_status matches active coupon geometry; [scripts/run_ci.py](scripts/run_ci.py) CI.remember_sources, CI.report_snapshot_checks, CI.finish; [scripts/run_fem.py](scripts/run_fem.py) audit. L2-3/8/15. | test_stale_result_hash_is_detected, test_fit_requires_current_design_and_matching_coupon; see E2 below. Material dependencies outside the hashed inputs, physical authenticity and declared use scope require review; no universal record schema. | Implemented (bounded) |
| L1-05 Complete traceability and provenance | Material objects, transformations and decisions trace origin, inputs, prior state, process/actor, reason, resulting state and downstream use. | [scripts/ci_support.py](scripts/ci_support.py) run_command, sha256; [scripts/run_ci.py](scripts/run_ci.py) CI.remember_sources, CI.finish; [evidence/source_manifest.json](evidence/source_manifest.json), [evidence/reconstruction_provenance.json](evidence/reconstruction_provenance.json), [cad/geometry_manifest.json](cad/geometry_manifest.json), [report/source_snapshot.json](report/source_snapshot.json), [report/google_doc.json](report/google_doc.json) (D/H). L2-1/3/4/14/15. | Logs include times, commands, versions and outputs; V0 original bytes explicitly unrecovered. No complete actor/decision/transformation/downstream-use graph or immutable receipt registry. | Partial |
| L1-06 Dependency and impact visibility | Track material dependency paths; incomplete coverage means impact is unknown, not absent. | [scripts/run_ci.py](scripts/run_ci.py) CI.remember_sources, CI.computational_stage, CI.report_snapshot_checks; [scripts/ci_support.py](scripts/ci_support.py) audit_hashes/read_result; [scripts/run_fem.py](scripts/run_fem.py) audit checks configured levels, inputs and artifacts; [AI_REFERENCE.md](AI_REFERENCE.md) affected-stage rerun rule (D/P). L2-4/13. | Hash maps and R-to-check relationships are useful local dependency records; [scripts/run_ci.py](scripts/run_ci.py) main still reruns broad stages. No complete typed graph, transitive affected-set analysis or change-aware reuse scheduler. Missing links cannot attest no impact. | Partial |
| L1-07 Predeclared and methodology-governed judgment | Predetermine applicable versioned criteria and verification mode; do not weaken rules after seeing results; unqualified methods stay blocked. | [requirement.md](requirement.md) numerical gates and [frozen_requirements.sha256](frozen_requirements.sha256); [scripts/run_ci.py](scripts/run_ci.py) CI.artifacts, CI.units, CI.computational_stage; [scripts/audit_acceptance.py](scripts/audit_acceptance.py) press_fit_status, proof_status require approved plan; [scripts/check_v1_regression.py](scripts/check_v1_regression.py) check (D/H). L2-8/9/10/11. | test_increased_service_load_cannot_pass_unchanged_envelope, test_proof_needs_cases_and_actual_measurements; E2/E3. No global pre-selection ledger, methodology/rubric qualification registry or enforced plan-before-observation time; approval text not authenticated. | Partial |
| L1-08 Separation of authority and competence | Distinguish production, execution, verification, review, acceptance, waiver, release, revocation and migration; bind competent actors and independence to exact responsibilities. | [scripts/check_geometric_fit.py](scripts/check_geometric_fit.py) run independently imports delivered STEP; [scripts/audit_acceptance.py](scripts/audit_acceptance.py) press_fit_status/proof_status require approved_by, and bound_record requires operator/date/evidence; [V2_CORRECTIVE_AUDIT.md](V2_CORRECTIVE_AUDIT.md) requires competent reviewer (H/P). L2-5/12. | test_press_fit_can_close_only_with_qualified_records, test_proof_needs_cases_and_actual_measurements. A different kernel is not proof of independent human approval. No authenticated roles/capabilities, competence checks, conflict-of-interest or release authority registry. | Partial |
| L1-09 Fail-closed assurance deficits | Missing evidence, validation, authority, identification or method is not success; residual risk/waiver is separate. | [scripts/ci_support.py](scripts/ci_support.py) summarize_checks, read_result, validate_record, require_fresh_result; [scripts/run_ci.py](scripts/run_ci.py) CI.guarded, CI.physical, CI.corrective_audit, CI.finish; [scripts/audit_acceptance.py](scripts/audit_acceptance.py) bound_record (D/H). L2-2/9/10/11/12. | test_missing_physical_evidence_cannot_be_pass, test_blocked_only_is_nonzero, test_missing_stage_result_is_execution_error, test_silent_exit_cannot_reuse_an_old_result. Actual release remains blocked. No general waiver registry. | Implemented (bounded) |
| L1-10 Immutable accepted baselines | Corrections create versioned successors with previous state, rationale and renewed validation, not silent edits to accepted state. | [frozen_requirements.sha256](frozen_requirements.sha256); [scripts/run_ci.py](scripts/run_ci.py) CI.artifacts/CI.finish; [scripts/package_project.py](scripts/package_project.py) verify, manifest_issues, main checks frozen requirement hash; [scripts/check_v1_regression.py](scripts/check_v1_regression.py) BASELINE_HASH and check; Git parent history and distinct v1-reference/v2-candidate configs (D/P). L2-3/13/14/15. | V2 keeps original requirements and active v1 design. Inherited manifest is intentionally stale, not a V2 release; Git history alone is not a permission-enforced immutable archive. Need formal promotion/read-only accepted storage policy beyond these hashes. | Implemented (bounded) |
| L1-11 Historical completeness | Retain failures, rejected candidates, negative findings, disputes, waivers, corrections, reversals and abandoned paths with distinct dispositions. | [V2_DEVELOPMENT.md](V2_DEVELOPMENT.md), [V2_CORRECTIVE_AUDIT.md](V2_CORRECTIVE_AUDIT.md) A01–A20 and CA-02 exclusion; [results/v2_iteration_01.json](results/v2_iteration_01.json), [results/v2_iteration_02.json](results/v2_iteration_02.json), [logs/v2_consolidated_audit.log](logs/v2_consolidated_audit.log), Git history; CI.finish saves feedback (D/P). L2-1/2/13/14. | Initial uncovered coupon intervals, failed full run and missing original V0 artifacts are recorded. No enforced append-only event history, full rejection/waiver taxonomy or completeness guarantee. Mutable latest outputs cannot substitute for historical receipts. | Partial |
| L1-12 Governed system evolution | Make explicit, bounded, reviewable changes that do not self-certify, erase evidence or bypass admission rules. | [scripts/corrective_actions.py](scripts/corrective_actions.py) evaluate, nominal_candidate; [scripts/run_analytical_regression.py](scripts/run_analytical_regression.py) run; [scripts/check_v1_regression.py](scripts/check_v1_regression.py) check; [scripts/run_ci.py](scripts/run_ci.py) CI.corrective_audit; [V2_DEVELOPMENT.md](V2_DEVELOPMENT.md) candidate isolation and activation procedure (D/P/H). L2-13. | CA-02 excluded; current v2 candidate inactive; E2/E3. No machine-enforced proposal → impact → review → authority decision → admission/rollback process. | Partial |
| L1-13 Explicit scope, assumptions and limits | Declare purpose, scope, assumptions, dependencies, permitted/prohibited uses, limitations and stopping conditions; no extrapolation beyond bounded context. | [requirement.md](requirement.md) R05 numerical and physical scope; [scripts/corrective_actions.py](scripts/corrective_actions.py) WIDTH_TOL, MEAS_UNCERT, MIN_RIB_OVERLAP, PLATE_TOL; [scripts/audit_acceptance.py](scripts/audit_acceptance.py) opening_status and measured_fit_status; [V2_DEVELOPMENT.md](V2_DEVELOPMENT.md), [V2_CORRECTIVE_AUDIT.md](V2_CORRECTIVE_AUDIT.md), [results/v2_kernel_checks.json](results/v2_kernel_checks.json) (D/P/H). L2-4/5/7/8/16/17. | 44 assumed symmetric opening sizes do not establish manufactured retention; typical PETG reference not a certified allowable; actual anchors/contact open. Not all methods/capabilities have a formal scope registry. | Implemented (bounded) |
| L1-14 Reproducibility and inspectability | Declare exact, semantic, statistical or independent reconstruction conditions, equivalence, tolerance, environment and limits. | [requirements.lock](requirements.lock), [scripts/build_cad.py](scripts/build_cad.py) build/validate_only, [scripts/calculate.py](scripts/calculate.py) calculate, [scripts/run_fem.py](scripts/run_fem.py) execute_case/audit, [scripts/package_project.py](scripts/package_project.py) verify/main; [scripts/ci_support.py](scripts/ci_support.py) run_command; [scripts/check_fem_audit_integrity.py](scripts/check_fem_audit_integrity.py) main (D/P). L2-9/11/14/15. | Retained compressed solver evidence and exact input/output hashes; finest fields reparsed; coarse fields explicitly omitted/regenerable. [results/fem_integrity_negative_controls.json](results/fem_integrity_negative_controls.json) is historical v1. V2 native rebuild/FEM and full regression not run in recorded development execution. Reproduction probability has not been measured. | Partial |
| L1-15 Layer integrity | Constitutional core remains distinct from current technological realization, runtime resources and domain/problem profiles. | This root document now identifies Level 1 independently of [requirement.md](requirement.md), [config/design.json](config/design.json), control code in [scripts/](scripts/) and runtime dependencies in [requirements.lock](requirements.lock) (P). L2-1/6/10/16. | Before this addition, the reviewed project expressed principles within problem-specific rules. This document provides explicit separation/reference, but no canonical reusable D1/D2 package, version-bound Level 2 conformance map or generic enforcement of layer boundaries. | Partial; documentation added |
| L1-16 Temporal integrity of knowledge and decisions | Use only information admissibly available before the committed decision; later evidence triggers successor/replay, never rewrites history. | [scripts/ci_support.py](scripts/ci_support.py) now, run_command, require_fresh_result; [scripts/check_v1_regression.py](scripts/check_v1_regression.py) check requires fresh run ID and completed_at after baseline; [requirement.md](requirement.md) historical supplier price rule; [evidence/reconstruction_provenance.json](evidence/reconstruction_provenance.json) (D/P). L2-11/13/14/17. | test_silent_exit_cannot_reuse_an_old_result, test_stale_result_hash_is_detected; V0 results historical. No event/evidence-release/ingestion/decision-time admissibility ledger or test for plan approval predating measurements. | Partial |
| L1-17 Identification before assertion | Assert a target only if uniquely identifiable from available observations and assumptions; otherwise report conditional/bounded/unknown/blocked. | [scripts/audit_acceptance.py](scripts/audit_acceptance.py) opening_status, measured_fit_status, press_fit_status, proof_status; [scripts/corrective_actions.py](scripts/corrective_actions.py) select_coupon raises if no common compatible size; [scripts/run_ci.py](scripts/run_ci.py) CI.corrective_audit (D/H). L2-4/7/9/17. | test_full_fit_requires_actual_corners, test_missing_and_bad_openings. A07/A08/A13/A14 demonstrate unresolved load path and contact ambiguity. No formal identifiability/defeater model for every target. | Partial |
| L1-18 Falsifiability and non-rescue | Define failure conditions before evaluation; no post-hoc threshold, secondary criterion or reinterpretation rescues failed mandatory primary condition. | [requirement.md](requirement.md) frozen gates; [scripts/run_fem.py](scripts/run_fem.py) numerical_checks and audit recompute retained checks; [scripts/ci_support.py](scripts/ci_support.py) summarize_checks; [scripts/check_fem_audit_integrity.py](scripts/check_fem_audit_integrity.py) mutates isolated copies, expects rejection; [scripts/run_ci.py](scripts/run_ci.py) CI.corrective_audit (D/P). L2-7/8/11/12/13. | test_known_engineering_failure_cannot_be_green, test_solver_failure_does_not_pass, test_increased_service_load_cannot_pass_unchanged_envelope. A prior PASS based on invalid model may need justified revision; never force it green. No general preregistration/adjudication ledger. | Implemented (bounded) |
| L1-19 Conservative system extension | Declare neutral/limiting condition recovering prior valid behavior, or classify incompatibility/replacement/migration and requalify. | [scripts/check_v1_regression.py](scripts/check_v1_regression.py) check compares 208 original PASS IDs, baseline hash, fresh full run, >=53 tests and NEW_TESTS/log evidence; [scripts/run_analytical_regression.py](scripts/run_analytical_regression.py) run compares 13 checks on six candidate configurations; [config/design_v1_reference.json](config/design_v1_reference.json), [scripts/corrective_actions.py](scripts/corrective_actions.py) coupon_library retains original nominal coupons (D/P). L2-3/11/13. | E2/E3: 78 analytical check executions; full 208-ID regression remains unverified. Regression is a finite test of behavior, not a mathematical neutral-limit proof. A previously valid result changed by an invalid model must be versioned and reviewed, not forced green. | Partial |

### Retained evidence and present operational state

- **E1 (historical v1, not V2):** [results/v1_ci_baseline.json](results/v1_ci_baseline.json) and the inherited [results/ci_summary.json](results/ci_summary.json), run 20261119T212645_389218Z, completed 2026-11-19. Audit mode; 43 unit tests; 208 PASS, 0 FAIL, 14 BLOCKED, 0 ERROR; test system functional, numerical screen passed, physical qualification false, engineering release BLOCKED. These are check counts, not empirical truth labels, error probabilities or acceptance coverage in the research model.
- **E2 (development source-level controls):** [logs/v2_consolidated_audit.log](logs/v2_consolidated_audit.log) records 7 acceptance, 13 CI-control and 3 corrective tests passing (23 targeted tests); six candidate configurations each passing 13 inherited analytical checks (78 executions), [results/v2_analytical_regression.json](results/v2_analytical_regression.json). [results/v2_kernel_checks.json](results/v2_kernel_checks.json) records three constructed profile checks plus positive old-core collision negative control; physical qualification false. This is bounded modeled geometry/analytical evidence, not 44 manufactured coupons or actual assembly proof.
- **E3 (recorded gaps):** [results/v2_executed_summary.json](results/v2_executed_summary.json) is earlier development evidence, 16 tests passed and 30 original cases unexecuted after import errors; [V2_CORRECTIVE_AUDIT.md](V2_CORRECTIVE_AUDIT.md) records subsequent tests but still no full native CAD/FEM candidate execution or full qualification; 53 tests and 208-ID fresh gate required by current code. Original supplier/material, actual fit, anchor, scope, contact, load, creep and installation qualification remain open. The workflow definition is not evidence of a hosted run; this documentation update does not claim a hosted result.
- **E4 (evidence integrity):** [scripts/check_fem_audit_integrity.py](scripts/check_fem_audit_integrity.py), [results/fem_integrity_negative_controls.json](results/fem_integrity_negative_controls.json), and [logs/fem_integrity_negative_controls.log](logs/fem_integrity_negative_controls.log) record isolated v1 status/metric mutations and audit detection. No global error-rate estimate follows.

## 3. Formal mathematical model from the manuscript

This is a traceable rendering of the original research definitions and their use in the engineering project, not an assertion that the research model is fully implemented or that the architecture has been empirically proven. The model spans Level 1 and Level 2; do not conflate its research hypotheses with the structural equations in scripts/calculate.py. All unmeasured quantities below remain unmeasured. No new thresholds/weights or assurance probabilities are adopted by this document.

### 3.1 Project state, bounded contributor and governed transition

Let $D=(D_1,D_2)$ be the constitutional and control baseline, $P$ the Level 3 profile, $M$ the bounded possibly stochastic AI/agent, $R_t$ the resources and observations available at decision time $t$, $p\sim\mu$ an instance of the declared project distribution, and $B$ the human, compute, time and access budget.

$$X_t=(O_t,G_t,H_t,C_t)$$

$O_t$ is artifact state, $G_t$ typed dependency and assurance graph, $H_t$ event/decision history, $C_t$ active control, authority and methodology configuration. The original model's bounded candidate, evaluation and authorized update are

$$c_t\sim Q_M(\cdot\mid X_t,R_t,P,p,t),$$

$$z_t\sim V_{D,P}(\cdot\mid X_t,c_t,R_t),$$

$$X_{t+1}=U_{D,P}(X_t,c_t,z_t,a_t).$$

Here $a_t$ is the authorized decision; proposal alone does not authorize promotion.

| Symbol | MECH-ENG-DNA realization | Limit/status |
| --- | --- | --- |
| $D_1,D_2,P$ | Manuscript/this Level 1 reference; scripts/ci_support.py, scripts/run_ci.py and scripts/package_project.py instantiate some Level 2 controls; requirement.md and config/design.json are the domain/problem inputs. | D1 defined; partial D2 and P realization; no canonical D2 baseline/authority registry. |
| $O_t$ | Git snapshots of config, cad, mesh, fem, evidence, results and report. | Concrete snapshots; not all artifacts have typed canonical acceptance status. |
| $G_t$ | CI check requirement IDs, input_hashes, artifact_hashes, executed_source_hashes, evidence/source_manifest.json, cad/geometry_manifest.json, report/source_snapshot.json. | Partial implicit graph, not a complete typed ancestor relation. |
| $H_t$ | Git history, logs, reconstruction record, V2 development/corrective audit and iteration feedback. | Partial; decision and authority events not exhaustively recorded. |
| $C_t$ | Frozen requirements and config; scripts/run_ci.py module-level REQUIREMENTS mapping, check criteria, CI and regression gates, runtime lock. | Current exact files reviewable; no registered methodology/authority set or approval lifecycle. |
| $Q_M$ / $c_t$ | scripts/corrective_actions.py nominal_candidate/evaluate, config/design_v2_candidate.json, V2 iteration records. | Concrete candidate and bounded selection; no instrumented stochastic model-proposal distribution or generic AI controller. |
| $V_{D,P}$ / $z_t$ | CI.computational_stage/physical/corrective_audit; scripts/calculate.py calculate, scripts/check_geometric_fit.py run, scripts/run_fem.py audit/numerical_checks, scripts/audit_acceptance.py; structured results/checks. | Executable bounded verifier; competent semantic/physical review still required. |
| $U_{D,P}$ / $a_t$ | CI.finish verdict, scripts/check_v1_regression.py check, V2_DEVELOPMENT.md activation procedure; candidate kept isolated. | Partial procedural admission; no complete authorized state-update service, signature or authority registry. |
| $M,R_t,p,\mu,B$ | Single beam-wall-mount instance, runtime dependencies/tool_versions and command timing in ci_support.run_command; V2 notes record runtime constraints. | No registered model cohort, project distribution, matched budget or full resource/access ledger. |

This implements pieces of the state-transition model but not an end-to-end autonomous DNA system.

### 3.2 Project-relative normalized outcome vector and procedural capability amplification

Define the DNA policy $\pi_D$ from $(D,P,M,R)$ and a preregistered comparison $\pi_0$ using the same model class, runtime access, instances and comparable budget. For raw benefit metric $x_j$ with preregistered bounds $\ell_j<u_j$ (cost/risk benefit is $1-N_j$):

$$N_j(x_j)=\operatorname{clip}\!\left(\frac{x_j-\ell_j}{u_j-\ell_j},0,1\right).$$

$$\mathbf m(\pi;\mu,B)=\bigl(\widetilde Q,1-R_{\mathrm{FA}},\widetilde K,\widetilde R,\widetilde T,\widetilde F,1-\widetilde H,1-\widetilde C\bigr).$$

Here $Q$ is task utility, $K$ durable knowledge, $R$ reproducibility, $T$ transfer, $F$ failure-learning benefit, $H$ human effort, $C$ resource cost. Use Pareto comparisons or explicit guardrails first; if a scalar is justified, preregister $w_j\ge0$, $\sum_jw_j=1$:

$$S_w(\pi;\mu,B)=\sum_j w_j m_j(\pi;\mu,B).$$

This is a task-relative index, not a universal intelligence measure. Normalize within task class before aggregation. The original procedural effect is

$$\Delta_j(D;M,P,R,B)=m_j(\pi_D;\mu,B)-m_j(\pi_0;\mu,B).$$

Assured procedural amplification requires a preregistered primary gain and guardrails:

$$\Delta_Q\ge\delta_Q>0,\quad R_{\mathrm{FA},D}\le\varepsilon,\quad \Gamma_D\ge\gamma,$$

$$\mathbb E[H_D]\le h_{\max},\quad \mathbb E[C_D]\le c_{\max},\quad \Delta_j\ge-\eta_j\ \text{for every protected metric }j.$$

Paired project instances/seeds or matched conditions are preferred for decomposable metrics; compare ratios at the population level with appropriate uncertainty intervals. An alternative is expansion of the attainable Pareto frontier under budget $B$ without worsening every protected dimension.

**Implementation and status:** CI.finish's check vector/counts and per-requirement feedback, E1/E2 and ci_support.run_command durations are candidate observations, not this normalized outcome vector. No matched $\pi_0$, preregistered bounds, weights, primary metric, evaluation population or guardrail experiment is present in the inspected implementation. $\mathbf m$, $S_w$ and $\Delta_j$ are not measured. V1 versus V2 regression is a compatibility check, not a controlled DNA-versus-no-DNA experiment.

### 3.3 Accepted-error risk and acceptance coverage

In a declared population, let $A=1$ mean accepted and $Y=1$ mean materially adequate by external ground truth or preregistered adjudication:

$$P_{\mathrm{FA}}=\Pr(A=1,Y=0),\qquad R_{\mathrm{FA}}=\Pr(Y=0\mid A=1),\qquad\Gamma=\Pr(A=1).$$

Report the three jointly. If $\Gamma=0$, $R_{\mathrm{FA}}$ is undefined, never zero. If $Y$ cannot be observed or credibly adjudicated, report conditional, ordinal, bounded or unknown assurance, not an invented probability.

**Implementation and status:** CI.finish publishes gate-level results, CI.physical and corrective_audit block unsupported acceptance, audit_acceptance proof_status requires competent plan and physical cases; deliberate-negative controls exercise known failure paths. The retained v1 208 PASS checks are not independent accepted artifacts evaluated against external $Y$, and the 14 BLOCKED checks do not define the research population. No authoritative per-object acceptance and independently adjudicated ground-truth population exists here. $P_{\mathrm{FA}},R_{\mathrm{FA}},\Gamma$ are unmeasured; physical engineering adequacy remains not identified for release. Future work: preregister a representative evaluation population, label acceptance by actual authorized decisions and adjudicate adequacy under an external standard, report coverage and uncertainty jointly.

### 3.4 Durable knowledge and cross-model transfer

Let $K_t\subseteq O_t$ be the accepted knowledge state, $q\sim\nu$ held-out downstream tasks, $M'$ the consumer model, $\rho$ the fixed access/use protocol and $s(q,y)\in[0,1]$ a preregistered task score.

$$V_\nu(K_t;M',\rho)=\mathbb E_{q\sim\nu}\left[s\!\left(q,\rho(M',K_t,q)\right)\right].$$

$$\mathrm{TV}_\nu(K_t;M')=V_\nu(K_t;M',\rho)-V_\nu(\varnothing;M',\rho).$$

$$G_T=\frac{1}{T}\mathbb E\!\left[V_\nu(K_T;M',\rho)-V_\nu(K_0;M',\rho)\right].$$

Retain accepted-error guardrails and fixed consumer protocol; model independence requires positive transfer across a declared family $M'\sim\mathcal M$ rather than only the creator.

**Implementation and status:** AI_REFERENCE.md, requirement.md, typed check records, scripts, source evidence and saved iterations provide actual reusable artifacts. The v1/v2 distinction and exact hashes help identify which knowledge is current. No exhaustive accepted knowledge subset, held-out tasks $\nu$, fixed consumer protocol, preregistered score or with/without-state replacement-model experiment has been recorded. $V_\nu$, $\mathrm{TV}_\nu$ and $G_T$ remain unmeasured. Artifact count, file size and commit count do not measure durable knowledge value.

### 3.5 Causal learning from failed attempts

For a structured failure artifact, $F=1$ means available and $F=0$ means ablated with other admissible information held fixed. For future loss $L_{\mathrm{future}}$:

$$\mathrm{FLE}=\mathbb E\!\left[L_{\mathrm{future}}^{\operatorname{do}(F=0)}-L_{\mathrm{future}}^{\operatorname{do}(F=1)}\right].$$

A positive contrast means retained failure causally improves later work; randomized ablation or sufficient causal identification assumptions are required.

**Implementation and status:** V2_DEVELOPMENT.md, results/v2_iteration_01.json and results/v2_iteration_02.json show a failed coupon coverage screen and successor refinement; V2_CORRECTIVE_AUDIT.md preserves open and excluded findings. CI.finish writes failures and next actions. This is retained failure evidence, not a counterfactual estimate. $\mathrm{FLE}$ is not identified from the recorded sequence. Run matched related tasks with randomized access to a structured failure record, fixed other knowledge and preregistered loss.

### 3.6 Human-effort efficiency and operational cost

For allowed policies $\Pi_D$, target quality $q$, maximum accepted-error rate $\varepsilon$ and minimum coverage $\gamma$:

$$H_D(q,\varepsilon,\gamma)=\inf_{\pi\in\Pi_D}\left\{\mathbb E[\text{human hours under }\pi]:\mathbb E[Q_\pi]\ge q,\ R_{\mathrm{FA},\pi}\le\varepsilon,\ \Gamma_\pi\ge\gamma\right\}.$$

Benefit requires $H_D(q,\varepsilon,\gamma)<H_0(q,\varepsilon,\gamma)$; the infimum is $+\infty$ for an empty feasible set. The same construction applies to compute, elapsed time or monetary cost.

**Implementation and status:** ci_support.run_command logs elapsed command seconds, CI.finish stores stage durations; automation reduces manual mechanical checks in principle; professional plan review and authentic physical measurements cannot be replaced by recorded strings. No human-hour, model/token, compute/access budget or matched feasible-policy comparison is logged at the required research scope. $H_D$ and $H_0$ are unmeasured, not zero. Hash-keyed reuse of independently established checks, with exact dependency and scope invalidation, is a candidate Level 2 optimization—not a relaxation of L1-04 or L1-09. Measure saved time/resource cost and actual engineering progress under the same assurance guardrails; do not optimize for number of reviews or artifacts.

### 3.7 Reproducibility

Let original output $Y^{\mathrm{orig}}$, replay $Y^{\mathrm{rep}}$, manifest $\mathcal M_f$, semantic distance $d_{\mathrm{sem}}$ and tolerance $\delta$ be declared in advance:

$$\mathrm{Rep}_{\delta}=\Pr\!\left(d_{\mathrm{sem}}(Y^{\mathrm{rep}},Y^{\mathrm{orig}})\le\delta\mid\mathcal M_f\right).$$

Exact byte replay is a special case. Semantic replay permits declared representation differences; statistical reproduction compares distributions; independent reconstruction uses retained artifacts without hidden state. Choose mode/equivalence before replay.

**Implementation and status:** package_project.verify and manifest_issues compare exact hashes; run_fem.audit reparses retained fine fields, audits per-level evidence and recomputes checks; run_analytical_regression.run checks existing formulas in six parameter cases. This establishes bounded inspectability, not a probability of reproduction. No repeated matched replay population with fixed $\delta$ exists; $\mathrm{Rep}_{\delta,D}$ and baseline $\mathrm{Rep}_{\delta,0}$ remain unmeasured. The historical manifest is stale for V2, and full candidate reconstruction is outstanding.

### 3.8 Element-level assurance and composition

For root claim $r$, complete declared material ancestor set $\operatorname{Anc}(r)$, material invalidity event $E_i$ for ancestor $i$, and argument invalidity event $E_{\mathrm{arg}}$, the manuscript requires

$$E_r\subseteq E_{\mathrm{arg}}\cup\bigcup_{i\in\operatorname{Anc}(r)}E_i.$$

The union bound then gives

$$\Pr(E_r)\le\Pr(E_{\mathrm{arg}})+\sum_{i\in\operatorname{Anc}(r)}\Pr(E_i).$$

No independent-errors assumption is needed, but complete ancestors and defensible local error bounds are necessary. Provenance is not itself a probability of correctness.

**Concrete engineering example:** Let $r$ be the claim of actual assembly adequacy under the frozen R05 service-load scope. Candidate ancestors include the exact beam lot/material certificate, actual bracket geometry and print process, fit and retention, anchor/wall capacity and installation, coupled contact/load transfer, numerical model and convergence, displacement, proof and sustained/environmental loading. See requirement.md R02–R06/R13/R15, CI.physical and CI.corrective_audit. This is an illustrative *incomplete* ancestor set; several are unobserved or unresolved. The argument combining them also needs competent evaluation. No complete ancestor graph and no calibrated per-element error probabilities exist. The numerical bound is **not justified**. The root release claim remains blocked. Do not multiply PASS fractions or sum arbitrary confidence values.

### 3.9 Research hypotheses: what to measure, not what has been demonstrated

| Hypothesis (manuscript) | Evidence/instrumentation available | Required controlled experiment; current result |
| --- | --- | --- |
| H1: $\Delta_Q\ge\delta_Q>0$ at matched projects and budgets | CI summaries, engineering checks; command durations. | Preregister task utility and guardrails, compare $\pi_D$ with $\pi_0$ on paired projects/seeds with matched resources. **Not tested.** |
| H2: $R_{\mathrm{FA},D}\le\varepsilon$ and $\Gamma_D\ge\gamma$; preferably $R_{\mathrm{FA},D}<R_{\mathrm{FA},0}$ at matched coverage | Explicit blockers and negative tests. | Independent ground-truth/adjudicated artifacts and authorized decision labels; coverage with uncertainty; no PASS-count proxy. **Not tested.** |
| H3: $\mathbb E[V_\nu(K_T)-V_\nu(K_0)]>0$ | Versioned artifacts, iterations, documentation. | Held-out tasks and fixed consumer/access/score at snapshot start/end with accepted-error guardrails. **Not tested.** |
| H4: $\mathbb E_{M'\sim\mathcal M}[\mathrm{TV}_\nu(K_T;M')]>0$ | AI_REFERENCE and reproducible inputs as transferable context. | Replacement models not responsible for all knowledge, paired with/without accepted state, fixed task and protocol. **Not tested.** |
| H5: $\mathrm{FLE}>0$ | Recorded failing coupon sizing and corrective actions. | Randomized or identified failure-record ablation and measured downstream loss, holding other admissible information fixed. **Not tested.** |
| H6: $H_D(q,\varepsilon,\gamma)<H_0(q,\varepsilon,\gamma)$ at a preregistered assurance target | Stage timing, deterministic gates. | Human-hour/resource measurement across matched feasible policies, equal assurance target; include review/repair overhead. **Not tested.** |
| H7: $\mathrm{Rep}_{\delta,D}>\mathrm{Rep}_{\delta,0}$ in declared replay mode, without weakened task/criteria | Manifests, source hashes, raw solver evidence and replay/audit procedures. | Preregister replay equivalence and tolerance, independent repeated runs on DNA and baseline with comparable runtime. **Not tested.** |

The manuscript explicitly rejects a universal scalar of intelligence, generic $(1-p)^N$ chain reliability or $p_{\mathrm{eff}}=p(1-sr)$ verifier formulas, and unqualified majority voting. Boosting, fault-tolerance, interactive proofs and iterated amplification supply conditional precedents, not proofs for this open-ended project. Temporal admissibility and identifiability constrain inferences. The DNA has costs and can fail to improve outcome under matched budgets. Stronger models or more automation are not substitutes for measuring H1–H7.

## 4. Level 2 dependencies and next steps

The L2 numbers in the traceability map refer to the manuscript's 17 controls: 1 artifact ontology; 2 lifecycle/transitions; 3 identity/version/baseline/compatibility; 4 dependency/relationship model; 5 roles/authority/capabilities/handoffs; 6 registry/free-form boundary; 7 claim/argument/support/defeaters; 8 methodology/rubric/grading governance; 9 verification-mode allocation; 10 enforcement allocation; 11 automated testing/qualification; 12 success/acceptance/waiver/closure; 13 change admission; 14 provenance/temporal history/recovery; 15 reproduction/custody/package/release; 16 runtime profile/bootstrap; 17 external knowledge/trust boundaries/side effects. Their references are an implementation map, not a claim of full Level 2 conformance.

Prioritize the small reusable mechanisms that improve real engineering work:
1. Preserve the frozen requirements and resolve the engineering blockers in V2_CORRECTIVE_AUDIT.md; do not replace engineering work with more documentation.
2. Introduce a minimal typed artifact/claim/decision/dependency inventory, with exact hashes, material relationships, admissible verification mode, scope and status. Treat unknown impact explicitly. Do not duplicate existing input-hash or check-ID machinery.
3. Establish a narrow authority and methodology registration/approval record for genuine physical/semantic gates, with predeclared criteria and relevant decision times.
4. Instrument changed-input selection and reuse of matching assurance receipts. Any changed material input, tool/method, context, scope, unknown dependency or expired qualification triggers the applicable recheck; unchanged verified records are referenced, not indiscriminately regraded. Keep complete negative tests against stale-result promotion.
5. Separately preregister and run the research experiments in §3.9; prioritize valid progress and resource efficiency over artifact production or superficially high gate counts.

## 5. Maintenance, frozen baseline and release status

- This file is an explanatory Level 1 and research-model traceability document added to the **development** repository. It introduces no new engineering acceptance criteria, no physical evidence and no executable controls.
- Review relevant map rows on changes in their linked code/evidence, preserve the inspected-commit reference and keep prior mappings in Git history. Do not declare conformance because this file exists. Status changes require specific evidence and the applicable authority.
- The inherited MANIFEST.sha256 belongs to the v1 baseline; V2_CORRECTIVE_AUDIT.md explicitly prohibits refreezing stale results as a v2 release. A new root document is an additional unmanifested static file under package_project.static, so the inherited manifest is **not** a manifest of the current development tree. The README navigation change is also not a release artifact. Keep the historical manifest and frozen requirements unchanged; do not bypass manifest_issues or fabricate a fresh manifest. Only after actual V2 integration and qualification, deliberately rebuild the release package/manifest, rerun required CI/strict regression and verify custody under the existing policy.
- No full engineering CI, native CAD/FEM regeneration, physical test, research experiment or new compliance grading run was executed for this documentation change. The original v2 implementation remains development-only, with explicit blockers.
