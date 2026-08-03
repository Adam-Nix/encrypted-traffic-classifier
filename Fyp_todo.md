# FYP — TODO

**Repo:** encrypted-traffic-classifier
**Question:** How much detection capability survives as handshake features degrade?

Ordered by term. Do the top block first — everything else depends on it.

---

## PHASE 0 — Week 1 Gate (do before anything else)

The whole project dies if the data has no encrypted malicious traffic. Prove it does, first.

- [ ] Download IoT-23 v2 (full version, with pcaps — not the light version)
- [ ] Run protocol audit: `tshark -Y "tls.handshake.type==1"` per scenario
- [ ] Count TLS handshakes per candidate scenario
- [ ] Also audit the malware-traffic-analysis.net pcaps — verify TLS presence before committing to them
- [ ] Build a table: source / total flows / TLS flows / malicious TLS flows
- [ ] **Decision gate:** any dataset with no encrypted malicious traffic is out
- [ ] Write the audit table into the proposal as justification

### Storage check (do it now, not in week 4)

- [ ] Estimate disk: 100–300k flows of full pcap = potentially hundreds of GB
- [ ] Decide capture depth up front — full payloads are dead weight (metadata is the premise), BUT you can't snap short either:
- [ ] ⚠️ Do NOT use `tcpdump -s 96` — a full TLS ClientHello is 300–600 bytes, so snapping short truncates the extension list and JA4 extraction becomes impossible
- [ ] **Preferred:** run Zeek live on the interface, keep only the logs, no pcap retained — solves storage and JA4 in one move
- [ ] **Fallback** if you must keep pcap: capture full frames (`-s 0`) and control size via retention/rotation, never via snaplen
- [ ] Confirm the homelab / TrueNAS box has the space for your chosen approach
- [ ] Set a retention rule so captures don't silently fill the disk mid-project

---

## PHASE 1 — Proposal & Ethics (Term 1, weeks 1–4)

Get the sign-off before you touch a red-team framework.

- [ ] Finalise proposal document
- [ ] Draw the lab network diagram (isolated VLAN, egress controls)
- [ ] Write the ethics form — "no live malware, red-team frameworks only"
- [ ] Get written supervisor authorisation for lab C2 traffic
- [ ] Confirm supervisor can mark networking + methodology (ML specialist not required)
- [ ] Lock the four feature conditions: full / no-SNI / randomised-fingerprint / timing+size only
- [ ] Find out the interim submission deadlines and put them in this file
- [ ] Book a recurring supervisor checkpoint (fortnightly if allowed)

---

## PHASE 2 — Lab Build (Term 1, weeks 3–6)

This is the bottleneck. Start early. If it slips to spring you are in trouble.

### Infrastructure

- [ ] Set up isolated VLAN (separate network segment, walled off from home network + internet)
- [ ] Configure egress controls so nothing leaves the lab
- [ ] Set up capture point (SPAN / bridge interface)
- [ ] Verify capture works end to end on throwaway traffic

### Malicious traffic (C2)

- [ ] Deploy Sliver
- [ ] Deploy Mythic
- [ ] Deploy Havoc (if time allows)
- [ ] Configure 4–6 sleep / jitter profiles per framework
- [ ] Confirm C2 is running over TLS 1.3
- [ ] Capture. Target 20–50k flows
- [ ] Record ground-truth beacon parameters per capture

### Benign traffic

- [ ] Scripted browsing (Playwright / Selenium, top-500 sites)
- [ ] Streaming + package updates + OS background chatter
- [ ] Run across 4 distinct client stacks (e.g. Win/Chrome, Linux/Firefox, Android, headless Go)
- [ ] Route some traffic over WAN and VPN, not just LAN
- [ ] Inject realistic RTT/jitter/loss with `tc netem`
- [ ] Capture. Target 100–300k flows

### Critical rule

- [ ] Benign and malicious captured in the SAME environment (or the model learns the network, not the threat)

### Contingency (write the answer down before you're asked)

- [ ] If lab capture fails or produces unusable traffic → fall back to malware-traffic-analysis.net + Stratosphere TLS captures as primary, lab as supplement
- [ ] One-line fallback plan written into the proposal (examiners ask for this)

---

## PHASE 3 — Literature Review (runs THROUGHOUT Term 1 — start now, alongside the lab)

This is the biggest writing block. Leaving it to Term 2 is the classic FYP mistake.

- [ ] Set up a reference manager (Zotero) in week 1
- [ ] Add every paper as you read it — don't batch it at the end
- [ ] Read the dataset-critique papers first (Engelen 2021, Lanvin 2023) — you're citing them anyway
- [ ] Build the comparison table incrementally: prior work by dataset / features / model / metric / whether they used corrected datasets + order-stable fingerprints
- [ ] Draft the chapter across Term 1 so Term 2 is polishing, not writing from zero

---

## PHASE 4 — Feature Pipeline (Term 1, weeks 6–9)

