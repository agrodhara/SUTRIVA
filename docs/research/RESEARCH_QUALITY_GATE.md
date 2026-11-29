# Research quality gate

Applies to substantive offline intelligence, modelling and decision-engine work. It supplements, never overrides, release/security/consent gates. Synthetic/public data only in this public repository.

## Evidence contract
Every research ticket must declare:
- Decision, population, unit of analysis, event time versus known-at time, data lineage, baseline and falsifiable hypothesis.
- Estimand, mathematical objective, constraints, assumptions and at least one derived or hand-worked numerical case. Distinguish prediction, calibration, accounting estimate and decision utility.
- Primary-source research register: URL, exact claim, assumptions, reproducibility and limitations; mark unverified claims. Do not invoke novelty without a search and benchmark.
- Executable baseline and credible alternative, fair data splits/tuning budgets, preregistered acceptance criteria, seed/configuration, dependency lock, input hashes and actual run results. Failed or unrun experiments remain visible.
- Independent challenge of strongest claim, with counterexample, severity, materiality, remediation and retest. Self-review is not independent validation.

## Offline scenario laboratory
Create a seeded event generator with hidden ground truth, versioned ledger, account/customer relationships, decision logs, macro release vintages and observation/availability timestamps. Use paired same-seed interventions, held-out scenario seeds and compound shocks. Do not expose latent variables to models. Target at least 20 distinct portfolio scenarios where relevant; select meaningful severities rather than multiplying cosmetic variants.

Scenario families and falsification tests:
1. New book and thin vintages: test maturity-aware lifetime extrapolation versus pooled baselines.
2. Low/zero defaults: compare hierarchical shrinkage and conventional estimates; report uncertainty and effective sample size.
3. Regime shift and declining exposure: decompose volume, mix, within-segment deterioration and model drift.
4. Recovery censoring, cure, redefault and delayed proceeds: compare competing-risk or multi-state estimates with naive averages.
5. Macro nonlinearities, reversals and correlated shocks: stress scenario weights and conditional default/recovery assumptions.
6. Timestamp revisions, duplicate/reversed postings, missing-not-at-random statements and identity collisions: require reconciliation, as-of joins, abstention and contamination tests.
7. Payroll intermittency, self-transfers, circular flows and household expense shocks: test income/affordability against examiner truth and uncertainty.
8. Fraud rings and shared benign hubs: compare temporal graph, sequence, tabular and rules baselines with future-edge leakage tests.
9. Policy selection and rejected applicants: test overlap, treatment assignment and counterfactual evaluation; do not claim identification without assumptions.
10. Cold start, out-of-distribution cohorts, model/tool failures, latency spikes: evaluate fallback, rollback, coverage and risk.

For credit-loss experiments, derive the discounted expected cash shortfall from event-time probability, exposure, recovery amount/timing and applicable horizon. Do not double-discount. Reconcile aggregate allowance movements to ledger and isolate stage transfers. Credit-loss measurement is not optimized for revenue. Transaction-to-credit links are hypotheses until validated; do not treat inferred attributes as observed facts.

## AI learning and engineering profiles
For each module (linear algebra, probability, optimization, boosting, deep nets, sequences/attention, temporal graphs, uncertainty, causal inference, agents): derive mechanism and tensor shapes where relevant; implement a small reference; cross-check library output; perturb assumptions; test domain transfer on held-out cases; document failed hypotheses and explain-back. An algorithm catalogue is not a skill assessment.

For representation learning: compare engineered features, simple sequence pooling, recurrent/attention and graph models only where justified; evaluate label efficiency, time-aware splits, ablation of ordering and edges, leakage, calibration, subgroup uncertainty, compute and serving budgets. A foundation model claim requires explicit pretraining corpus rights, transfer tasks and evidence of improvements over strong baselines.

For decision science: separate calibrated risk from action utility; estimate incremental outcomes against no-action, apply capacity/exposure/fairness constraints, sensitivity and uncertainty, and stress policy stability. No unapproved promotion into a live decision path.

## Definition of done
Research status must be one of PROPOSED, IMPLEMENTED_NOT_RUN, EXECUTED_SYNTHETIC, VALIDATED_AUTHORIZED_DATA, or APPROVED_FOR_RELEASE. State exact status, artifacts, test counts, confidence intervals when appropriate, limitations and next experiment. No promotion by documentation alone. Existing release gates and code review remain mandatory. No real financial data or secrets in this repository.
