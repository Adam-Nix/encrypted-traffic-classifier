# encrypted-traffic-classifier

Final Year Project — BSc (Hons) Computer Networks & Systems Management, TUS Midwest.

## Research question

As handshake-derived features become unavailable or unstable — through TLS ClientHello extension permutation and Encrypted Client Hello (ECH) — how much malicious-traffic detection capability survives on packet size and timing alone, and does a metadata-only classifier trained in one environment transfer to another?

**RQ1 — Degradation.** What is the performance drop across four feature conditions: full / no-SNI / randomised-fingerprint / timing-and-size-only?

**RQ2 — Transfer.** Does a model trained in one capture environment hold up in another, and does that change per condition?

## Why this matters

TLS handshake metadata has underpinned encrypted traffic analysis since Cisco ETA (2016). That visibility is closing:

- Chrome 110+ and Firefox 114+ permute ClientHello extension order, breaking JA3
- ECH encrypts an inner ClientHello inside a visible outer one carrying a cover domain, collapsing fingerprint entropy

The question is no longer *whether* metadata-only detection works — it's how much survives as the metadata disappears.

## Approach

**Fingerprinting.** JA4 (order-stable, unlike JA3), tested two ways: as a raw hash, and decomposed into subfields (TLS version, SNI presence, cipher count, extension count, ALPN, signature algorithm). The gap between the two on cross-environment transfer is itself a result.

**Data.** Self-generated lab traffic is the primary source — the only reliable supply of modern TLS 1.3 C2. Malicious traffic comes from red-team frameworks (Sliver, Mythic, Havoc) with varied sleep and jitter profiles, captured on an isolated VLAN under written supervisor authorisation. No live malware. Benign traffic is scripted browsing, streaming and OS chatter across four client stacks over LAN, WAN and VPN paths.

IoT-23 v2 serves as the cross-environment transfer target and legacy-protocol comparison arm. CICIDS2017 and CTU-13 were assessed and rejected — see `docs/methodology.md`.

**Models.** Random Forest (primary), Logistic Regression (interpretable floor), LightGBM (tabular sanity check). Baselines: single-feature threshold, and Suricata/Zeek with ET Open rules over the same pcaps. No deep learning — pushed to future work.

**Evaluation.** Recall at ≤1% FPR (bound to the full-feature condition) with a stricter ≤0.1% tier reported alongside. PR-AUC as the headline aggregate. Leave-one-capture-session-out splits; leave-one-family-out for IoT-23. Test sets are never rebalanced. Class weights for training-side imbalance — no SMOTE, which interpolates physically impossible flows.

The degradation curve across the four conditions is the finding, not a pass/fail number.

## Tooling

Zeek with the FoxIO JA4 plugin for feature extraction. Not CICFlowMeter — its flow construction and feature extraction bugs are documented (Engelen et al. 2021, Lanvin et al. 2023).

Python, scikit-learn, LightGBM. Dependencies pinned, random seeds fixed.

## Repository layout

```
capture/     Lab capture scripts and Zeek configuration
features/    Feature extraction and JA4 decomposition
models/      Training and evaluation
docs/        Proposal, methodology, protocol audit
notebooks/   Exploratory analysis only — not the pipeline
```

## Ethics and data handling

Malicious traffic is generated with red-team C2 frameworks on an isolated VLAN with egress controls. No live malware is executed at any point. Any home-network capture is limited to the author's own devices and never taken at router level; IP addresses are treated as personal data under GDPR. Raw home captures are not published with the thesis.

## Status

Phase 0 — protocol audit and storage planning.

## Future work

Deep sequence models, adversarial traffic-shaping countermeasures, multi-class attack classification, unsupervised zero-day detection, QUIC/HTTP3, and inline deployment at production line rates.