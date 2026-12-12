# Knowledge provenance and input integrity

The [input ledger](../evidence/uploaded-inputs.sha256) records all eleven uploaded items. Prompt_1 established the task. The prior implementation markdown and consolidated audit shaped verification scenarios. The two archives served distinct roles. The larger one is the authoritative source and the earlier upgrade explains the deployment delta and historical checks.

The snapshot archive SHA-256 matches the one listed in the audit. All 1,265 manifest entries matched their declared path, byte count and hash. The earlier upgrade passed its checksum list. Relative to the pinned upstream tree, 1,224 snapshot files are byte-identical, 12 tracked files differ, and 29 are snapshot-only. The prior upgrade reverse-check applies to the supplied snapshot, with a ZIP extraction mode warning for the deploy script. The installer hash comparison uses the snapshot bytes and preserves existing target file modes.

Two precautionarily omitted source paths were recovered from the verified official commit. These are `components/shared/lib/client-credentials.js` and its unit test. The final versions also include the correction that avoids copying raw token response bodies into errors or logs. Missing cross-platform test fixtures `genie-ai-overlay/core/span_attrs.py` and `mobile/genie_ai_mobile/assets/config/genie-ai-config.json` were recovered from the same pin. Fixture recovery does not install or modify a mobile app. The other excluded paths remain excluded, including credentials, account bootstrap utilities, private logs and upload data.

## Advisory catalogue

The knowledge catalogue is a set of short English and Ukrainian paraphrases, with record IDs, source title, publisher, locator, review date and rights status. Records derived from supplied PDF references are summaries. The PDFs themselves are excluded from this package. Document page numbers refer to the PDF viewer's physical page numbering.

| Source consulted | Verified locator and role |
| --- | --- |
| IEEE HT and UNDP, *Use Case: Energy Advisory AI Assistant in Rivne, Ukraine* | pp. 2–5. Profile and comparison inputs, SME building loads, uncertainty and traceability. R1, R2, R6, R11, R13. |
| Yurchenko et al., *Instrumental Energy Audit. Study and Practice Guide*, Dnipro, 2025 | pp. 8, 10, 28 and 92–94. Microclimate, heating observations and ventilation. R9, R10, R14. |
| Geissler and Sticher, *Development of Renovation Passports: Policy Guidelines for Ukraine*, March 2026 | pp. 6–7 table 1 and p. 9 section A3. Staging and the distinction between passport assumptions and certificate conditions. R7, R8, R15. |
| Koronen and Vladyka, BPIE, *Set up for success? A Ukraine planning framework for the energy-efficient reconstruction of buildings*, June 2025 | pp. 26–28. Prioritisation, pilots, tracking and one-stop support. R3, R12, R16. |
| Ukrainian Law No. 2118-VIII and Ukraine Energy Efficiency Fund public links | R4 and R5 are inherited reference pointers. Consult current official pages and dates before relying on requirements or eligibility. |
| Challenge Official Rules §9 and §11 and FAQ licensing section | Code licensing and judging evidence. These documents informed the package and traceability matrix. They do not provide user-facing technical advice. |

Text extraction reported damaged embedded streams in some supplied PDFs. Page-based text was readable at the cited locations. No image-only chart quantities were used. Programmes, law, tariffs and quotes remain date-sensitive. A qualified Ukrainian energy specialist should review catalogue interpretations before any municipal pilot. The release adds paraphrases and no model training data. Public redistribution of source materials still needs rights review.

The calculator result is independent of retrieval. Its provenance is the user inputs, units and stated assumptions. A curated template includes guidance and references. An AI explanation contains checked source IDs plus an explicit output status. The system does not claim quantitative citation entailment or convert a reference summary into a quotation. Restricted assessment records were absent from the supplied knowledge material and were not incorporated.
