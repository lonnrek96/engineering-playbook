# The Payment Went Through but the Response Was Lost

[繁體中文](payment.md)

Treat a payment timeout as Pending confirmation. Look up the payment using the original operation ID, then update the order, post the ledger entry, and deduct stock only after confirming that the payment was collected. A charge completed by the payment provider survives a local transaction rollback.

## Synthetic scenario and test setup

- Merchant `shop-a` has 10 units of `sku-1`. Each order buys 1 unit and accepts only one payment for the full amount. Orders `A-01` and `A-02` each owe TWD 120. Order `A-03` is for the same item at a discounted price of TWD 90. Use the amount from the order record.
- In an isolated environment, use a controllable clock and a local payment provider test double. The double must be able to drop the response after charging, control the results of payment lookups, and suppress or replay notifications. Log charge calls, actual charges, payment lookup calls, and notification deliveries separately. Preserve the database and the test double's records across application restarts.
- Start every case with the same initial stock, an empty ledger, unpaid orders, and the clock and test double counters reset to zero. Submit the order ID and idempotency key through the payment entry point. Observe the response through the status entry point, then read the order, ledger, and stock back over an independent database connection.
- Use the commit time of the local payment intent as second 0 and persist that timestamp and the operation ID. After restart, resume the schedule from the pending record and keep the original deadline. If the result remains unknown, look it up at seconds 5, 15, and 25. If it remains unconfirmed at second 30, raise an alert and hand it off for manual review. Pause automatic charging and retain the original operation ID and processing records. These timings are specifications for the exercise.

## Set the transaction boundaries

First persist a local payment intent and a stable operation ID. Use a transaction and a uniqueness constraint to ensure an order has only one collection operation in progress. Scope idempotency keys by merchant and operation type. All operations in this example occur within the keys' validity period. Return a conflict when the same key is used with different input. Only the caller that acquires the right to execute the operation calls the test double. Retries return the existing state. Even if a retry uses a different key, check the original order and payment intent to determine whether the payment already went through or is pending confirmation.

Verify the merchant, order, operation ID, amount, and currency in the lookup response or verified notification. Use a single local transaction to conditionally update the original operation while it is still pending confirmation. Only the transaction that successfully transitions the order to Paid can post to the ledger and deduct stock. On replay, return the existing result. This exercise assumes there is enough stock. See the [inventory example](inventory.en.md) for contention over the last unit.

For a single payment provider, use one integration boundary to translate fields and states, together with a persisted payment intent and scheduled lookups. Once the second provider's contract and the requirements for switching are known, evaluate a shared interface and account for differences in provider states and retry behavior.

## Six independent cases

