# Risk register, responsible AI and impact measurement

| Risk | Mitigation and evidence | Remaining owner action |
| --- | --- | --- |
| Small model gives mixed language, unsupported numbers or incomplete answer | Schema, numeric token checks, Ukrainian lexical filtering, length detection and reviewed fallback. The model benchmark and synthetic regressions cover relevant examples. | Have bilingual energy specialists review a broader set and record factual and terminology disagreements. |
| Users treat projected savings as measured or guaranteed | Source status, input provenance, scenario disclosures and formula display. No default local tariff, savings or factor is filled. | Validate methods, rates, quotes and assumptions on individual cases. |
| Personal info from bills, chat history or logs | Profile asks for building characteristics with no personal identifiers. Raw query text and token errors removed from selected application logs. Gateway option removes URL queries from access logs. | Review real telemetry and retention with synthetic canaries and establish deletion and account support procedures. |
| Wrong token, issuer, audience or trust | Existing RS256 and issuer verification retained. Audience opt-in, secure TLS checks and clearer acceptance diagnostics. | Confirm exact Codespace issuer, audience policy and login workflow. No live 401 root cause was verified. |
| Public database host port | Compose override binds to IPv4 loopback in a maintenance window. Private inference keeps an internal Docker network and publishes no host port. | Verify remote-host exposure after rollout. Internal network access remains and should be scoped to authorized services. |
| Runtime resource pressure or image drift | Hash-check model, check disk and RAM and ensure the local tag resolves to the running image before install. One frontend build and existing model. | Confirm Docker cache headroom on the live machine and pin the backend image by approved digest before a pilot. |
| Limited accessibility coverage | Keyboard focus, dialog dismissal and viewport checks in Chromium. UTF-8 export for Cyrillic. | Test with NVDA or VoiceOver and measure all text contrast, error states and translated settings screens. |
| Incomplete licensing record | Apache-2.0 release, no raw reference documents or restricted evaluation data included, documented source status. | Review all transitive packages, reference redistribution rights and submission requirements. |
| Concurrency in municipal deployment | Single CPU inference slot, bounded generated responses and direct answers for reviewed workflows. | Observe queue time and rejection rates under real demand. Scale through separate measured replicas or a queue only if warranted. |

## Municipal pilot measures

Establish an opt-in baseline with municipal staff before rollout. Collect synthetic evaluation data first and use anonymised or consented pilot data with a defined retention schedule. Report sample size, time period, coverage, and whether the results generalise across residents, associations, SMEs and municipal users.

| Outcome | Metric and method |
| --- | --- |
| Better intake | Compare the share of consultations arriving with required fields and bills before and during a pilot. Distinguish missing values from reported zeroes and meter scope. |
| Reduced repeat advisory work | Compare median staff minutes for intake and number of clarifying contacts, with comparable case mixes and accessible alternatives available. |
| More ready proposals | Count consultation-ready profiles, signed specialist referrals and applications that reach financing review. Avoid assuming causal effects from referrals alone. |
| Evidence and accessibility | Sample source relevance, claim support, language correctness and successful task completion across both locales and input modes. Record truncation, fallback and failed navigation. |
| Energy outcomes | Use consented, comparable full-year metered energy with weather adjustment where appropriate. Record occupancy, meter coverage, comfort and timing of work. Report projected scenarios and metered outcomes separately. |
| Resilience, inclusion and sustainability | Track user-reported comfort, documented critical-load coverage, service availability and low-bandwidth completion, alongside baseline operating memory and energy costs. |

The package evaluation measures software behaviour, not municipal adoption, emissions reductions or delivered savings. Evidence from a pilot should be independently reviewed by the municipal advisory offices.