- [ ] Install Zeek
- [ ] Install FoxIO JA4 plugin
- [ ] Extract conn.log + ssl.log features
- [ ] Compute JA4 as raw hash (variant A)
- [ ] Decompose JA4 into subfields (variant B): TLS version, SNI present/absent, cipher count, extension count, ALPN, sig-alg
- [ ] Extract packet size sequence features
- [ ] Extract inter-arrival timing features
- [ ] **Strip all host identifiers**: IPs, ports, MACs
- [ ] Sanity check: train on IP-derived features alone, show it hits ~0.99 (leakage demo for the report)

### Reproducibility discipline (cheap marks — do it from day one)

- [ ] Pin all dependencies (`requirements.txt` with versions, or a lock file)
- [ ] Fix random seeds everywhere (numpy, sklearn, train/test split)
- [ ] Document the pipeline end to end in the README (capture → Zeek → features → model)
- [ ] Keep the feature extraction scripts in the repo, not in a notebook you'll lose

---

## PHASE 5 — Supplementary Data (Term 1)

Real-ECH capture is your novelty (see Hard Rules) — so it happens in Term 1, not the term gap.

- [ ] Pull malware-traffic-analysis.net pcaps (TLS-using families)
- [ ] Pull post-2018 Stratosphere Malware Capture Facility captures
- [ ] Real ECH capture (do this in Term 1): Firefox + DoH against Cloudflare-fronted sites
- [ ] Confirm ECH is active (Wireshark shows `encrypted_client_hello` extension)
- [ ] Capture a few thousand real ECH flows to validate the simulation

---

## PHASE 6 — Modelling (Term 2, weeks 1–5)

- [ ] Random Forest (primary)
- [ ] Logistic Regression (interpretable floor)
- [ ] LightGBM (tabular sanity check)
- [ ] Trivial single-feature threshold (baseline)
- [ ] Suricata / Zeek + ET Open rules on same pcaps (baseline)
- [ ] Handle imbalance with class weights — report WITH and WITHOUT
- [ ] Do NOT use SMOTE (invents impossible flows)
- [ ] Permutation importance (not RF impurity importance)

---

## PHASE 7 — Evaluation (Term 2, weeks 4–7)

The heart of the marks. Don't rush it.

- [ ] Implement leave-one-capture-session-out splits
- [ ] For IoT-23: leave-one-family-out (cross-family generalisation)
- [ ] Test sets NEVER rebalanced — realistic proportions only
- [ ] Report recall at ≤1% FPR (bound to full-feature condition)
- [ ] Report stricter ≤0.1% FPR tier
- [ ] Report PR-AUC as headline (not accuracy, not F1)
- [ ] Run all 4 feature conditions → build the degradation curve
- [ ] Cross-dataset transfer: train on lab, test on IoT-23, report the drop
- [ ] Compare raw JA4 vs decomposed JA4 (in-domain and on transfer)
- [ ] Validate simulated ECH against real ECH capture

---

## PHASE 8 — Stretch (only if ahead)

Cut all of this first if time is tight.

- [ ] Deployable sensor: capture → flow → feature → infer → alert
- [ ] Run on Raspberry Pi or OPNsense
- [ ] Measure throughput, per-flow latency, memory
- [ ] This is what makes the demo good — but it is not load-bearing

---

## PHASE 9 — Report & Viva (Term 2, weeks 6–10)

- [ ] Finalise literature review chapter (drafted in Phase 3 — now polish + fill gaps)
- [ ] Methodology chapter — justify every dataset decision, including the rejections
- [ ] Results chapter — degradation curve is the centrepiece
- [ ] Discussion — what the transfer drop means for real deployment
- [ ] Future work chapter — deep sequence models, adversarial evasion, QUIC/HTTP3, full ECH-era detection
- [ ] Prep viva answers to the 5 hard questions (dataset validity, base rate, split leakage, novelty, generating malicious traffic)
- [ ] Publish the labelled C2 beacon dataset alongside the thesis (concrete artefact)

---

## HARD RULES (pin these)

- [ ] Lab capture happens in Term 1. Not spring.
- [ ] Benign + malicious from the same environment for training.
- [ ] Test set never rebalanced.
- [ ] No live malware. Ever.
- [ ] Home capture = own devices only, never the router (GDPR).
- [ ] Real-ECH validation is the novelty. Capture it in Term 1, don't drop it when time gets tight.
- [ ] Lit review runs through Term 1. Don't leave it to Term 2.
- [ ] Decide capture depth before you capture anything — Zeek-live-keep-logs is the default. Never snap short (`-s 96`), it kills JA4.

---

## PUSHED TO FUTURE WORK (don't build these)

- Deep learning / LSTM / CNN on packet sequences
- Multi-class attack-type classification
- Unsupervised / zero-day novelty detection
- Live inline deployment at production line rates
- Full QUIC / HTTP3 analysis
- Adversarial traffic-shaping countermeasures