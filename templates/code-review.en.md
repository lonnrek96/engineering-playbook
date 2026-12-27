# Code Review Record

Copy this page so the review decision, individual findings, and follow-up all point to the same diff. See the [engineering checklist](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.en.md) and [design patterns](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/design-patterns.en.md).

## Review scope

- **Change link, requirements, and expected behavior** [Fill in]
- **Comparison baseline, candidate version, and review date** [Fill in]
- **Affected entry points, data, callers, and dependencies** [Fill in]
- **Complete acceptance results (all 29 checks for the same candidate version)** [Link to results]

If you need a new record, use the [Engineering Acceptance Record template](https://github.com/lonnrek96/engineering-playbook/blob/main/templates/acceptance-checklist.en.md). In the review itself, cite only the relevant acceptance IDs and case or evidence locations.

## Review steps

1. Read the actual diff against the requirements. Follow normal entry points through rules, persistence, and dependencies. Verify that existing callers and older data still work as agreed.
2. Trace outcomes along affected failure paths. As relevant to the change, check where authorization is enforced, write and transaction boundaries, concurrency, external effects, and compatibility. If a safeguard could block normal use, also check a valid case that differs only in the decisive condition.
3. Check the version, cases, and evidence in the complete acceptance record. Confirm the environment and coverage for the evidence, and check each exclusion against the actual diff. If evidence is missing or an outcome is unknown, record the gap in a finding or under remaining risks.
4. If the change introduces an abstraction, dependency, setting, or service, identify where simpler options fall short of current requirements. Check whether the benefits justify the maintenance and recovery costs. See [P2-09](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.en.md#p2-09).

## Findings

Copy one set of fields for each finding. Classify it by impact as Blocking, Evidence needed, or Suggestion. Describe the difference in terms someone can use to reproduce or locate it. If there are no findings, enter “None” and list what you checked.

### [Describe the observable issue]

- **Severity and resolution status** [Blocking / Evidence needed / Suggestion, Open / Awaiting re-review / Resolved]
- **Diff location and relevant acceptance IDs** [File, line number, or permanent link, plus ID and case number]
- **Trigger and expected behavior** [Which action, data, or timing triggers the issue, and what the specification requires]
- **Observed outcome and evidence** [Observable behavior, test results, or evidence still missing]
- **Impact and risk** [Affected users, data, or dependent flows and what happens to them]
- **Fix and re-review** [Required outcome, case to verify, responsible role, and version to re-review]

Suppose the contract scopes keys independently by tenant, but a new uniqueness constraint covers only the request key. Check whether the constraint incorrectly blocks valid requests from different tenants using the same key. Identify the constraint location and cite the cross-tenant case under [P0-01](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.en.md#p0-01). If the case has yet to run, mark the finding Evidence needed and record the expected result. Both tenants succeed independently and their data stays isolated.

## Review decision

- **Decision** Pending (choose Approve, Request changes, or Pending)
- **Rationale and open items** [Cite findings, acceptance IDs, or evidence]
- **Remaining risks and verification gaps** [Affected flows, mitigation, responsible role, and conditions for follow-up]
- **Re-review record** [Version after fixes, diff rechecked, additional test evidence, and decision]

Choose Request changes for any blocking finding. If complete acceptance results are still missing or any applicable item is marked Fail or Unverified, keep the decision Pending or choose Request changes based on the current findings. After fixes, recheck the affected diff and acceptance evidence for the new candidate version.

## Attribution and modifications

This template comes from the [Code Review Record][origin] in the Engineering Playbook by madebyteh (@lonnrek96) and is licensed under [CC BY 4.0][license]. [Playbook home](https://github.com/lonnrek96/engineering-playbook/blob/main/README.md)

- **Adapted by** [Fill in]
- **Summary of modifications** [Fill in]

[origin]: https://github.com/lonnrek96/engineering-playbook/blob/main/templates/code-review.en.md
[license]: https://creativecommons.org/licenses/by/4.0/