| Case | Action | Expected readback and side effects |
| --- | --- | --- |
| 1. Resubmission ([P0-01](../docs/engineering-checklist.en.md#p0-01)) | Pay for `A-01` with `k-1`. Have the test double drop the response after charging and initially withhold the lookup result. Resubmit with the same key, restore lookup results, advance the clock so the scheduled lookup completes, then replay the verified notification twice. Finally, try to pay for the same order with a new key. | Before confirmation, the payment is Pending confirmation, with 0 ledger entries and stock of 10. After confirmation, `A-01` is Paid. There is 1 charge call and 1 actual charge for TWD 120, with 1 ledger entry and stock of 9. The counts stay the same after the notification replays and the resubmission with a new key. |
| 2. Valid new order ([P0-01](../docs/engineering-checklist.en.md#p0-01)) | Pay for `A-01` with `k-1` and `A-02` with `k-2`. Both orders buy the same product and have the same amount. | Both orders are individually Paid. There are 2 charge calls and 2 actual charges, with 2 ledger entries totaling TWD 240 and stock of 8. The case fails if the second order is incorrectly treated as a duplicate based on product or amount. |
| 3. Conflict on the same key ([P0-01](../docs/engineering-checklist.en.md#p0-01)) | Within the validity period, pay for `A-01` with `k-1`, then pay for `A-03` with that same key. Reset and repeat, changing only the second request to use `k-2`. | When the key is reused, the second request returns an explicit conflict and `A-03` stays unpaid. There are 0 additional charge calls, actual charges, ledger entries, or stock deductions. The original order remains at TWD 120, and stock is 9. With a new key, both payments succeed. There are 2 charge calls and 2 actual charges, with 2 ledger entries totaling TWD 210 and stock of 8. |
| 4. Local transaction interruption ([P0-02](../docs/engineering-checklist.en.md#p0-02)) | Start after the payment intent for `A-01` is committed and the test double has charged. Interrupt the process after the local ledger write and before deducting stock. Read back over an independent connection before restarting the application and restoring lookup results. | After the interruption, the intent remains Pending confirmation, with 0 ledger entries and stock of 10. The test double has made 1 actual charge. After recovery, `A-01` is Paid, with 1 ledger entry and stock of 9. Charge calls and actual charges still total 1 each. |
| 5. No notifications throughout ([P1-05](../docs/engineering-checklist.en.md#p1-05)) | Drop the response after charging `A-01` and suppress notification deliveries throughout. Return Unknown at second 5 and confirm collection at second 15. Let the scheduler run on its own. | There are 0 notification deliveries and 2 lookups. The pending state resolves when the lookup at 15 seconds completes. There is 1 charge call, 1 actual charge, 1 ledger entry, and stock of 9. At second 30 there is still no overdue alert. |
| 6. Still unknown after the deadline ([P1-05](../docs/engineering-checklist.en.md#p1-05), [P1-06](../docs/engineering-checklist.en.md#p1-06)) | Drop the response and suppress notifications as in case 5, with lookups returning Unknown throughout. Read the state at seconds 29, 30, and 31. | There are 3 total lookups and 0 notifications. At second 29 the payment is Pending confirmation. At second 30 it moves to Pending manual review and raises 1 alert. At second 31 it is still pending review, and the alert includes an owner and the original operation ID. The test double has made 1 actual charge, but the application has no evidence to confirm it. Charge calls still total 1, with 0 ledger entries and stock of 10. |

A case fails if any response, persisted result, side effect count, or deadline differs from the expected result. Keep the record of zero deliveries for case 5 and the alert and handoff details for case 6. The records show whether scheduled lookups resolved the pending state or the deadline passed with the case still awaiting review.

### Control for case 4 — Interruption before the provider call

Use `A-01` again and move the interruption to after the worker claims the payment intent and before the charge request is sent. Independently verify that the payment intent was committed and that the test double recorded 0 charge calls and 0 actual charges. Restart at second 2, keep the lookup result Unknown, and let the original schedule perform lookups at seconds 5, 15, and 25. At second 30 the payment should move to Pending manual review, with 1 alert. Charge calls and actual charges should each remain at 0, with 0 ledger entries and stock of 10. The case fails if the schedule never starts because the first response never arrived.

Use the test double as evidence of the zero counts. Local application state usually cannot distinguish an unsent call from a successful call whose response was lost. Consider resuming with the original operation ID only if you can prove that the previous attempt never executed and the old worker can no longer send it, or if the provider contract still guarantees a safe retry of the same operation. Test separately that resuming collects payment, posts to the ledger, and deducts stock exactly once each.

## Evidence and scope

Use the [acceptance record template](../templates/acceptance-checklist.en.md) to document the tested version, environment, and sanitized evidence. This row shows how to record case 5.

| ID and case | Expected | Actual result and status | Evidence to attach after the run |
| --- | --- | --- | --- |
| P1-05 / Case 5 | Resolves at second 15, with stock of 9, 1 ledger entry totaling TWD 120, 1 charge call, 1 actual charge, and 0 notifications. | No execution results yet. Unverified. | Test double call and delivery records, the scheduler timeline, the order state, and the ledger and stock read back over an independent connection. |

The results for all six cases are expected values. Coverage still needs to include concurrent retries, the same key across merchants, validity periods for provider and local keys, the latest possible delayed replay, out-of-order notifications, and, where message acknowledgment is used, an interruption between commit and ACK. Test these paths against the actual system. Once the deduplication guarantee expires, check using the original operation or move the payment to pending review, and verify that a separate new order can still be paid. Verify the actual payment provider contract and the production integration separately.

[Back to the playbook](../README.md) · [Design patterns](../docs/design-patterns.en.md)
