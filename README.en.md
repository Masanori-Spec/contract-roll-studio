# ContractRoll Studio — v1.0.0 formal distribution

[Download formal ZIP](ContractRollStudio-v1.0.0.zip) · [SHA-256 sidecar](ContractRollStudio-v1.0.0.zip.sha256)

[日本語](README.md) · [MIT](LICENSE)

**Explain a staged event-contract change with an ordered plan and concrete counterexamples, without touching a live service.** A local design-review workspace for independent development teams. Compatibility of final versions does not necessarily imply compatibility during a mixed-version rollout, especially when old message variants can remain. ContractRoll models only an explicitly enumerated finite event alphabet, then finds a minimum-action conditional rollout, rejected receiver examples, review and independently reproducible evidence.

**Formal v1.0.0 distribution; actual Chromium acceptance passed for byte-identical runtime and tests in the development archive.** [Official standard GitHub Actions run](https://github.com/Masanori-Spec/contract-roll-studio/actions/runs/52296619109) (commit 05ed569e288f235abfd7da917d31aff43cbda976, job 161732906196). This formal archive changes release metadata, docs, evidence and archive-selection workflow only. Formal-name CI must be rerun after publication and is not claimed passed yet. Screenshots were not manually inspected; physical phones, other browsers and manual screen readers are untested.

## Run locally

Python 3.10+ and a browser; Node 20+ for tests. No runtime packages, accounts, API keys, live environments or remote destinations.

    python3 tools/serve.py

Open http://127.0.0.1:8768/. Direct file:// is unsupported. Japanese by default; switch at the upper right. Persistence belongs to the browser profile and origin.

## Complete fictional three-service workflow

1. In Overview, acknowledge replacement and load the blocked demo. Original abstract tile renderer (render), catalogue indexer (index), gallery UI (gallery); two topics and four event types. The target indexer initially cannot accept the old tile, leading to a blocked mixed rollout.
2. Pin the blocked model in Baseline diff. Inspect rejected transition paths: which event, receiving version and field fail? Diagnostic JSON can be exported even for a blocked model.
3. Contracts → index → next. Required fields: kind=tile and size=small|large (one field per line). Optional field: layout=grid. Keep extra fields disabled. Save. Inspect the selected service's event acceptance matrix for both versions.
4. Rollout plan now shows model-safe. Minimum eight actions:
   begin:gallery → finish:gallery → begin:index → finish:index → begin:render → drain:indexed → finish:render → drain:rendered. A conditional drain represents externally confirming there is no remaining message of any obsolete event type; the app does not execute or confirm it.
5. Rehearse begin:render first and see the old indexer reject the new event. Disable a retained-topic drain and see the goal become blocked. Baseline diff records the index contract edit, BLOCKED→SAFE and changed plan.
6. Review & handoff: review all nine states including the start, each with a note. A reviewed packet becomes available only when all current plan step hashes match. Independently verify:

       python3 tools/verify_packet.py examples/safe-reviewed.json

   This is not permission to deploy, an actual integration-test pass, or confirmation a live queue has drained. It is reproducible evidence about the declared finite model.
7. Settings/backup: save full backup, explicitly replace with a verified backup, recover verified previous snapshot. To add/remove event IDs, topics, subscribers or services, edit the complete declaration in the advanced JSON editor. Duplicate keys, broken references and bounds are rejected atomically. Model edits conservatively stale prior reviews and record before/after hashes.

## Design and proof scope

- Explicit finite event alphabet, each event with a unique ID, topic and flat object of symbolic string fields. Each service has old/next versions with possible emission IDs and a receive rule for each fixed subscribed topic: required/optional allowed symbol values and an extra-field switch. This is not a complete JSON Schema or Pact implementation.
- Three phases: old → mixed → next. In mixed, both versions may emit and receive. Every active subscriber version may receive any possible event for its topic. The model does not represent event counts, probability, order, TTL, offsets, retries, side effects, CDC or time.
- At each state check all active receiver/event possibilities. Ephemeral topic events are current emissions only. Retained topics conservatively keep initial event types and every type that could have been emitted so far. An explicitly permitted drain condition removes obsolete types only if they are no longer emitted. It is hypothetical external evidence, not a queue operation or measurement.
- Breadth-first search across safe endpoints, starting with a safe initial state. Goal: every service next and each retained set contains only currently emitted types. Exact minimum actions within this finite graph (lexicographic action sequence on ties), deduplication of equivalent states. Exhausted search without goal is BLOCKED, resource cap is INCONCLUSIVE; this does not prove an actual migration impossible. The earliest 24 distinct rejected transitions include event, receiver version, source (emitted/retained), field and payload, separate from the total rejection count. Rehearsal stops at first rejected or invalid action; it is transient, not a saved plan.
- A pinned baseline retains one full old declaration. Compare entities by ID and compare verdict/path. Audit stores saved operations plus world before/after hashes, not all historical model bodies. Review binds to declared model SHA, selected plan and step state hash. An exact restoration of the old world can rebind old matching reviews.
- Complete diagnostic/reviewed canonical JSON; JavaScript recompiler and independent Python set/tuple-state BFS. Coherent changes to the report and digest are detected by recomputation. Hashes are consistency checks, not signatures, author authentication, encryption or real-world validation. Both packets retain all model, witnesses and notes; not a redaction tool.
- Single IndexedDB readwrite transaction stores current + previous snapshot with SHA checks and optimistic prior-hash conflict protection. A competing tab is refused; export unsaved backup and reload. Memory-only fallback and backup guidance if persistent storage unavailable. Browser data clearing or profile/quota failure may lose data.

## Verified evidence (byte-identical runtime and tests)

- Node: 31 tests, including mixed-phase/retained/drain semantics, unsafe start, manual rejection, bounded search, strict declaration, stale reviews, backup conflict, seven bilingual virtual-DOM routes for blocked/safe/reviewed models, labels and unique IDs.
- Independent Python: 68 synthetic packets (SAFE 22, BLOCKED 46, 63 diagnostic/5 reviewed), 4,825 discovered states, 20,273 checked transitions, 247 steps exactly matched, including coherent report-and-hash tampering refused. Fixed-timestamp examples are byte-reproducible across two generations.
- Seven services/four topics: 4,000 discovered states / 18,600 transitions, minimum 18 actions (14 phase changes + four conditional drains). Exact independent Python parity; observed Node search 48ms, packet 88ms, 25,824 bytes. Timings depend on machine and input.
- HTTP: 16 exact files, strict CSP, referrer/DNS/content-type checks. Actual Chromium 151.0.7922.34 on the verified development ZIP: ten checkpoints passed, including structured repair, blocked baseline, conditional drains/manual rehearsal, strict declaration draft, all nine model-bound reviews, actual downloads/independent Python recompile/tamper refusal, stale binding, actual isolated-context restore/previous/two-tab conflict, 56 responsive width/language/route checks, 14 accessible-name views, table keyboard focus, actual 4,000-state/18,600-transition/18-action browser-generated packet independently verified by Python (24/37ms, 25,824B), zero external attempts/requests and page errors. Timings depend on input/machine. Observed evidence (ZIP: ContractRollStudio/docs/evidence/browser-e2e-verified.json).

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/blocked.json examples/safe-unreviewed.json examples/safe-reviewed.json
    python3 tools/check_http.py

Actual browser (use an already installed official executable):

    CONTRACTROLL_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/contractroll-browser-result

The [repeatable standard free CI](.github/workflows/browser-ci.yml) runs only for public repositories on Ubuntu 24.04, contents:read, 20-minute timeout, no cache/artifact upload/paid runner. Exact named formal ZIP, SHA sidecar and manifest checked before tests. Formal-name CI rerun remains pending.

## Limits

Original synthetic, non-personal symbolic data only. No live service, credential, real user/customer data, medical, financial, physical-control or safety use. Up to four topics, 20 events, seven services, 12 fields/event or rule, ASCII symbols at most 48 characters, 16 values/rule field; 15,000 safe discovered states/180,000 checked transitions, 24 rejection examples, 2,000 audit entries, 128 KiB advanced declaration, 4 MiB backup, 8 MiB packet. No guessing, type coercion, arbitrary code/schema expressions, intermediate third versions, atomic multi-service changes, rollback modeling, deployment execution, broker API, actual application contract verification, operational authentication or security scanning. Undeclared events or receivers change the answer. Actual deployment requires separate real integration tests and operational verification. Product demand, actual production parity and broader interoperability remain untested.

Primary sources and product distinctions (ZIP: ContractRollStudio/docs/PRIMARY-SOURCES.md) · Architecture (ZIP: ContractRollStudio/docs/ARCHITECTURE.md) · Browser acceptance methodology (ZIP: ContractRollStudio/docs/CI-BROWSER-GATE.md) · Blocked example (ZIP: ContractRollStudio/examples/blocked.json) · Reviewed example (ZIP: ContractRollStudio/examples/safe-reviewed.json)
