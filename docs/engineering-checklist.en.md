# 29 Engineering Acceptance Checks

[Back to the playbook](../README.md) · [Design patterns](design-patterns.en.md) · [Acceptance checklist template](../templates/acceptance-checklist.en.md) · [Six payment cases](#payments) · [繁體中文](engineering-checklist.md)

Submitting the same order twice should create just one order. When two customers try to buy the last item at the same time, both requests are valid, but only one can succeed. Idempotency handles the first case, and concurrency control handles the second. If the payment succeeds before the local system receives a response, the system also needs a way to verify the external outcome and recover the order.

The playbook uses concrete failures like these to guide design choices. Identify the conditions that must always hold, then choose the simplest design that preserves them.

> [!IMPORTANT]
> Once a team adopts this checklist, assess the applicability of every item for each development change, bug fix, refactor, and review. Check the current change and the existing flows it affects, and follow any stricter project requirements. P0, P1, and P2 distinguish risks and verification methods. Every applicable item across all three tiers must pass.

## Browse by risk

**[P0 · Data correctness and security](#p0)** · [Idempotency](#p0-01) · [Atomicity](#p0-02) · [Concurrency Control](#p0-03) · [Consistency](#p0-04) · [Data Integrity](#p0-05) · [Authorization](#p0-06) · [State Machine](#p0-07) · [Fail Closed](#p0-08) · [Input Validation](#p0-09) · [Monetary Precision](#p0-10)

**[P1 · Failure recovery and system stability](#p1)** · [Recoverability](#p1-01) · [Retry Policy](#p1-02) · [Timeout](#p1-03) · [Fault Isolation](#p1-04) · [Eventual Consistency](#p1-05) · [Observability](#p1-06) · [Auditability](#p1-07) · [Backward Compatibility](#p1-08) · [Rollback](#p1-09) · [Resource Limits](#p1-10)

**[P2 · Architecture quality and long-term maintenance](#p2)** · [Single Source of Truth](#p2-01) · [Separation of Concerns](#p2-02) · [Determinism](#p2-03) · [Least Privilege](#p2-04) · [Testability](#p2-05) · [Contract Compatibility](#p2-06) · [Regression Prevention](#p2-07) · [Graceful Degradation](#p2-08) · [Avoid Overengineering](#p2-09)

## How to assess a change

Write down the failure you want to prevent, then choose how to verify it. Use the product specification to determine whether inventory may go negative, which refund rules apply, and what deadlines to enforce. The examples below illustrate the risks.

1. Before designing, use the actual capabilities, data flows, and dependencies to identify applicable IDs, invariants, expected outcomes, and verification methods. Mark unknowns as Unverified. Keep cases in the record if they fail.
2. During implementation, place safeguards at the layer that can guarantee the outcome. Use the product specification to determine amounts, roles, deadlines, and limits. Record any missing prerequisite decision as a blocker. Adding features, incurring costs, and carrying out operations require their own authorization.
3. During acceptance, use synthetic data in an isolated environment. Test normal, failure, and boundary cases, plus any applicable concurrency and recovery scenarios. If a safeguard could block a valid operation, also test a valid case that differs only in the decisive condition. Verify persisted results and side effects. Use local substitutes for external services and identify which live integrations remain Unverified. For P2, review the actual diff and dependencies, and include tests for behavior changes. You may reuse valid evidence when the inputs and environment are unchanged.
4. For delivery, record Pass, Fail, Unverified, or Not applicable by ID. Include the case or review location, expected outcome, actual outcome, status, sanitized evidence, and gaps. For writes or external operations, record persisted results, call counts, and actual effect counts separately. You may group IDs that share evidence or a reason for being Not applicable. Base each Not applicable decision on project facts. Mark missing, skipped, blocked, or inconclusive checks as Unverified and explain their impact. Record an overall decision. It can be Pass only if every applicable item passes.

<a name="p0"></a>

## P0 · Data correctness and security

<a name="p0-01"></a>

### P0-01 Idempotency

- Prevent duplicate payments and orders.
- Verify each of the following during acceptance.
  - Assess applicability for every development change, bug fix, refactor, and review. For writes or external side effects involving payments, orders, inventory, points, email, paid AI calls, webhooks, schedules, queues, data migrations, or initialization, define how to identify the same operation and specify the deduplication scope and retention period. Mark this item Not applicable only if there is no relevant impact, and explain why.
  - Deduplicate where the write or operation actually happens. Disabling a button in the UI alone is insufficient. When the external outcome is unknown, verify or reconcile it first. If you cannot confirm the outcome or safely retry, pause and route it for manual review.
  - In an isolated environment, test repeated clicks or resubmissions, concurrent duplicate requests, a retry after a successful operation whose response timed out, and a restart and rerun after interruption. Check the final data and counts of external effects. The same operation should take effect once, and two independent valid operations should both take effect even if their contents match. If you use idempotency keys, verify that different content under the same key is rejected or yields an explicit conflict.
  - Evaluate same-key conflicts within the agreed deduplication scope and retention period. Use distinct requests that could each succeed on their own to verify the reason for rejection. Retry with a fresh key to show the valid request can succeed. If keys are scoped by tenant, verify that both tenants can use the same key successfully and that their results stay isolated. If keys expire, test before, at, and after expiration. If resubmission has a deadline, test the latest possible retry, including delayed delivery and manual replay. If there is no deadline, simulate a delayed replay. Once deduplication coverage ends, use a stable business identifier to verify or reconcile the operation, or route it for review. A replay beyond the deduplication window cannot be treated as a new operation by default. Test consumer interruptions separately under [P0-02](#p0-02).
  - Include each case, its expected and actual outcomes, and evidence in the handoff. Explain why any individual scenario is Not applicable. Mark missing or inconclusive checks as Unverified and record the risks. Acceptance can be Pass only when every required check has been verified and meets expectations.

<a name="p0-02"></a>

### P0-02 Atomicity

- Prevent partial local writes and external charges that succeed without a corresponding order available for reconciliation.
- Inject a failure between dependent writes and verify that the transaction either commits everything or rolls everything back. When deduplicating messages, commit the consumer's completion marker and local business writes in the same transaction or provide an equivalent guarantee. Test interruption and redelivery before and after commit at the actual boundaries. If there are two separate writes, also test interruption between them. If the consumer acknowledges receipt (ACK), also test after commit and before ACK. Check the business result and the record used for deduplication. Each effect must occur exactly once. If systems cannot roll back together, verify the pending state, compensation, and reconciliation. Check external effects separately under [P0-01](#p0-01).

<a name="p0-03"></a>

### P0-03 Concurrency Control

- Prevent two separate orders from buying the last item at the same time.
- Make distinct requests compete for the last available resource or update the same version concurrently. Verify that the system prevents overselling, lost updates, and silent overwrites.

<a name="p0-04"></a>

### P0-04 Consistency

- Prevent discrepancies between the order amount and the amount collected.
- Recalculate independently against the specification and compare the line items, totals, ledger, and all read entry points. Check replicas that may lag under [P1-05](#p1-05).

<a name="p0-05"></a>

### P0-05 Data Integrity

- Prevent disallowed negative inventory, orphaned records, and invalid relationships.
- Test missing, duplicate, and out-of-range values, invalid relationships, and deletion of referenced records. Verify storage-layer constraints and deletion policies.

<a name="p0-06"></a>

### P0-06 Authorization

- Prevent merchant A from reading or changing merchant B's data.
- Test the actual API, RPC, and directly accessible data entry points using an authorized identity, an anonymous request, another user's identity, a cross-tenant identity, and an identity with revoked access. Verify that unauthorized parties can neither access restricted data nor make changes.

<a name="p0-07"></a>

### P0-07 State Machine

- Prevent a refunded order from being marked paid again.
- Use the state table to test valid transitions, skipped steps, out-of-order events, and replay after a terminal state. Verify that stale events cannot overwrite newer state or trigger invalid side effects.

<a name="p0-08"></a>

### P0-08 Fail Closed

- Prevent automatic approval when a verification service fails.
- Simulate missing, timed-out, or failed authorization, verification, or required configuration. Verify that protected operations are denied or paused and permissions stay restricted.

<a name="p0-09"></a>

### P0-09 Input Validation

- Prevent the backend from accepting invalid quantities, prices, or formats.
- At trusted entry points, test types, lengths, ranges, formats, and combinations of fields. Reject invalid input before recording it. Determine authoritative values such as prices and roles from trusted sources.

<a name="p0-10"></a>

### P0-10 Monetary Precision

- Prevent settlement and refund errors caused by calculating decimal monetary amounts directly with binary floating-point arithmetic.
- Independently calculate boundary values, allocations, discounts, and partial refunds using the currency, precision, and rounding rules. Verify totals at every step and the final balance.

<a name="p1"></a>

## P1 · Failure recovery and system stability

<a name="p1-01"></a>

### P1-01 Recoverability

- Prevent tasks from getting stuck indefinitely after a crash.
- Interrupt, cancel, or restart work at critical steps. Verify progress, release of locks or leases, resumption, and the final state. Work must be able to recover from interruption.

<a name="p1-02"></a>

### P1-02 Retry Policy

- Prevent unlimited retries from overwhelming services or driving up costs.
- Distinguish transient failures, permanent failures, and unknown outcomes. Simulate a persistent failure and verify backoff, attempt or time limits, when retries stop, and the path for manual intervention.

<a name="p1-03"></a>

### P1-03 Timeout

- Prevent an unresponsive external API from stalling an entire flow.
- Delay a dependency or make it unresponsive. Verify deadlines, cancellation, resource release, and handling of late results. Ensure stale responses cannot overwrite newer data.

<a name="p1-04"></a>

### P1-04 Fault Isolation

- Prevent an email service failure from blocking order placement.
- Make a nonessential dependency fail or accumulate a backlog. Verify that other requests and core flows still meet the specification and that the failure cannot exhaust shared resources.

<a name="p1-05"></a>

### P1-05 Eventual Consistency

- Prevent local state from remaining outdated indefinitely after an external payment succeeds.
- Verify that affected replicas or cross-system state converge within the agreed time. If the system relies on notifications, simulate delays, out-of-order delivery, and complete loss separately. For complete loss, withhold notifications throughout the test and verify convergence through follow-up queries, reconciliation, or an equivalent mechanism. Also verify detection and handling after the deadline. If the business outcome is unknown, verify that the operation remains pending review after the deadline, that an alert fires, and that someone can take over. The system must avoid reporting success or repeating the operation while the outcome is unknown.

<a name="p1-06"></a>

### P1-06 Observability

- Prevent failures whose causes cannot be diagnosed.
- Inject one known error. Use sanitized logs, metrics, or traces to identify the affected operation, the failing step, and the cause. Verify the required alerts.

<a name="p1-07"></a>

### P1-07 Auditability

- Preserve a record of who changed what and when.
- Sample critical changes and verify that you can reconstruct the actor, time, affected entity, change, and outcome. Check access controls on audit records and masking of sensitive fields.

<a name="p1-08"></a>

### P1-08 Backward Compatibility

- Keep older orders readable after an update.
- Verify the upgrade using synthetic data, settings, and clients from the previous supported version. Check historical snapshots, readability of older data, and existing flows. When both versions run together, test interleaved reads and writes. If a backfill allows concurrent writes, verify synchronization or equivalent safeguards and test updates during the backfill. If the older version can still write, test another write from it after the backfill. Before cutover, verify that all incremental changes have caught up. Prevent missed writes during cutover and read back the last valid value afterward.

<a name="p1-09"></a>

### P1-09 Rollback

- Ensure the system can recover safely when a new version fails.
- Rehearse an interrupted deployment in an isolated environment. Verify rollback when it can be done safely. If a rollback is unsafe or the deployment includes irreversible data changes, verify a forward fix or restoration from backup in advance, including any necessary replay of incremental changes. Verify recovery for irreversible data changes even when the application itself can roll back. For every recovery path, read back writes acknowledged during cutover and check in-flight work, external effects, and service restoration. Measure data loss and recovery time against the agreed recovery point objective (RPO) and recovery time objective (RTO), and verify reconciliation and remediation for any gaps.

<a name="p1-10"></a>

### P1-10 Resource Limits

- Keep AI calls, background jobs, and storage use within limits.
- Use substitutes to simulate high input volume, concurrency, and retries. Verify quotas, usage accounting, what stops when a limit is reached, and how work resumes. Keep the test free of paid calls.

<a name="p2"></a>

## P2 · Architecture quality and long-term maintenance

<a name="p2-01"></a>

### P2-01 Single Source of Truth (SSOT)

- Keep the same pricing rules from being scattered across multiple places.
- Trace where a rule is read and written. Verify that it has one authoritative source and that derived values and caches update or invalidate as specified.

<a name="p2-02"></a>

### P2-02 Separation of Concerns (SoC)

- Keep UI, business logic, and database responsibilities distinct.
- Trace a change through the interface, business rules, and persistence. Verify that you can replace an external dependency without duplicating decision logic.

<a name="p2-03"></a>

### P2-03 Determinism

- Prevent unpredictable results under identical conditions.
- Fix the inputs, state, time, and sources of randomness, then rerun and verify reproducibility. For nondeterministic features, verify the allowed range and the invariants.

<a name="p2-04"></a>

### P2-04 Least Privilege

- Keep routine operations from requiring full administrator privileges.
- Compare the capabilities each role, service, and job needs with the permissions it has. Verify that intended operations succeed and out-of-scope operations are denied.

<a name="p2-05"></a>

### P2-05 Testability

- Make it possible to test without connecting to production.
- Rerun core cases in a clean, isolated environment. Verify that you can control dependencies and clean up data without production credentials or real charges.

<a name="p2-06"></a>

### P2-06 Contract Compatibility

- Prevent API changes from breaking other modules.
- Compare provider and consumer expectations for fields, types, optionality, errors, and event semantics. Run contract tests. For breaking changes, verify version cutover and migration paths.

<a name="p2-07"></a>

### P2-07 Regression Prevention

- Prevent fixes to one feature from breaking another.
- Run regression cases for affected flows and adjacent features. For a bug fix, provide a case that reproduces the original defect and passes after the fix, or equivalent evidence.

<a name="p2-08"></a>

### P2-08 Graceful Degradation

- Prevent a nonessential feature failure from bringing down the whole system.
- Disable an optional capability. Verify that users can tell what is limited, core operations still work, and normal use can resume when the dependency recovers. Verify that the system prevents false success reports and continues enforcing security checks.

<a name="p2-09"></a>

### P2-09 Avoid Overengineering

- Avoid splitting one store's order flow into multiple services for an unconfirmed multi-region requirement, since splitting the flow adds deployment and reconciliation work.
- Compare the requirements, known risks, and actual diff. Use the simplest design that meets the requirements. When adding an abstraction, dependency, setting, or service, explain the concrete shortcomings of simpler options and how the benefits offset the cost of maintenance, recovery, and future changes. If the added complexity serves only a hypothetical need, mark the item Fail, defer the work, and record when to reconsider it. Preserve correctness, security, data integrity, recovery, and required tests when simplifying. If the change adds no complexity, briefly record the diff and your assessment.
- See [how to assess overengineering](design-patterns.en.md#overengineering) and the [worked examples](../examples/overengineering.en.md).

<a name="record"></a>

## Copyable design and acceptance record

Copy the [full acceptance checklist template](../templates/acceptance-checklist.en.md) to record results item by item. Use the short version below for a single decision and its evidence.

Start with the scope and invariants. Record each case or review conclusion separately. You may group IDs that share the same evidence or reason for being Not applicable. If the change adds no complexity, [P2-09](#p2-09) needs only a brief description of the diff and your assessment.

~~~text
Task / version / environment / evidence date
User actions / affected entry points / invariants
Applicable IDs and reasons / not-applicable IDs and supporting facts / unknowns and impact
Design and decision (expand the next three lines if the change adds complexity)
  Simplest viable design / more complex option / concrete shortcomings of the simpler option and trade-offs
  Initial effort / maintenance / external dependencies / failure recovery / reversibility
  Implement now / define the boundary only / defer / conditions for reconsidering

Copy for each entry
ID | case and inputs or review location | expected | actual | persisted result | external call count / actual effect count | status | sanitized evidence link | gaps and impact
Choose one status  Pass / Fail / Unverified / Not applicable

Overall decision and rationale (Pass requires every applicable item to pass)
Remaining risks / owner / mitigation / conditions for follow-up
~~~

<a name="payments"></a>

## Six independent payment acceptance cases

These cases describe what to test. Record Unverified until you have actual product test results. You can also follow the [payment walkthrough](../examples/payment.en.md) step by step. Reset the data for each row and use a local payment substitute with controllable time. Assume that each order buys one item, inventory is sufficient, and each order can be charged in full only once. Post the payment to the ledger and decrement inventory in one local transaction after confirming payment. First configure the follow-up deadline and alert conditions according to the project agreement.

| Case and ID | Independent operation | Expected outcome and evidence to collect |
|---|---|---|
| 1 Resubmission · [P0-01](#p0-01) | Interrupt the response after the substitute charges the order. Resubmit the same order with the same key, then restore queries and replay the notification. | The order starts out pending confirmation. Once the charge is confirmed, exactly one order is completed. There is one external charge, one local ledger posting, and one inventory decrement. Compare the order and substitute records before and after resubmission. Also resubmit the same paid order with a fresh key and verify that it still incurs no additional charge. |
| 2 Valid new order · [P0-01](#p0-01) | Use the same item, quantity, and amount with two valid sets of order identifiers and idempotency keys. | Each order succeeds with one charge, one ledger posting, and one inventory decrement. The case fails if matching content incorrectly blocks the second order. |
| 3 Same-key conflict · [P0-01](#p0-01) | Assume keys are scoped by tenant and operation type. Within the retention period, have one merchant use the same key to pay two independently valid orders with different amounts. Reset to the baseline, then change only the second order to use a fresh key. | The second order must be rejected because the same key was used with different content. The original order stays unchanged, with zero additional charges, ledger postings, and inventory decrements. The control case with the fresh key succeeds. |
| 4 Interrupted dependent writes · [P0-02](#p0-02) | Record an order pending confirmation and let the substitute charge it. Interrupt the flow after writing to the local ledger and before decrementing inventory. Read the data from a separate connection, then restart and resume reconciliation. | Neither local write has committed, and the pending order is still available. The external charge has occurred once. Recovery produces one ledger posting and one inventory decrement, with no additional charge. |
| 5 No notifications · [P1-05](#p1-05) | Let the substitute charge the order while its response is lost. Withhold all notifications and allow only order queries so the system can follow up on its own. | The notification count is zero. Use the query records and elapsed time to verify convergence by the deadline, with one ledger posting, one inventory decrement, and no duplicate charge. |
| 6 Still unknown after the deadline · [P1-05](#p1-05), [P1-06](#p1-06) | Again withhold notifications, and keep returning no result to order queries. Compare the state before, at, and after the deadline. | The system alerts as agreed and routes the operation for manual review, with a traceable owner and original operation. While the outcome is unknown, the system must keep the order pending and avoid reporting success, charging again, posting to the ledger, or decrementing inventory. |

Use sanitized identifiers to correlate each order, merchant, amount, currency, ledger record, inventory record, and the substitute's timeline. Count requests and actual charges separately. Case 1 covers part of the deduplication behavior. Also run cases 4 and 5. Separately verify concurrency, restart, cross-tenant behavior, expiration, and interruption before message acknowledgment wherever applicable. See [message handling and reconciliation](design-patterns.en.md#domain-11).

## Further reading

[Inventory contention walkthrough](../examples/inventory.en.md) · [Code review template](../templates/code-review.en.md) · [Technical references](design-patterns.en.md#references) · [Attribution and license](../README.md#license)
