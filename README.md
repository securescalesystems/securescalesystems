<picture>
  <source media="(max-width: 600px)" srcset="assets/brand/prismatic-glass-architecture-small.webp">
  <img src="assets/brand/secure-scale-systems-evidence-v2.jpg" alt="Secure Scale Systems — architectural glass refracting light. Beyond configuration. Beyond assumption. Into evidence." width="1200">
</picture>

# Secure Scale Systems Ltd

**Beyond configuration.**<br>
**Beyond assumption.**<br>
**Into evidence.**

Independent, UK-registered cybersecurity company specialising in Microsoft Detection Engineering, Detection Assurance and Detection Research.

[Corporate website](https://www.securescalesystems.com) · [Evidence ledger](https://www.securescalesystems.com/evidence) · [Enquiries](mailto:hello@securescalesystems.com)

## The Architecture of Evidence

A configured control is a starting point. Evidence shows whether the data arrived, the detection fired and the response worked.

**Find what others overlook. Fix what fails. Prove what works.**

### Detection Engineering

Build and refine Microsoft Sentinel detections around a defined threat, the telemetry it leaves and a test that can challenge the result. Publish the logic, prerequisites and tuning decisions alongside the limitations.

### Detection Assurance

Check the dependencies behind a detection: source coverage, freshness, arrival delay, rule execution and response behaviour. An empty query result does not establish that there is no risk.

### Detection Research

Investigate missed scenarios, false positives and assumptions in detection logic. Use synthetic fixtures and controlled laboratory experiments to make findings reproducible and open to challenge.

## Verified engineering evidence

The public record below documents **internal laboratory work**, using test accounts and synthetic data in one Microsoft 365 and Sentinel tenant. These are bounded observations, not commercial client outcomes, production benchmarks or guarantees of coverage.

**Telemetry and rule dependencies.** The published assurance work records **3 of 6 required sources silent for 30 days**, leaving **4 of 10 dependent rules unable to fire**. The work distinguishes a source that stopped sending from one that never connected. [Read the data-source health findings](https://github.com/RabiatuMohammed/sentinel-detections#data-source-health-detection-assurance).

**Synthetic healthcare-data experiment · 20–24 November 2026.** DET-PHI-01 was tested with a nine-user synthetic harness and live lab downloads of **60 synthetic files**. On 24 November, the morning run raised a High alert and recorded automated session revocation approximately **55 minutes after the download**, with no manual step. The evening watchlist-only run also exercised a repeat alert joining an open incident, with recorded revocation after approximately **27 minutes**. These timings describe those runs; the exact session-invalidation delay was not measured. [Read the validation results and evidence references](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/detections/DET-PHI-01-phi-bulk-download#validation-results-lab-november-2026).

**Response automation that failed before it worked.** The first playbook run returned `400 BadRequest`. The documented fixes corrected the Graph request URI and added its missing `Content-Type` header. Subsequent runs were checked against the Entra ID audit log and a browser sign-in prompt, not only the playbook's success status. [Read the engineering record](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/detections/DET-PHI-01-phi-bulk-download#how-this-was-built).

**Detection validation · 4 December 2026.** A leaver-account query had returned the expected row in a manual test, but no analytics rule was running it. After deployment in the lab, a new controlled test produced an incident. A query returning a row and an operational detection firing are different evidence. [Read the correction](https://github.com/RabiatuMohammed/sentinel-detections#4-december-2026-the-rule-was-not-running).

<details>
<summary><strong>Scope, reproducibility and known limitations</strong></summary>

- The published lab results have not been established against production data or volumes. Each tenant needs its own telemetry checks, tuning and validation.
- DET-PHI-01's synthetic harness covers nine scenarios. Follow the documented [testing instructions](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/detections/DET-PHI-01-phi-bulk-download#testing) and [setup order](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/detections/DET-PHI-01-phi-bulk-download#setup-order). Building a harness is not the same as executing it in a workspace.
- The failure-comment path and a Medium incident escalating to High through a later alert remain untested in the published record. Redeployment of the exported playbook template is also described as untested.
- Documented coverage gaps include downloads below the hourly threshold, previously learned attacker IPs, masked sign-in addresses and IPv4/IPv6 mismatches. Records arriving beyond the configured delay are not evaluated by DET-PHI-01; a separate assurance rule flags them.
- The documented offline validator run on 28 November 2026 passed 16 of 17 KQL files; the remaining file is a fragment checked within its enclosing pipeline. This is syntax/schema validation, not live detection execution.
- See the [complete limitations](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/detections/DET-PHI-01-phi-bulk-download#known-limitations) and [dated write-up and evidence index](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/docs/DET-PHI-01).

</details>

## Open-source contributions

Founder **Rabiatu Mohammed** contributed these changes to Microsoft's public **Azure-Sentinel** repository:

- [PR #15666 — sign-ins after employee termination](https://github.com/Azure/Azure-Sentinel/pull/15666), merged **1 December 2026**. A hunting query covering interactive and non-interactive sign-ins after an employee's termination date.
- [PR #15633 — Cloud Accounts technique mapping](https://github.com/Azure/Azure-Sentinel/pull/15633), merged **17 November 2026**. Added MITRE ATT&CK sub-technique **T1078.004** to `SigninAttemptsByIPviaDisabledAccounts` and updated the rule version.

These are open-source contributions. They do not imply Microsoft endorsement, certification or a formal partnership.

## Evidence Lab

Our [Evidence Lab](https://www.securescalesystems.com/research) separates internal investigations from proposed research. Explore the code, test fixtures and documented lab results:

- **[sentinel-detections](https://github.com/RabiatuMohammed/sentinel-detections)** — maintained under the founder's `RabiatuMohammed` account. Detection logic, assurance queries, synthetic tests and documented limitations.
- **[m365-security-resources](https://github.com/securescalesystems/m365-security-resources)** — maintained under the corporate `securescalesystems` account. Conditional Access templates, KQL queries and Sentinel rule specifications with prerequisites and lab-use guidance.

### Which question keeps you up at night?

<details>
<summary><strong>Our Sentinel is quiet. Is that good news?</strong></summary>

Maybe. A source can stop sending while its rules remain enabled. Start with the expected tables, their last arrivals and the detections that depend on them. [Inspect the assurance work](https://github.com/RabiatuMohammed/sentinel-detections#data-source-health-detection-assurance).

</details>

<details>
<summary><strong>Would we catch a stolen session pulling patient data?</strong></summary>

Challenge DET-PHI-01 with a synthetic scenario. The existing nine-user harness includes unfamiliar networks, absent sign-in history, repeat downloads and cases that should not alert. [Read the harness and expected results](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/detections/DET-PHI-01-phi-bulk-download#testing) or explore the [website case study](https://www.securescalesystems.com/work/phi-exfiltration).

</details>

<details>
<summary><strong>Does our automated response actually work?</strong></summary>

Check the trigger, permissions, each action and an independent record of the outcome. A successful workflow status is insufficient evidence on its own. [Read the response results and remaining gaps](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/detections/DET-PHI-01-phi-bulk-download#known-limitations).

</details>

<details>
<summary><strong>When did our detections last actually fire?</strong></summary>

Look for a dated controlled test and the incident or response it produced. Historical validation does not establish present health. [Visit the evidence ledger](https://www.securescalesystems.com/evidence) and inspect the linked test record.

</details>

## Evidence Journal

[Evidence Journal](https://www.securescalesystems.com/journal) publishes field notes and case studies with their methods and limitations. Start with [When silence is mistaken for security](https://www.securescalesystems.com/work/when-silence-is-mistaken-for-security), published **9 December 2026**: an educational note drawn from the internal telemetry investigation, not a new experiment or client result.

## The Evidence Sessions

**Planned; registration is not open.** [The Evidence Sessions](https://www.securescalesystems.com/evidence-sessions) proposes a monthly gathering for Microsoft security practitioners: two talks and a shared discussion. Speaker enquiries are welcome; no dates or speakers are confirmed. [Express interest](mailto:hello@securescalesystems.com?subject=The%20Evidence%20Sessions).

## Strategic Partnerships

We welcome discussions with managed service providers, technology consultancies and researchers about defined engineering scopes, telemetry investigations and reproducible detection testing. [Explore the partnership approach](https://www.securescalesystems.com/partnerships). Engagements require agreed scope, responsibilities and authorisation; this invitation does not claim an existing partner relationship.

### Proposed client delivery architecture

The future delivery model envisages **Azure Lighthouse**, least-privilege delegated access, **client-owned infrastructure** and evidence-based detection assurance. Cross-tenant laboratory validation is a prerequisite. This architecture is **not presented as operational or production-proven**.

## Detection Vitals

**Under development; not a commercially operational product.** [Detection Vitals](https://www.securescalesystems.com/detection-vitals) explores how to track changes in detection dependencies and identify evidence that needs a fresh test, initially for Microsoft Sentinel and Entra ID. These are proposed capabilities. There is no live service or enrolment.

## Technical community participation

### Prove us wrong

Think one of our detections misses an attack or alerts on something harmless? [Open a Break my detection issue](https://github.com/RabiatuMohammed/sentinel-detections/issues/new?template=break-my-detection.yml) with a reproducible synthetic scenario. A confirmed gap can become a test case, a rule correction or a documented limitation, with contributor credit unless you prefer otherwise.

Follow the repository's [contribution guidance](https://github.com/RabiatuMohammed/sentinel-detections/blob/main/CONTRIBUTING.md). Keep credentials, tenant identifiers, patient data and confidential evidence out of public issues.

## Commercial and research enquiries

Start with the control, detection or assumption you want to examine.

**[hello@securescalesystems.com](mailto:hello@securescalesystems.com)** · [securescalesystems.com](https://www.securescalesystems.com)

Secure Scale Systems Ltd · United Kingdom · Company No. 16405375<br>
Founded by Rabiatu Mohammed.
