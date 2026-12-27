# Two Orders Compete for the Last Unit in Stock

[繁體中文](inventory.md)

Use two distinct, valid orders to buy the last unit at the same time and verify concurrency control. Then resubmit with the same order ID to verify duplicate prevention separately. Reset the test data for each case.

## Scenario and minimal design

The synthetic shop `shop-a` has 1 unit of `sku-1`. Both `O-1` and `O-2` already exist and are eligible for submission. Each requests 1 unit. This exercise assumes payment starts after stock is confirmed, and a later workflow handles shipping. This example only runs inventory deduction and order confirmation. Payment and shipping side effects must both be 0.

Complete these steps in one database transaction.

1. Lock the order row using the shop and order IDs and check the operation. If the operation already completed, return its original result and end the flow.
2. Deduct inventory atomically using the shop, product, and available quantity as conditions. Continue only if the conditions match and exactly one row is updated. If there is confirmed insufficient inventory, end the transaction and report that the item is out of stock.
3. Write the order confirmation and inventory deduction record. Report success only after the transaction commits. Enforce uniqueness on the deduction record by shop and order ID, so two independent orders with identical contents can both succeed.

Roll back all changes if the transaction fails. If the database explicitly reports that it aborted the transaction and that the error is retryable, retry the entire transaction up to the configured limit. If the commit outcome is unknown, first check it using the original operation ID.

This design assumes one authoritative inventory source and one database. If measurements show that different products or stores block one another under representative conditions, inspect transaction scope and execution plans first. Consider partitioning, reservation expiry, or compensation and reconciliation only if tuning the single database still falls short of the measured target, or if the workflow must coordinate independent inventory systems.

## Rerun through the normal entry point

Prepare the synthetic shop, stock, and two unconfirmed orders in an isolated test database. Reset the orders, stock, deduction records, and test double counters for every case. Use two test clients with independent connections and a synchronized start, such as a barrier in the test harness, to release them together once both are ready. Capture the timeline for both requests. After they finish, read the data back over a third connection. If the only evidence is overlap in request timing, record the result as Unverified. Keep a separate single-request fault case so rollback can be verified independently of concurrency.

**How to prove the requests actually contend.** In cases 1 and 2, let the first transaction reach the inventory update and pause before committing. Release the second transaction, verify that it tries to access the same inventory, and then let the first transaction finish. Capture evidence from transaction traces, lock waits, or version conflict records. If the design queues requests by product at an earlier step, verify that the second request waits there and reads the new stock after release. In case 3, separately verify that the second request reaches the order deduplication step. Bound test waits and allow a blocked request to finish after the lock is released.

| Case | Action | Expected results and assertions |
| --- | --- | --- |
| 1. Compete for the last unit ([P0-03](../docs/engineering-checklist.en.md#p0-03)) | Submit `O-1` and `O-2` together for 1 unit each, using a different operation ID for each order. | 1 succeeds and 1 returns an explicit out-of-stock response. Either order may win. Stock is 0. There is 1 confirmed order and 1 deduction record, both for the winning order. The out-of-stock order has no deduction record. Payment and shipping side effects are both 0. |
| 2. Related valid case ([P0-03](../docs/engineering-checklist.en.md#p0-03), [P2-07](../docs/engineering-checklist.en.md#p2-07)) | Change only the initial stock to 2. Keep the same two orders, quantities, and synchronized start. | Both orders succeed and stock is 0. There are 2 confirmations and 2 deductions, with one deduction record for each distinct order. The case fails if deduplication by product or order contents incorrectly blocks the second order, or if a lock conflict returns an incorrect out-of-stock response. |
| 3. Resubmit the same order ([P0-01](../docs/engineering-checklist.en.md#p0-01)) | Set stock to 2 and have both clients submit `O-1` with the same operation ID at the same time. Once both requests finish, resubmit once more to verify the result. | Across 3 submit requests there is 1 confirmation and 1 deduction record, and stock is 1. Resubmission returns the same confirmation result. `O-2` remains unconfirmed. |
| 4. Local rollback ([P0-02](../docs/engineering-checklist.en.md#p0-02)) | Set stock to 1. Inject a transaction failure after the conditional inventory deduction for `O-1` succeeds and before writing the confirmation and deduction record. Read the data back over an independent connection. Disable the fault and resubmit with the original operation ID. | After the fault, stock is 1, with 0 confirmations and 0 deduction records. After resubmission, stock is 0, with 1 confirmation and 1 deduction record. Payment and shipping side effects stay at 0 throughout. |

Check the stock balance by subtracting the total quantity deducted in committed records from initial stock ([P0-04](../docs/engineering-checklist.en.md#p0-04)). Any mismatch in quantities, outcomes, or which order owns a record is a failure. Preserve evidence if stock goes negative, an out-of-stock order has a committed deduction, the request cannot be resubmitted after a failure, or the database tables disagree.

## Evidence and coverage gaps

This row shows how to fill out the [acceptance record template](../templates/acceptance-checklist.en.md).

| ID and case | Expected | Actual result and status | Evidence to attach after the run |
| --- | --- | --- | --- |
| P0-03 / Case 1 | 2 order submissions, with 1 success and 1 out-of-stock response. Stock is 0, with 1 deduction record and 0 payment and shipping side effects each. | No execution results yet. Unverified. | A trace showing contention at the shared resource, both responses, and an independent read of stock, orders, and deduction records from the same run. |

These steps have yet to be run against the product database or under peak load. If the product charges before confirming stock, also verify that an out-of-stock order cannot ship. Count charges and voids or refunds separately and follow the order through closure to verify that the net amount collected is 0. Keep a traceable state while compensation is pending. See the [payment example](payment.en.md) for how to test a lost payment response.

[Back to the playbook](../README.md) · [Design patterns](../docs/design-patterns.en.md)
