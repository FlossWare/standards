# ADR-0037: Technique catalog triage — cluster verdicts

Status: ACCEPTED (2026-12-04, ce-rr two-group review). The first draft
was REJECTED for asking questions without containing the decision; this
revision embeds the reviewers' cluster dispositions (C13) and the
amended verdicts. Counts: 92 unique titles / 85 archived IDs (#176-260)
/ 9 additions (#261-269).

## Decision: cluster verdicts (maintainer-confirmed against the review)

### CLOSE or MERGE into live/porting work
- **#248, #249** — duplicate titles of #246, #247; close as dupes.
- **#176** outcome feedback — delivered by organic Thompson + review
  feedback; residual is ops, not experiment. CLOSE.
- **#178** learned worker routing — delivered by discounted Thompson
  (74 arms). CLOSE; residual folds into #262.
- **#188** contextual bandit routing — MERGE with the LinTS port (in
  flight); close when LinTS lands.
- **#177, #225, #179** (semantic retrieval / reranking / context
  selection) — delivered by hybrid lexical+vector+RRF+MiniLM; remaining
  work MERGES into the search cluster (#261/#265/#264). CLOSE.
- **#210** neural compression — MERGE/DEFER behind #92 (porting now).
- **#231, #235** experimental design / A/B sequential — MERGE with the
  successive-halving port (in flight).
- **#253, #254** regression detection / strategy promotion — overlap
  the re-examination pipeline (porting now); remainder is propose-only
  and review-gated.

### CLOSE as low-leverage on a 74-arm discrete routing space
- Classical search/planning: **#218, #219, #245-#252** (after dupe
  closes).
- Heavy neural, no data, no stack hook: **#207, #211, #212, #192**.

### DEFERRED — data-insufficient (NOT obsolete; behind a volume/CI bar)
**#184-#187, #189, #196, #204-#206, #190, #193, #200, #201.** Campaign
outcomes (4.5K) and organic outcomes (~240) both count toward the bar
only as this ADR records: the bar is per-arm volume with usable
confidence, stream-agnostic.

### DEFERRED — other blockers
- **#191 GNN** — after a plain graph+vector retrieval baseline exists.
- **#263 drift detection / #203** — after per-arm volume (statistically
  vacuous on current organic volume alone).
- **#261 LTR** — DEFERRED behind judged labels: sample size, label
  leakage (judged on current ranking), and the MiniLM-vs-LambdaMART
  slot question must be answered first.
- **#268 learned cache eviction (LeCaR)** — internal-only deployments;
  propose-only for the public ensemble (local-only constraint). Not
  churn — blocked on #88's undefined surface.
- **#269** — do NOT run on the judged eval set (bias); needs a held-out
  query stream.

### Sequence (amended from the review's C3/C4)
1. **Now** (unblocked): #265 PRF, #86 entity/semantic, #92 remainder,
   LinTS/halving/re-exam ports (all in flight).
2. **On judged-label completion**: GA run (#216 fusion params; #266
   CMA-ES LAST, only if GA underperforms).
3. **On #90 embedding decision**: #264 hard-negative mining (mining
   needs the swap-vs-fine-tune decision; mining is not labels).
4. **Volume-gated**: #262 hierarchical Thompson, #263 drift decay,
   #267 learned eviction (also needs measurement), #268, #269.
5. **#88-dependent**: anything touching the MCP/RAG surface.

## Non-goals
No implementation here. Surviving items become rebuild issues carrying
their verdict + this ADR as evidence. Tracking: ensemble#94.
