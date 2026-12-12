# Verification and measured performance

## Test evidence

| Check | Snapshot result | Consolidated result and venue |
| --- | --- | --- |
| Historical private manual frontend audit | 10 passed, 8 failed, 2 blocked | Historical baseline from the supplied report. No new private browser run. |
| Chromium automated browser scenarios | Earlier fixture run exposed covered header, inaccessible welcome composer and final chip restoration. New control locators also failed where no control was supplied. | 8/8 passed against the real frontend with synthetic browser identity and fixture HTTP endpoints at 390, 1366 and 1536 px. The language selector was keyboard reachable with a visible outline and measured text contrast of 17.27:1. Includes saved-chat reopen, scope, cancellation, keyboard Escape and Cyrillic export. |
| Backend Jest | 2,446 passed, 7 failed, 8 skipped after restoring the essential minter files. Failure groups were missing Ukrainian map entries and the Python span fixture. | See `evidence/test-results.txt` for the final run and skipped ArangoDB integration tests. |
| Frontend Jest and configuration schema | Snapshot missed the mobile test fixture and the required General Chat composer entry. | 5,011/5,011 frontend tests and 7/7 configured JSON files. |
| Dedicated Rivne regressions | 8 existing Node tests. | 12/12 Node tests and 3 local token preflight tests. They cover exact math, scenarios, locale, knowledge IDs, context, source status and model cancellation. |
| Protected SSE integration | Existing router tests exercised the Rivne bridge with test services. | Exact deterministic output, metadata persistence call and terminal event with a test identity. Actual RS256/JWKS boundary tested separately using synthetic keys. |
| Production frontend build | Historical final-upgrade image in the Codespace. | Vue CLI build succeeded. Webpack reports inherited process.env definition and asset budget warnings. The build was generated locally. |
| Deployment and rollback | Previous upgrade package had its own installation flow. | Source-only install, negative conflict preflight, package verification and byte-for-byte rollback rehearsed on a new snapshot. Compose merge examined on Cloud. Both a pristine extracted snapshot and a snapshot containing the four recovered upstream paths were rehearsed. Private runtime apply and rollback remain pending. |

The earlier audit's total of 631 passing tests came from a different verification selection. A green unit suite did not establish browser or live gateway acceptance.

## Actual local inference

Used the SHA-256-verified Qwen2.5-1.5B-Instruct Q4_K_M file and official llama.cpp Linux binary b13043, revision `6606b17dd38199a6320ea788536ab14007ebe60c`, corresponding to the pinned image revision. One local slot, 4,096 context, two generation and two batch threads, CPU only. The native binary listened on Cloud loopback. The Docker vfs layer copy exceeded initial free storage, so the binary ran directly. This benchmark excluded the live reverse proxy, Keycloak, database and backend process memory. Each result is one observation per prompt in sequence, with normal system and cache variation. Values and answers are in [model-benchmark.jsonl](../evidence/model-benchmark.jsonl).

| Measure | Snapshot, 240-token answer budget | Correction, 288-token answer budget |
| --- | ---: | ---: |
| Average end-to-end advisory wall time, five matching prompts | 12.69 s | 9.20 s |
| Generated requests and natural model completions | 5/5 stopped normally | 3/3 stopped normally |
| Average wall time on shared generated turns, intake and resilience | 15.19 s | 15.33 s |
| Decode throughput weighted by tokens, requests that used the model | 17.27 tokens/s | 16.07 tokens/s |
| Observed model RSS sampled after each turn | 1.85–1.92 GiB | 1.91–1.94 GiB |
| Exact annual intensity | Returned a reference summary without 150 | 150 kWh/m²/year in 13 ms |
| Ukrainian first heating measures | Generated in 11.91 s and cited a general buildings reference | Reviewed sequence in 1 ms with heating audit and roadmap references |

The overall wall-time change came primarily from answering two turns without inference. Generated latency and memory did not improve in this small sample. The historical audit measured mean direct inference of 6.73 s, about 23.8 tokens/s, 3/3 requests succeeding, 0/3 naturally completing and model memory around 1.68–1.70 GiB. Its benchmark cap was 160 tokens. It observed backend memory around 4.25 GiB. Different load, prompts, limits and runtime conditions prevent a controlled comparison with those historical figures.

## Ukrainian quality checks

- **Intake.** The model identified building type, construction year, floors, heating and bills. It used «система опалення» correctly. The generated answer is brief. The reviewed apartment route adds area and the meter boundary.
- **Resilience.** The answer separated generation and storage and requested a comparison with generator or electricity costs. It used terms for electricity, renewables and outages in Ukrainian. No price, subsidy or guarantee was added. The result does not size a system.
- **Heating follow-up.** The reviewed response kept the topic on schedules, temperature distribution, meters, reporting to ОСББ and subsequent assessment. A synthetic follow-up verified that no unrelated recommendation replaced the prior topic.
- **Language rejection and length.** A deliberately mixed Russian response was rejected, including «отопление» and «площадь». A simulated length completion was labeled truncated and returned curated summaries. No truncation occurred in the eight model requests across both variants.

Reviewer rubric for the next evaluation is correct Ukrainian terminology, relevance to the user's building and prior turn, completeness of assumptions, actionable order, and factual support by the cited locator. Have specialists score each dimension out of two, flag safety or fabrication separately and record inter-reviewer agreement. Character matching alone is insufficient.

## Open acceptance items

Run the live API and eight browser scenarios using the trusted Codespace gateway. Review actual log redaction with synthetic markers and verify host exposure after a maintenance rollout. Full DB integration, live backend latency and memory, representative accessibility, Ukrainian professional review and municipal adoption or energy impacts remain unverified. Automatic approval rejected a proposed transfer of browser session credentials to disk. The included live runner uses an interactive sign-in and keeps authentication in its open browser session.
