# The Inventory Overview Is Slow. Should We Add a Shared Cache?

[繁體中文](overengineering.md)

Start by querying the database directly for the inventory overview. Then use a fixed workload to see whether query improvements are enough. A shared cache adds work for invalidation, tenant isolation, and failure recovery. Evaluate it only if measurements identify repeated reads as the bottleneck and you can verify the freshness of the displayed data.

## Synthetic scenario and trade-offs

Two shops each have 10,000 listed products and 1 unlisted product. The overview shows 20 products per page and returns only listed products from the authorized shop. Every new query after a batch update commits must see the updated stock. The exercise targets 50 read requests per second for 60 consecutive seconds, with end-to-end p95 latency at or below 200 milliseconds and 0 unexpected errors. These numbers make repeated runs comparable. Set project thresholds based on actual requirements.

| Option | How to evaluate it here |
| --- | --- |
| Query the database directly | Filter by shop and listing status, use the product ID for stable sorting and pagination, and retrieve only the fields you need. Use the execution plan to decide whether a database index should support the filters and sort order. If the query meets the targets, maintenance stays within the existing service and database. |
| Add a shared cache | First estimate the cost of introducing and maintaining it. Include how keys are scoped by tenant and filter, when invalidation happens after updates, how cold starts behave, and how the system falls back after failure. The additional service adds a failure path. Compare approaches only after identifying a specific limitation of the direct query and establishing that the proposed approach can preserve authorization and read-after-write visibility. |

Keep authorization and page-size limits at the query entry point, maintain a single source of truth, and retain transactions for batch updates. If you add an index, compare its write cost too. Passing the load test demonstrates capacity. Verify data isolation and correctness separately.

## Fixed data and repeatable procedure

1. In an isolated database, create 10,000 listed products each for `shop-a` and `shop-b`. Both shops use `S00001` through `S10000`. Set the stock for every product to 10 in `shop-a` and 30 in `shop-b`. Add 1 unlisted product, `S00000`, to each shop. It sorts first by ascending product ID. Give each shop an account that can query only its own overview.
2. Run the current and proposed versions one at a time. Reset the data for every run. Use the same database version, dataset size, resource limits, request sequence, and warm-up steps. Save the query execution plans, actual diff, and dependency list in the acceptance record before running the load.
3. For 60 seconds, send 50 reads per second through the actual overview entry point, with 25 per shop each second. Cycle through pages 1 through 50 in a fixed order, record latency and errors for the full window, and wait for all requests to finish. Verify that all 3,000 requests each return 20 listed products from the correct shop. Independently verify the expected product ID range for each page and check that every page excludes `S00000`. Require p95 ≤ 200 milliseconds and 0 unexpected errors. Measure latency from when the client sends the request until it receives the full response, and count timeouts as errors. Run the proposed version three times. If any run exceeds a threshold, record performance acceptance as Fail.
4. After a load test run, reset the data before running the functional cases below. Record the ordering of queries and commits so it can be verified.

| Case | Action | Expected results and failure criteria |
| --- | --- | --- |
| Authorization and a related valid case ([P0-06](../docs/engineering-checklist.en.md#p0-06)) | Use shop A's account to read its first page, which includes `S00001`, and request the same page from shop B. Switch only the account to shop B's and request that same shop B page again. | Shop A receives 20 products from its own shop, with stock of 10 for `S00001`. The cross-shop request is denied and returns 0 products. Shop B's valid request succeeds and returns 20 products, with stock of 30 for `S00001`. Cross-shop data leaks, false denials due to shared product IDs, or values mixed between shops all fail the case. |
| Read after update ([P2-01](../docs/engineering-checklist.en.md#p2-01), [P2-07](../docs/engineering-checklist.en.md#p2-07)) | Read the first page once for each shop. Change the stock of shop A's `S00001` from 10 to 9. After receiving commit confirmation, read the same page once for each shop again. | The database updates exactly 1 row, for shop A. The new read for shop A returns 9, and shop B still returns 30. Any stale value or change to the other shop fails the case. |
| Query boundary ([P0-09](../docs/engineering-checklist.en.md#p0-09)) | The maximum page size is 20. Read the first and second pages with `pageSize=20`, then make another first-page request changing only the parameter to `pageSize=21`. | The first page contains `S00001` through `S00020`, and the second contains `S00021` through `S00040`. Together they contain 40 distinct products, excluding `S00000`. The oversized request receives an explicit input error and returns 0 products. Rejecting the valid maximum page size, repeating a product across pages, or returning data for the oversized request all fail the case. |

## When to reconsider and what evidence to collect

If the direct query meets the thresholds under representative load, keep it. If it still exceeds the thresholds, use execution plans and traces to locate the slowdown and verify that repeated reads for the same tenant and filter are the main cost. If the findings warrant evaluating a shared cache, compare the gains under the same workload and the costs of maintenance and fallback. Interrupt invalidation after an update commits and rerun the read-after-write and cross-shop cases, then simulate disabling and restoring the cache. A stale read, values mixed between shops, or resource exhaustion on the direct query path with the cache disabled means the proposed approach fails the exercise requirements.

**Race condition during cache population.** If the proposal uses caching, reset the data and clear the cache. Let an earlier query for shop A read 10, then pause it before it writes to the cache. Commit the stock update to 9, wait for invalidation to complete, and resume the earlier query. A new read for shop A through the normal entry point must now return 9, and shop B must still return 30. Compare the timeline of the commit, invalidation, cache population, and new reads. If the earlier query arrives late and writes 10 back into the cache, record Fail even if the sequential tests pass.

This row shows how to fill out the [acceptance record template](../templates/acceptance-checklist.en.md). Base the design review on the actual diff and dependencies.

| ID | Expected | Actual result and status | Evidence to attach after the run |
| --- | --- | --- | --- |
| [P2-09](../docs/engineering-checklist.en.md#p2-09) | The direct query meets the thresholds in 3 runs of 3,000 reads each, and the read-after-write and cross-shop assertions hold. The diff preserves existing query boundaries. Any new index must have a documented benefit and write cost. | No proposed diff or execution results yet. Unverified. | The actual diff and dependency list, execution plans for both versions, latency distributions and error counts for each run, and persisted update readback and responses for both shops. |

The exercise provides no product traffic sample, actual performance measurements, or cost figures for index writes. If the workload and page access distribution differ, update the test inputs and thresholds first and use the results to make the trade-off.

[Back to the playbook](../README.md) · [Design patterns](../docs/design-patterns.en.md)
