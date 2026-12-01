<h1 align="center">Secure Scale Systems Ltd</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3500&pause=1200&color=18BFEA&center=true&vCenter=true&width=640&lines=Configuration+is+a+claim.+Evidence+is+an+answer.;Is+every+log+source+still+sending%3F;Does+the+detection+actually+fire%3F;When+was+it+last+proven%3F" alt="Configuration is a claim. Evidence is an answer." />
</p>

<p align="center">Microsoft cloud security engineering · UK registered company 16405375</p>

<p align="center">
  <a href="https://www.securescalesystems.com"><img src="https://img.shields.io/badge/Website-securescalesystems.com-18BFEA?style=flat-square" alt="Website" /></a>
  <a href="https://www.securescalesystems.com/evidence"><img src="https://img.shields.io/badge/Evidence-ledger-091827?style=flat-square" alt="Evidence ledger" /></a>
  <a href="mailto:hello@securescalesystems.com"><img src="https://img.shields.io/badge/Email-hello%40securescalesystems.com-56616b?style=flat-square" alt="Email" /></a>
</p>

We investigate the space between what a Microsoft environment says is enabled and what the evidence shows is working. Every claim below links to the evidence behind it.

```mermaid
flowchart LR
    A[Is the data<br/>arriving?] --> B[Does the<br/>detection fire?]
    B --> C[Does the<br/>response work?]
    C --> D[When was it<br/>last proven?]
    D -. re-test .-> A
```

### Which question keeps you up at night?

<details>
<summary><b>Our Sentinel is quiet. Is that good news?</b></summary>

<br/>

Maybe. Quiet can also mean a log source stopped sending, and nothing errors when that happens. The rules stay enabled and look healthy.

- **What we check:** which tables are receiving data, which expected sources have sent nothing, and which analytics rules depend on them.
- **What you get:** a list of the rules that cannot fire today, and why.
- **Our own result:** in our lab, 3 of the 6 sources our rules depended on had sent nothing for 30 days, so 4 of 10 rules could not have fired. [How we check](https://github.com/RabiatuMohammed/sentinel-detections#data-source-health-detection-assurance)

</details>

<details>
<summary><b>Would we catch a stolen session pulling patient data?</b></summary>

<br/>

Attackers who steal a session sign in as a real member of staff, then download records in bulk. We built and tested a Sentinel rule and playbook for exactly that.

- **Lab result:** a test account downloaded 60 synthetic patient files; the rule raised a High alert and the playbook revoked the sessions **55 minutes after the download, with no manual step**.
- **Try it:** pick one of the nine test users and see whether the rule fires. [Will this rule fire?](https://www.securescalesystems.com/work/phi-exfiltration)

</details>

<details>
<summary><b>Does our automated response actually work?</b></summary>

<br/>

A playbook that has never run against a real incident is an assumption. Ours failed on its first run with a 400 error; we fixed it, re-ran the whole chain, and confirmed the result in the Entra ID audit log, not just the playbook's own output.

- **What we test:** the trigger, the permissions, each action, and an independent record that the action happened.
- **What we state:** which paths are proven and which are not yet tested. [Read the limitations](https://github.com/RabiatuMohammed/sentinel-detections/tree/main/detections/DET-PHI-01-phi-bulk-download#known-limitations)

</details>

<details>
<summary><b>When did our detections last actually fire?</b></summary>

<br/>

Most teams cannot answer this. We keep a dated ledger for our own lab: each detection, when it last fired on a controlled test, and where the evidence is. It marks itself Re-test due after 30 days.

- **See ours:** [securescalesystems.com/evidence](https://www.securescalesystems.com/evidence)
- **What you get:** the same ledger for your environment, and the tests behind it.

</details>

### What we have proven so far

```mermaid
timeline
    Oct 2026 : Found 3 of 6 lab log sources silent for 30 days
    Nov 2026 : PHI exfiltration contained 55 minutes after download
    Dec 2026 : Hunting query accepted into Microsoft's Azure-Sentinel
```

| | Evidence |
|---|---|
| **Accepted by Microsoft** | Our founder's hunting query and a MITRE mapping fix, reviewed and merged into Microsoft's Azure-Sentinel repository: [#15666](https://github.com/Azure/Azure-Sentinel/pull/15666) · [#15633](https://github.com/Azure/Azure-Sentinel/pull/15633) |
| **Detection engineering** | Detections with test harnesses, dated lab evidence and stated limitations: [sentinel-detections](https://github.com/RabiatuMohammed/sentinel-detections) |
| **M365 security resources** | Conditional Access templates, KQL queries and Sentinel rule specifications: [m365-security-resources](https://github.com/securescalesystems/m365-security-resources) |

### Prove us wrong

Think one of our detections misses an attack? [Open a Break my detection issue](https://github.com/RabiatuMohammed/sentinel-detections/issues/new?template=break-my-detection.yml). If you are right, your scenario goes into the test harness and you get the credit.

<details>
<summary><b>How we state results</b></summary>

<br/>

- Lab work is described as lab work, not as client outcomes.
- A result is bounded by its data sources, time window and tests.
- An empty query result is not proof that there is no risk.
- What has not been tested is listed alongside what has.

</details>

<p align="center"><a href="mailto:hello@securescalesystems.com?subject=One%20question%20about%20our%20Microsoft%20security"><b>Start with one question: hello@securescalesystems.com</b></a></p>

<sub>Founded by Rabiatu Mohammed.</sub>
