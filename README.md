# ReQAC experimental data

This dataset contains numerical observations and summaries from the ReQAC evaluation. It covers experimental Figures 3–6, Tables 1–2, and the policy-change comparisons. The workloads use synthetic signed reviews. The geographic and policy-change scenarios use synthetic cases modeled on published repository rules.

The files support redrawing the experimental figures and checking the tabulated results from recorded data. Fresh protocol timings require rerunning the benchmark implementations.

| File | Manuscript result | Columns and calculation |
| --- | --- | --- |
| `figure3_issuance.csv` | Fig. 3, coverage and application traffic | For each family and method, sum `covered` and `eligible` separately within each menu and take the smaller coverage ratio. Panel (b) compares ReQAC with Shared table (32 rows) for narrow menus and Full table (64 rows) for broad menus. Average `update_bytes` and `pre_update_bytes` over candidate activations and repeats. Pre-update traffic includes the old-rule stages. |
| `figure4a_coverage_curves.csv` | Fig. 4(a), signing budget for overlapping rule menus | Coverage values are exact fractions of eligible pairs in the worse of two menus. The three columns correspond to separate menu-specific tables, a shared table under soundness alone, and a shared table with equal proof availability. |
| `figure4b_saturate.csv` | Fig. 4(b), paired comparison with SATURATE | Each row pairs the two methods at the same budget and instance. Multiply the difference in worst-menu coverage by 100 to obtain the shortfall in percentage points. |
| `figure5_completion_times.csv` | Fig. 5(a), qualification during a pause in reissuance | For each method, successful completions from all 36 activations are pooled and sorted by elapsed time from their respective activation. `cumulative_qualified` is the resulting rank. The shared deadline is 1,000,000,000 ns and reissuance resumes at five seconds. |
| `figure5_traffic.csv` | Fig. 5(b), method-specific traffic during the same replay | Values are decimal kB per activation, excluding common request fields. Add the pre-update and update means for total traffic. Groth16 pre-update traffic was reconstructed from signed objects and populated caches. |
| `figure6_hidden_rule_batches.csv` | Fig. 6, hidden rules and functional credentials | Each method and rule condition has 36 rows, one per activation. The position of the first eligible request is one-based. Panel (a) groups its completion times by position and condition. For panel (b), average `advance_bytes + install_bytes` for installation traffic and `request_bytes` for request traffic, separately by method and rule condition. Traffic includes common request fields. |
| `table1_certifier.csv` | Table 1, verified decisions for a 50% coverage target | `primary` is the 72-case initial cohort and `followup` is the 48-case follow-up cohort. Counts are grouped by solver and wall-clock limit. |
| `table2_credentials.csv` | Table 2, local qualification and disclosure | Timing columns are the median and quartiles for eligible requests, in milliseconds. Disclosure columns count explicit fact fields. |
| `policy_evidence_reuse.csv` | Evidence reuse across published rule changes | Counts of synthetic cases resolved or requiring more evidence under each evidence choice. Passport rows summarize the same 17 cases. |
| `geographic_policy_replay.csv` | Geographic policy transitions | Each of five runs has two phases and a shared one-second deadline per phase. Sum `within_deadline` to check deadline counts. Sum application bytes across phases before averaging across runs. |

Figure 5 and Figure 6 use 36 updates with eight queued requests per update and 88 eligible requests overall. In Figure 5, both ReQAC and the full signed table qualified all 88 by the deadline. Their mean update traffic was 5.7026 and 52.2725 kB, giving a reduction of 89.1%. In Figure 6, ReQAC and record-bound FC qualified 88 and 57 eligible requests on time, respectively, with rules preinstalled and the policy signer online.

One decimal kB is 1,000 bytes. Elapsed times in nanoseconds are divided by 1,000,000 to obtain milliseconds.
