# EVEZ Clearing — evidence-based AI inference procurement

Copyright 2026 Steven Crawford-Maggard / EvezArt. Newly authored material reserved, subject to existing repository and third-party licensing terms.

## Demand signal
Solana's Request for Startups expressly identifies a marketplace for AI inference (https://solana.com/request-for-startups). Pay.sh offers an agent-compatible payment and discovery rail (https://solana.com/news/solana-foundation-launches-pay-sh-in-collaboration-with-google-cloud).

## Proposed paid pilot
For teams already paying for model inference: provide authorized, redacted examples, actual provider quotes and a deterministic acceptance rubric. EVEZ will compare cost per accepted output, identify statistically weak results and recommend a workload-specific routing policy. Proposed introductory price $99 USD/USDC for one workload, with implementation separately scoped. No guaranteed savings, no paid orders currently accepted via this page. Request scope through existing project contact channels.

## Proof of work
A local dependency-free Python prototype ranks supplied quotes by price divided by a Wilson lower confidence bound on observed success, rejects unknown or mismatched evidence and over-budget quotes, and defaults to a $0 cap. Eight synthetic unit tests passed in the authoring environment. The prototype does not independently verify evidence labels, execute provider calls, discover prices or settle funds. Live provider benchmarks and payment reconciliation are future milestones.

## Proposed funding scope
$5,000 requested (not secured): $2,000 for benchmark runner and reproducibility; $2,000 for authorized Hermes/OpenAI adapters and sandbox Solana receipt reconciliation; $1,000 for independent pilot evaluation and public documentation. An open benchmark schema and free verifier are proposed public goods; optional hosted procurement monitoring is a commercial offering subject to grant terms. Apply via https://solana.org/grants-funding or the Builder Program linked from the request page. No funding application or provider registration has been submitted.

No deposits, trading volume, wallet signing or spending is required for the local prototype. Payment infrastructure must be configured and tested before accepting orders.