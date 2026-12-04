# SentinelPolicy
A working prototype for centralized firewall policy audit review across FortiGate, AWS, and GCP.

![AWS report showing a failed SSH exposure check](./images/sentinelpolicy.png)
![AWS report showing a failed SSH exposure check](./images/priority-review.png)

## Why I built it
My security operations experience at AirAsia prompted me to explore a practical question. Could a reviewer use one workflow to assess firewall policies across different platforms and trace a finding back to the evidence behind it?

## What I implemented
I built a workbench that uses RuleScope to assess uploaded FortiGate configurations and Prowler to run on-demand AWS and GCP assessments. SentinelPolicy brings the results into one interface where a reviewer can inspect findings, review their control mappings, and generate an audit report.

Place two screenshots here, ideally showing the same finding:
- ## Finding detail.

![AWS report showing a failed SSH exposure check](./images/dashboard-proof.png)

- ## Report output.

![AWS report showing a failed SSH exposure check](./images/report-proof.png)

## Where it could save time and cost
The clearest potential saving is analyst time spent preparing evidence. A reviewer can select findings and generate a report with the evidence and control references already organized. That could reduce the time spent copying scanner output into a report during each review cycle. Savings have yet to be measured. I’d validate them by timing the same review manually and with SentinelPolicy.

## Project status
Working prototype demonstrated in a personal AWS test environment. A future milestone is comparing two FortiGate configuration snapshots so a reviewer can see which rules were added, removed, or changed between audits.
