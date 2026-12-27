# Design Patterns and Trade-offs Across 16 Engineering Domains

[Back to the playbook](../README.md) · [29 acceptance checks](engineering-checklist.en.md) · [Overengineering](#overengineering) · [12 additional concepts](#risks) · [Six types of work](#tasks) · [Team adoption](#adoption) · [繁體中文](design-patterns.md)

When is a database uniqueness constraint enough to prevent duplicate orders? When do you also need cross-service reconciliation? Identify where the failure can occur, then assess what an additional layer would solve.

When you adopt the checklist, assess [P2-09 Avoid overengineering](engineering-checklist.en.md#p2-09). Choose the patterns and techniques here to suit the situation. Practice weighing the trade-offs with the [inventory overview and shared cache example](../examples/overengineering.en.md).

<a name="index"></a>

## Domain Index

[01 Software design principles](#domain-01) · [02 All GoF design patterns](#domain-02) · [03 System architecture](#domain-03) · [04 Frontend engineering](#domain-04)

[05 UI and UX engineering](#domain-05) · [06 Web engineering](#domain-06) · [07 Backend engineering](#domain-07) · [08 API engineering](#domain-08)

[09 Database engineering](#domain-09) · [10 Information security and privacy](#domain-10) · [11 Distributed systems and reliability](#domain-11) · [12 Test engineering](#domain-12)

[13 DevOps and deployment](#domain-13) · [14 Observability and operations](#domain-14) · [15 AI engineering](#domain-15) · [16 Technical governance](#domain-16)

<a name="overengineering"></a>

## How to Recognize Overengineering

**[P2-09](engineering-checklist.en.md#p2-09) review example.** For a single store, keep orders in one database if transactions, conditional stock decrements, and uniqueness constraints preserve inventory and prevent duplicates. If writes across services become a confirmed requirement, evaluate the cost of compensation and reconciliation. An existing external payment integration already requires handling unknown payment outcomes.

**Overengineering** means adding abstractions, dependencies, configuration, services, or operational work for unproven needs when the added burden outweighs the benefits you can show. Assess the full lifecycle. Ten lines of code can be expensive if they add a service someone must operate. Additional transaction safeguards and restore tests may reduce recovery work later.

| What you observe | What to do first | When another layer pays off |
|---|---|---|
| The POS serves one store and future traffic is a concern | Use a modular monolith, database transactions, and conditional stock decrements. Test two orders competing for the last item. | Measure lock waits, throughput, or deployments getting in each other's way, and confirm that splitting the system would help. |
| There is one payment provider | Translate provider fields and statuses at a single boundary. Keep payment lookups, deduplication, and reconciliation. | Add Strategy and a factory once a second provider's contract is confirmed or the same switching logic is already scattered across the codebase. |
| An AI service sometimes times out | Set a deadline and budget, account for unknown outcomes, and look up the result first where possible. | Add fallback once measurements show inadequate availability and the alternate model passes quality, data policy, and cost reviews. |
| A form is used on one page | Let the component own the draft and the server store the official record. | Add state management and conflict resolution when sharing across pages, offline editing, or concurrent editing becomes a clear requirement. |
| A list is sometimes slow | Measure the query plan, transfer size, and render time. Fix the query or pagination first. | Add a shared cache once repeated reads are a confirmed bottleneck and you can specify invalidation and acceptable staleness. |
| An order triggers a notification | If the notification can be resent, start by recording the outcome and reason for failure. | If delivery cannot be lost, reliably record pending sends from the first release, for example with an Outbox in the same transaction. Verify delivery and redelivery. Let volume determine whether to add a separate messaging service. |
| Two screens look alike | Share stable fields and formats. Let distinct business workflows evolve independently. | Extract a shared component when repeated changes must stay in sync and the same owner controls the rules. |
| Engineering rules keep growing | Keep decision criteria and links at the main entry point. Organize examples by task. | Add automated blocking checks after repeated omissions and once the check reliably distinguishes passing and failing cases. |

**Evaluation order**

1. Record today's confirmed requirements, the cost of failure, constraints, and observed evidence. List possible future needs separately.
2. Propose the smallest design that meets the requirements. List the tests, data constraints, and recovery paths it must keep.
3. Compare the upfront effort, monthly maintenance, vendor dependencies, incident handling, cost of switching back, and features displaced by the added layer. Record the price as unknown if you have no quote.
4. Identify which decisions are easy or hard to reverse. Decide early on data identifiers, tenant ownership, currencies, and historical snapshots. Give replaceable tools a clear boundary.
5. Record what to do now, what to leave room for, and what to do later. Specify observable conditions for reassessment. Consider removing an abstraction if all requirements, tests, and risk controls still hold without it.
6. Add new failure modes to acceptance testing. Check invalidation for a cache, redelivery, backlog, and recovery for a queue, and communication failures and compatibility for a service.

> [!WARNING]
> **Avoid underengineering.** Keep known requirements for authorization, tenant isolation, input validation, monetary precision, transactions, deduplication, data restoration, and necessary regression tests when applying KISS and YAGNI. Apply DRY first to duplicated business knowledge. Similar-looking code can change for different reasons. Use judgment when considering file counts, line counts, or the number of repetitions.

<a name="domains"></a>

## 16 Engineering Domains

Use this catalog to evaluate designs. Start with the feature you are working on and search for terms such as “inventory,” “cache,” “form,” or “redelivery.” Turn the relevant questions and examples into project acceptance criteria.

<a name="domain-01"></a>

### 01 Software Design Principles

| Principle | Review question |
|---|---|
| SOLID · Single Responsibility Principle (SRP) | Can pricing and email delivery change independently for different reasons? |
| Open–Closed Principle (OCP) | Can you add a discount of a known type using the checkout flow you have already verified? |
| Liskov Substitution Principle (LSP) | Do the promised inputs, results, and failure semantics still hold when you swap implementations? |
| Interface Segregation Principle (ISP) | Why would a read-only client need a refund interface? |
| Dependency Inversion Principle (DIP) | Do pricing rules depend directly on vendor SDK types? |
| DRY, SSOT | Who owns each piece of knowledge? How do derived values stay in sync? |
| KISS, YAGNI | Which confirmed requirement would fail if you removed this layer today? |
| Separation of Concerns (SoC), high cohesion, low coupling | Where do changes to one business rule belong? How many unrelated modules do they affect? |
| Composition over Inheritance | Does sharing a few methods justify an inheritance chain that is difficult to change? |
| Law of Demeter, Encapsulation | Can outside code bypass domain operations and directly modify deeply nested state? |
| Immutability, Explicit Dependencies | Who can change shared data? Can you replace the clock, random source, and external services? |
| Fail Fast, Defensive Programming | Can invalid required configuration surface an error before side effects begin? |
| Principle of Least Astonishment | Do operation names and return values match user expectations? |
| Design by Contract | Can you independently verify preconditions, guarantees on success, state after failure, and invariants? |

<a name="domain-02"></a>

### 02 All GoF Design Patterns

Identify what changes frequently before choosing a pattern. Use a function if it expresses the requirement on its own.

| Category | Pattern | Use cases and trade-offs |
|---|---|---|
| Creational | Singleton | Share one instance within a process. Shared mutable state makes isolated tests harder. Uniqueness is scoped to the process. |
| Creational | Factory Method | Let the implementation choose which object to create. A single fixed type can be instantiated directly. |
| Creational | Abstract Factory | Switch between families of objects that must work together, such as one provider's payment lookup and refund operations. |
| Creational | Builder | Construct a complex task in steps and validate the combination before finishing. |
| Creational | Prototype | Create an object by copying an existing one. Explicitly copy any mutable child objects that need isolation, then verify the original stays intact after editing the copy. Deep copying depends on the implementation. |
| Structural | Adapter | Translate payment or AI provider contracts into internal semantics and preserve differences that have no mapping. |
| Structural | Bridge | Let two dimensions evolve independently, such as report types and rendering engines. |
| Structural | Composite | Apply the same operation to groups and individual items, for example in a category tree. Check for cycles and depth limits. |
| Structural | Decorator | Layer behaviors such as tracing and quotas. Verify wrapper order. |
| Structural | Facade | Provide a clear entry point to a complex subsystem. Keep business responsibilities distributed among the appropriate classes. |
| Structural | Flyweight | Share immutable parts across many objects. Measure memory first. |
| Structural | Proxy | Manage access, lazy loading, or remote calls. Make latency and failure explicit. |
| Behavioral | Strategy | Switch calculation rules by membership or currency under a fixed input and output contract. |
| Behavioral | Observer | Notify subscribers of state changes. Add persistence when delivery must be guaranteed. |
| Behavioral | Command | Encapsulate operations for scheduling and recording. Business semantics determine whether undo is possible. |
| Behavioral | State | Allow different operations in different states. Start with a transition table for a simple workflow. |
| Behavioral | Chain of Responsibility | Process requests in order. Specify when to reject, stop, or pass the request along. |
| Behavioral | Mediator | Coordinate components that affect one another. Limit the mediator's responsibilities. |
| Behavioral | Memento | Save editor state for restoration. Define capacity and retention for sensitive data. |
| Behavioral | Template Method | Fix the import steps and allow overrides at designated stages. Function composition can handle small variations. |
| Behavioral | Iterator | Hide traversal details. Specify what happens when data changes during pagination. |
| Behavioral | Visitor | Use when the data structure is stable and operations are added frequently. Adding node types becomes more expensive. |
| Behavioral | Interpreter | Restrict available operations when rules genuinely need a syntax. Start with a data table for simple conditions. |

<a name="domain-03"></a>

### 03 System Architecture

- **Layered Architecture, Modular Monolith.** Start with modules for orders, members, and payments. Separate interfaces, business logic, and data access. A single deployment simplifies recovery. Control direct writes across modules.
- **Clean Architecture, Hexagonal Architecture, Ports and Adapters.** The core defines the behavior it needs. Adapters implement it for external databases, payment providers, and notifications. Use dependency injection to supply test doubles. These concepts overlap and can share a directory structure.
- **Domain-Driven Design, Anti-Corruption Layer.** Agree on terminology and ownership boundaries. A provider's “completed” payment and a kitchen's “served” order represent distinct states. Translate external states at the boundary.
- **Repository, Unit of Work.** Use these patterns to centralize queries or coordinate writes as needed. If the existing data layer already supports transactions, use that capability directly.
- **Microservices, Event-Driven Architecture.** Adopt them when evidence shows a need for independent scaling, fault isolation, or teams releasing independently. Define how to handle lost events, redelivery, versioning, and monitoring ownership first.
- **CQRS, Event Sourcing.** Separate read and write models when their workloads differ significantly. Consider event sourcing when you need to rebuild state from events. You can adopt either independently. Estimate the cost of replaying and upgrading historical events.
- **API Gateway, BFF.** Centralize routing and traffic policy at a shared entry point. Consider a backend dedicated to a client when clients have substantially different aggregation needs. Services retain responsibility for business authorization.
- **Pipeline.** Split video processing into decoding, editing, exporting, and verification. Define each step's inputs, outputs, rerun conditions, and error path.

**Review question.** Which code, data, and deployment units must change together when you replace a provider, rerun a job, or remove a nonessential dependency?

<a name="domain-04"></a>

### 04 Frontend Engineering

| Topic | Design and verification |
|---|---|
| Component Composition, State Ownership | Define component inputs, events, and state ownership. Verify that a draft stays with its item when switching records. |
| Unidirectional Data Flow, Derived State | Update in one direction and derive totals from line items. Check that totals stay consistent after changing quantities, deleting rows, and switching discounts. |
| Server State Separation, Cache Invalidation | Separate remote data, drafts, and UI state. Recheck the cache after switching accounts or tenants and after writes. |
| Race Condition, Request Cancellation | Request A and then B in quick succession. Deliberately return A late and verify that the UI shows only B. After cancelling a UI request, confirm the outcome of any transaction already submitted. |
| Optimistic Update | Simulate a server rejection while a later edit is present. Revert the failed change and preserve the newer input. |
| Error Boundary, Memory Leak Prevention | Provide a recovery path for local errors. Repeatedly enter and leave the page and verify that listeners, timers, subscriptions, and requests are cleaned up. |
| Debounce, Throttle | Wait for a pause in typing before searching and limit how often high-frequency scroll handling runs. Preserve the final valid action. |
| Form Validation, Persistence, Unsaved Changes | Keep fields that are safe to save, flag errors, warn on exit, restore drafts, and clear them after success. Set separate limits for sensitive fields. |
| Hydration Consistency | Check that dates, locale, data, and sign-in state agree on the initial server and browser renders. Prevent flashes of incorrect information. |
| Lazy Loading, Code Splitting, Virtualization | Measure initial download size, interaction cost, and long-list rendering cost. Defer nonessential resources and verify keyboard focus and search still work. |

**15 UI states.** For each one, decide when it can occur, what the user can do, whether data is retained, and how to return to a usable state.

| Stage | States and conditions |
|---|---|
| Entry | Initial, Loading, and Empty after a successful load with no records. Show a load failure explicitly. |
| Action | Disabled with a reason, Submitting with duplicate prevention, and Success once confirmed. |
| Incomplete results | Error, Partial Success with details of what succeeded and failed, and Stale with a timestamp. |
| Connection | Offline and Timeout. Mark submitted operations as pending confirmation so users are guided away from resubmitting them. |
| Identity | Unauthorized means valid authentication credentials are missing. Forbidden means the server understood the request and refuses it. Check trusted session data separately to determine sign-in status, since HTTP 403 alone is inconclusive. |
| Recovery | Retry when safe, and Recovery with a comparison of server state and the draft after restoring access. |

<a name="domain-05"></a>

### 05 UI and UX Engineering

- Define design tokens for typography, spacing, color, border radius, and component states. Keep wording, placement, keyboard behavior, and outcomes consistent for the same action.
- Test phones, tablets, desktops, narrow windows, zoom, and long text. Check whether the onscreen keyboard obscures primary buttons, whether tables scroll horizontally, and where focus lands after a dialog closes.
- Complete the main workflow with the keyboard. Check visible focus, reading order, semantic labels, contrast, screen reader announcements, and error messages that work without color cues.
- Show progress and a clear outcome after submission. Offer undo for reversible actions where appropriate. For high-impact actions, show the target, quantity, and consequences before asking for confirmation. On failure, preserve safe inputs and identify the affected fields.
- Test autofill, paste, IME composition, back navigation, refresh, deep links, tab switching, reduced motion, and interrupted animations. Verify that users can complete core tasks without a mouse.

<a name="domain-06"></a>

### 06 Web Engineering

| Topic | Evidence to retain |
|---|---|
| Compatibility | List browsers, versions, and devices for the actual audience. Record real and simulated tests separately for Chrome, Safari, and Firefox. |
| Performance | Measure largest contentful paint (LCP), interaction to next paint (INP), and cumulative layout shift (CLS) separately. Record device, network, cache state, and measurement method. If you adopt the [Core Web Vitals targets](https://web.dev/articles/vitals), use the 75th percentile of real-user measurements separately for mobile and desktop. The targets are LCP ≤ 2.5 seconds, INP ≤ 200 milliseconds, and CLS ≤ 0.1. Record one-off lab measurements separately. |
| Images and fonts | Check appropriate sizing, formats, compression, reserved space, and font fallbacks. Load critical above-the-fold images promptly. |
| SEO and public access | Check titles, descriptions, canonical URLs, sitemaps, indexing settings, structured data, and HTTP status codes on public pages. Enforce access controls on private pages. |
| Internationalization | Check languages and fallbacks, currencies, time zones, day boundaries, date formats, long strings, and wrapping. |
| Connectivity and caching | Test slow networks, disconnection, reconnection, deployment while an old page is open, asset updates, and sign-in state changes. |

<a name="domain-07"></a>

### 07 Backend Engineering

- **Business invariants and transaction boundaries.** State what must always hold. For example, in the same currency, total refunds must stay within the original transaction's refundable amount under the specification. Each request must fit within the remaining refundable amount. Deduct both completed refunds and amounts reserved for pending refunds to prevent double reservation. Recalculate using trusted data and enforce the rules through state transitions and database constraints. Test resubmission, distinct concurrent requests, and mid-operation failures.
- **Exception safety and error classification.** Distinguish invalid input, lack of permission, version conflicts, transient errors, permanent failures, and unknown outcomes. Keep internal data out of error responses. Release locks, connections, and files after exceptions.
- **Capacity and failures.** Set timeouts on dependencies and bound retries by an overall deadline. Evaluate rate limiting, backpressure, circuit breakers, and bulkheads. Simulate one slow service and verify that core operations still complete.
- **Background jobs and graceful shutdown.** Stop taking new work, finish or hand off in-flight work, and handle expired leases, cancellations, failed-job queues, compensation, and reconciliation. Verify that an old worker finishing late cannot overwrite newer state.

<a name="domain-08"></a>

### 08 API Engineering

- **API Contract, Schema Validation, HTTP Semantics.** Specify methods, status codes, field types, required fields, the difference between missing values and null, and units for time and money. Standardize error codes, retryability, and request IDs.
- **Pagination, Stable Sorting, Filtering.** Limit page size and filter scope. Include a unique tiebreaker in the sort order. Test pagination after inserts and deletes and document whether the API gives a consistent snapshot.
- **Idempotency Key, Conditional Requests.** Reuse the identifier when resubmitting the same operation. Define the key's tenant and operation scope and its validity period. Within the same scope, return a conflict for the same key with different content. For tenant-scoped keys, verify that two merchants can each succeed using the same key and cannot retrieve each other's results. Use a version precondition when updating existing data to prevent stale overwrites.
- **Deduplication windows ([P0-01](engineering-checklist.en.md#p0-01)).** Record local, provider, and queue windows separately. For example, a key may be retained for only 24 hours while a queue can still redeliver in hour 25. Test just before expiration, at expiration, after cleanup, and at the latest possible replay time. After key expiry, verify old requests using the original order and operation identifiers. For one charge per order, verify that a paid order is never charged again even if resubmitted with a new key. Leave uncertain outcomes pending verification and continue to accept independent new orders. The 24-hour window is an example. Use the actual contract for each system.
- **Webhook Verification, Ordering.** Verify sources and events under the provider contract and persist which events you accepted. Test valid replay, reversed order, interrupted processing, and follow-up lookups for missing events.
- **Versioning, Backward Compatibility, Deprecation, Contract Testing.** List consumers, support windows, and retirement conditions. Verify old clients against the new service and new clients against the service during the transition.

<a name="domain-09"></a>

### 09 Database Engineering

| Topic | Design and verification |
|---|---|
| ACID | Verify atomicity, consistency, isolation, and durability individually. Read back committed data after restart and explicitly define the business conditions each transaction must preserve. |
| Normalization, Data Ownership | Normalize to reduce update anomalies and specify which modules own writes. For denormalized data, define synchronization, repair, and the authoritative source. |
| Referential Integrity | Test one case that each foreign key, unique constraint, check constraint, and not-null constraint should reject. Scope tenant-specific uniqueness and relationships to match the actual rules. |
| Types and history | Use appropriate exact numeric types or minor currency units. Save currency, time zone, and historical snapshots of products, tax rates, and discounts. Verify that today's price changes leave old orders intact. |
| Isolation and concurrency | Choose transaction isolation based on business needs. Interleave two transactions to check dirty reads, nonrepeatable reads, phantom reads, lost updates, and write skew. Judge by the database's actual behavior. |
| Locks and conflicts | Check versions with optimistic locking and acquire row locks as needed with pessimistic locking. Use a consistent lock order and verify that a deadlock leads to a safe retry of the whole transaction or a clear failure. |
| Indexes and queries | At representative data volumes, check query plans, composite index order, N+1 queries, cursor pagination, batch processing, and write cost. |
| Connection Pooling | Measure pool wait time, peak concurrency, and connection release. Verify that reused connections carry no session state from the previous tenant. |
| Schema Migration | Upgrade from the previous supported version. With expand-and-contract, add a compatible structure first, protect all writes during the transition, then backfill in batches and verify subsequent changes. After cutover, wait until old readers and writers are retired and confirm rollback no longer needs the old structure before removing it. |
| Archiving and retention | Define data retention, archiving, deletion, backup retention, and tenant isolation. Verify that you can still retrieve old data as required by law or the product. |
| Backup, Restore, PITR | Restore in an isolated environment. Check the target point in time, row counts, relationships, key monetary amounts, and usability after sign-in. Record elapsed time and data gaps. |

**Online backfill ([P1-08](engineering-checklist.en.md#p1-08), [P1-09](engineering-checklist.en.md#p1-09)).** Define the authoritative column and synchronization direction first. Options include a compatible write layer, database triggers, or catch-up from captured changes. If old code still writes only the old column, dual writes from the new code miss those updates. If the system can pause writes, you can verify the pause and resumption as an alternative to dual writes.

1. Have the backfill read 10. Then have the old version write 11 before that backfill write runs. Verify that the stale batch cannot overwrite 11 and that restarting after an interruption produces a consistent result.
2. Separately, use the old version to change a row already backfilled with 10 to 11. Before cutting over, verify that incremental changes have caught up. At read cutover, keep synchronization in place or block old writes. Verify that the new version reads 11. Keep the values and versions from both sides.
3. If rollback is supported, have the new version write 12, roll back, and read 12 from the old version. If rollback is unsafe, verify the [recovery paths](#domain-13) below.

**Concurrency example.** Two distinct orders each request one unit, with only one unit in stock. Use a synchronized start for the two independent requests. Exactly one order should succeed, the other should receive a clear out-of-stock result, and stock should be zero. The failed order must stay unshipped and its net payment must be zero at closure. Record charges and refunds separately. A charge followed by a refund must follow the agreement. If charged, track the void or refund to completion and keep the order open while compensation is pending. Resubmitting one order identifier tests deduplication. Use distinct orders to prove this inventory scenario.

<a name="domain-10"></a>

### 10 Information Security and Privacy

Use [OWASP ASVS](https://asvs.owasp.org/) as a reference for choosing controls based on data sensitivity, user privileges, and system boundaries. Record the version reviewed, owner, and evidence. Certification requires more than consulting a checklist.

| Scope | Design and defensive verification |
|---|---|
| Authentication, Session Management | Cover authentication, expiry, logout, revocation, and reauthentication when required. Verify the lifecycle with test identities you control. |
| Authorization, RBAC, ABAC | List roles, resources, actions, and contexts. Check frontend visibility and backend authorization separately. [Deny unauthorized actions by default](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html). |
| Least Privilege, Tenant Isolation | Scope privileges separately for services, users, and background jobs. Maintain tenant boundaries across queries, exports, files, caches, and logs. |
| Credential and Secrets Management | Manage secrets in designated storage and plan rotation and revocation. Keep secrets out of frontend bundles, errors, examples, and test evidence. |
| Encryption at Rest and in Transit | Verify storage, backups, transport, and key access policies based on data classification. Use mature components and platform mechanisms. |
| Input and output | Validate schemas at trust boundaries, parameterize database operations, and encode output for its context. Verify invalid inputs cause no writes. |
| Browser security | Configure security headers, CSP, CORS, and CSRF protection based on actual origins and authentication mechanisms. Enforce application authorization independently of cross-origin policy. |
| File uploads | Limit types, sizes, and processing resources. Isolate storage, access, and previews. Verify cleanup after failure and download permissions. |
| Rate Limiting, Secure Defaults, Fail Closed | Limit resource use. Stop protected operations when required configuration is missing and provide a traceable error. |
| Dependencies and supply chain | Record package sources, pinned versions, update owners, build artifact provenance, and rollback plans. |
| Audit Logging, Privacy by Design | Collect only necessary data and define its purpose, retention period, access, and deletion procedures. Make actions traceable, remove sensitive data from logs, and restrict access. |

<a name="domain-11"></a>

### 11 Distributed Systems and Reliability

| Problem | Patterns and trade-offs | Acceptance scenario |
|---|---|---|
| A notification is lost after a successful database write | Use a transactional outbox to write the pending event in the same transaction as the order. The dispatcher may redeliver, so consumers deduplicate separately. | Interrupt processing after commit but before dispatch, and again after dispatch but before marking the event sent. Redeliver the same event and verify it is accounted for and has exactly one business effect. |
| A duplicate event arrives | Use an inbox to deduplicate by event ID scoped to consumer and source. Commit the completion marker and local business write in one transaction or provide an equivalent guarantee. | Follow the actual sequence and test interruption and redelivery before and after commit. For two writes, interrupt between them as well. If there is an ACK, test after commit and before the ACK goes out. Verify the business result and the record used for deduplication. |
| Services cannot commit together | Break work into traceable saga steps and use compensating transactions that follow business rules. | If compensation also fails, verify a clear pending state and a way to review the case manually. |
| Transient failure | Use exponential backoff, jitter, a retry limit, and an overall deadline. | Verify that persistent failures cause retries to stop and that retries across layers do not multiply beyond control. |
| Downstream remains slow | Use a circuit breaker to pause calls and bulkheads to isolate work resources. | Probe with limited traffic after the dependency recovers, then resume service. |
| A queue cannot keep up | Use backpressure, load shedding, and a dead-letter queue. | Bound the backlog, shed load while preserving critical work, and verify that failed items can be replayed safely. |
| A worker stops responding | Use leases, heartbeats, and checkpoints. Verify current ownership when writing results. | After a lease expires and another worker takes over, verify that a late write from the old worker cannot overwrite the new result. |
| State temporarily differs | Pair eventual consistency with versioning, follow-up lookups, and reconciliation. | Verify the convergence deadline, alerts when it is exceeded, and who owns remediation. |
| Cache entries expire simultaneously | Combine cache-aside with coalesced reads for the same key or staggered expirations to reduce cache stampedes. | Expire a popular key and measure database load and how long stale values remain available. |
| An optional capability fails | Use graceful degradation to show the information still available. | Keep the safe core workflow working, show the actual outcome, and verify that recovery skips completed work. |

**Why test the consumer too? ([P0-01](engineering-checklist.en.md#p0-01), [P0-02](engineering-checklist.en.md#p0-02))** A unique event ID on the business record can provide deduplication on its own. Suppose an event should add one loyalty point. With two transactions, an interruption after adding the point can lead to two points on redelivery. An interruption after marking the event complete can cause a replay to be skipped, leaving zero points. Verify that the same event adds exactly one point and a different valid event brings the total to two. A replay after commit and a lost ACK must also have only one effect. An external charge is outside the local transaction's rollback boundary. Deduplicate, verify, or reconcile it separately according to the provider contract.

**When the payment outcome is unknown.** Keep the original operation ID → show pending confirmation → look up the payment or wait for a trusted notification → reconcile and check amount, currency, merchant, and order → make one valid state transition. If the provider cannot establish the outcome and resubmission is unsafe, record the case for manual handling. A completed external charge survives a database rollback. Also test receiving no notifications throughout the workflow. Verify that follow-up lookups alone can reconcile within the deadline and that an overdue unknown outcome triggers an alert and manual handling. See the [six payment scenarios](engineering-checklist.en.md#payments).

<a name="domain-12"></a>

### 12 Test Engineering

| Test | Question to answer |
|---|---|
| Unit, Property-based | Do invariants hold for a single rule and across a range of inputs? For example, do allocated discounts add up correctly? |
| Integration, Contract | Do the real data layer and modules work together? Do providers and consumers interpret fields and errors consistently? |
| E2E, Smoke | Can you complete the core journey through the actual entry point and read back the result? Which basic operations must be available immediately after release? |
| Boundary, Negative | What data remains after zero or empty inputs, upper and lower limits, wrong types, and failure paths? |
| Regression, Mutation | Do tests catch old defects? If you deliberately break a calculation rule, do the tests fail? |
| Concurrency, Fault Injection | Use reproducible interleavings and isolated failures to verify correctness and recovery. |
| Load, Stress, Soak | Test expected traffic, traffic beyond capacity, and sustained operation separately. Record throughput, latency, errors, resource use, and recovery. |
| Migration, Recovery | Can old data be upgraded? Can the system actually operate after restoring from backup? |
| Visual Regression, Accessibility, Cross-browser | Compare key screens and test real workflows with keyboards, assistive technologies, and supported browsers. |

Define success criteria first, then choose the lowest-cost tests that can prove them. Use local test doubles to verify external failure paths and record real provider behavior separately. Record verification gaps for cancelled, skipped, expired, or inconclusive checks.

<a name="domain-13"></a>

### 13 DevOps and Deployment

1. **Environments and configuration.** Distinguish development, staging, and production. Check the target and who owns its data. Give configuration types, required values, and safe defaults. Use infrastructure as code to retain changes as diffs.
2. **CI/CD and builds.** Pin dependency and tool versions. Run static checks, tests, and builds. Record artifact versions, provenance, configuration changes, and recovery points.
3. **Release Management.** Rolling deployments must allow old and new versions to coexist. Test interleaved reads and writes during coexistence and verify [backfill and cutover](#domain-09) if there is an online backfill. For blue-green deployments, estimate the cost of two environments. For canary releases, define traffic splitting, observability, and stop conditions. Choose based on risk.
4. **Feature Flags.** Record the default, owner, disable path, and removal deadline. Test both flag states and legacy data.
5. **Recovery strategy ([P1-09](engineering-checklist.en.md#p1-09)).** Evaluate the application, schema, background jobs, and caches together. Rehearse an interrupted deployment in an isolated environment. Record stop conditions, who decides, and which paths are safe. For irreversible data changes, verify restore or roll-forward procedures and any necessary catch-up in advance, even if the application can roll back.
6. **Deployment authorization.** Distinguish test, preview, and production environments according to team policy. Complete required verification and confirm the target, version, and authorization for this deployment. Confirm the impact and authorization for irreversible actions separately. Deployments require their own approval after a rehearsal.

| Recovery path | When it applies | How to verify |
|---|---|---|
| Rollback | The old version can safely handle new data, events, and configuration. | Switch back, read a write just confirmed by the new version, and verify that old workflows and in-flight jobs can complete. |
| Roll Forward | The old version can no longer safely use the current data. | Preserve current state, apply the fix, process unfinished work, and verify that previously successful operations are skipped. |
| Restore | Data is damaged and you need a verifiable recovery point. | Restore the backup in isolation, apply necessary incremental changes, and check transactions confirmed after the backup. Verify that replaying local records never triggers an external charge again. |

**Evidence for every recovery path.** Use the same operation IDs before and after rehearsal to verify confirmed writes, in-flight work, external effects, and core operations. Measure actual data loss and time to restore service against the [RPO and RTO](#domain-14). Check differences and remediation for each record. Mark missed targets as failed and missing targets or evidence as unverified.

<a name="domain-14"></a>

### 14 Observability and Operations

- **Logging, Metrics, Tracing.** Use correlation IDs free of sensitive data to connect requests, queues, and external events. Logs show what happened, metrics show the scope of impact, and traces show where time was spent.
- **Health Check.** Distinguish process liveness from readiness to serve traffic. Prevent restart loops across the service when a nonessential dependency is temporarily unavailable.
- **SLI, SLO, Alerting.** Choose metrics that reflect user outcomes, then define time windows and targets. One example is the count of confirmed payments yet to be posted and the longest time any has been waiting. Give each alert an owner, a place to start triage, and clear resolution criteria.
- **RPO, RTO.** The recovery point objective defines how far back data can be restored after a failure, usually expressed as the tolerable duration of data loss. The recovery time objective defines the time allowed to restore service after an interruption. Measure both on the same timeline and verify individual transactions that must be preserved.
- **Incident Response, Postmortem.** Record the timeline, impact, temporary measures, cause, recurrence prevention, and who verifies the fix. Plan capacity adjustments around usage trends, peaks, and headroom.

<a name="domain-15"></a>

### 15 AI Engineering

| Topic | Suggested verification |
|---|---|
| Structured Output, Schema Enforcement | Verify fields and business semantics independently. Block writes when amounts are wrong even if the format is valid. |
| Prompt Versioning, Model Versioning | Record prompt, model, tool, and parameter versions. Compare before and after results using the same evaluation dataset with sensitive data removed. |
| Grounding, Hallucination Control | Require verifiable sources for key conclusions and state what is unknown when data is insufficient. Check that citations actually support the claims. |
| Human in the Loop, Tool Permission | Scope read, write, external sending, paid, and irreversible permissions separately for each tool. Require human confirmation for high-impact decisions. |
| Prompt Injection Defense, Context Isolation | Treat external content as data under existing permissions. Keep contexts separate across users, tenants, and tasks. |
| Token Budget, Cost Control | Set limits per call, per task, and across retries. Record usage. Treat unknown costs as unresolved and confirm budget and authorization before incurring new charges. |
| Model Fallback | Verify quality, where data goes, latency, and price first. Stop or hand off to a human if no alternate model has been approved. |
| Agent Termination, Checkpoint | Set stop criteria, a limit on how long to continue without progress, cancellation, and checkpoints. Before resuming, check which external actions completed to prevent duplicate charges or sends. |
| Output Provenance, Deterministic Validation | Make inputs, models, tool results, and validation versions traceable. Use verifiable code to make the final decision on amounts, authorization, states, and quotas. |

<a name="domain-16"></a>

### 16 Technical Governance

- **Technical debt and ADRs.** Record the decision context, alternatives, choice, cost, owner, and when to revisit it. For technical debt, state the risk and what would trigger cleanup.
- **Code Review, Coding Standards, Naming Conventions.** Start with requirements, states, and failure paths, then look at naming, interfaces, and duplicated knowledge. Judge quality from the actual diff.
- **Static Analysis, Type Safety, Dependency Management.** Pin checks and dependency versions. Give each exception a reason and an expiry date. Validate external data at runtime.
- **Documentation as Code, Dead Code Removal, Refactoring Safety.** Keep specifications and behavior in sync. Check callers, dynamic entry points, and recovery paths before deleting code. Capture existing behavior before refactoring.
- **Backward Compatibility, Deprecation Policy.** List support windows, replacement entry points, affected consumers, and removal conditions.
- **License Compliance, Vendor Lock-in, Build Reproducibility.** Record dependency licenses, export formats, migration costs, and switching costs. Rebuild in a clean environment, then compare artifacts against acceptable differences.

<a name="risks"></a>

## 12 Concepts for Additional Risk-Based Checks

Choose checks based on actual risks and record results under the existing IDs in the right column. These 12 concepts inform design and review alongside the 29 mandatory checks. Use any technique that provides equivalent guarantees.

| Concept | Scenario and expected result | Acceptance checks |
|---|---|---|
| Business Invariant | Interleave two refund requests on the same payment. The sum of completed refunds and amounts reserved for pending refunds stays within the refundable total. | [P0-03](engineering-checklist.en.md#p0-03), [P0-04](engineering-checklist.en.md#p0-04), [P0-10](engineering-checklist.en.md#p0-10) |
| Design for Failure | Consider an interruption at each step. Restart after the external operation completes and before local confirmation. Verify that you can identify the original operation's outcome and resume safely. | [P0-02](engineering-checklist.en.md#p0-02), [P1-01](engineering-checklist.en.md#p1-01), [P1-05](engineering-checklist.en.md#p1-05) |
| Reversibility | Identify data that would be unrecoverable before assessing a change. Verify that the old application can read new writes after rollback, and rehearse data repair for irreversible changes. | [P1-08](engineering-checklist.en.md#p1-08), [P1-09](engineering-checklist.en.md#p1-09) |
| Blast Radius | Create a backlog of nonessential work for one tenant while measuring another tenant's checkout latency and success rate against established service objectives. | [P1-04](engineering-checklist.en.md#p1-04), [P1-10](engineering-checklist.en.md#p1-10) |
| Data Lifecycle | After data expires, check retention and deletion policies for the primary database, caches, exports, replicas, and backups. Verify that restoring a backup does not bring deleted data back in violation of policy. | [P0-05](engineering-checklist.en.md#p0-05), [P0-06](engineering-checklist.en.md#p0-06), [P1-09](engineering-checklist.en.md#p1-09) |
| Data Lineage | When report figures differ, recalculate from source records through transformation versions, aggregations, and exports. Locate the first value that differs. | [P0-04](engineering-checklist.en.md#p0-04), [P1-07](engineering-checklist.en.md#p1-07), [P2-01](engineering-checklist.en.md#p2-01) |
| Time Semantics | Distinguish event time, receipt time, and the business time zone. Specify whether deadlines are inclusive. Fix the clock and test day boundaries, out-of-order events, and both sides of deadlines. | [P0-07](engineering-checklist.en.md#p0-07), [P1-03](engineering-checklist.en.md#p1-03), [P2-03](engineering-checklist.en.md#p2-03) |
| Retry Budget | With retries at the client, service, and queue, make the downstream dependency fail continuously. Count attempts, time, and cost end to end for one operation. Verify retries stop at the limit. | [P1-02](engineering-checklist.en.md#p1-02), [P1-03](engineering-checklist.en.md#p1-03), [P1-10](engineering-checklist.en.md#p1-10) |
| Cancellation Safety | Cancel before and after commit. Verify that uncommitted changes abort and release resources according to the contract. Committed results remain verifiable, retrying the same operation cannot repeat its effect, and valid independent operations proceed according to the contract. | [P0-01](engineering-checklist.en.md#p0-01), [P1-01](engineering-checklist.en.md#p1-01), [P1-03](engineering-checklist.en.md#p1-03) |
| Fencing Token | Issue increasing sequence numbers as leases change hands. After the write endpoint accepts generation 8, verify it atomically rejects a late generation 7 write and preserves the data. | [P0-03](engineering-checklist.en.md#p0-03), [P1-01](engineering-checklist.en.md#p1-01) |
| Schema Evolution | When old and new table schemas or event formats coexist, interleave reads and writes from both versions. Check old fields, defaults, backfill, and retirement criteria. | [P1-08](engineering-checklist.en.md#p1-08), [P1-09](engineering-checklist.en.md#p1-09), [P2-06](engineering-checklist.en.md#p2-06) |
| Complexity assessment | Identify the confirmed requirement each added service, configuration layer, or abstraction protects. If acceptance criteria still hold after removal, estimate the maintenance and recovery work that removal saves. | [P2-09](engineering-checklist.en.md#p2-09) |

<a name="tasks"></a>

## Choosing Rules for Six Types of Work

Assess all 29 checks for each task. Follow the domain numbers for design and verification details.

- **Brand website.** [04](#domain-04), [05](#domain-05), [06](#domain-06), [10](#domain-10), [12](#domain-12). Check broken images, narrow screens, keyboard use, and search indexing. If a contact form writes data or sends email, also see [07](#domain-07), [08](#domain-08), and [P0-01](engineering-checklist.en.md#p0-01) to verify server-side duplicate submission prevention.
- **POS checkout.** [04](#domain-04), [07](#domain-07), [08](#domain-08), [09](#domain-09), [10](#domain-10), [11](#domain-11), [12](#domain-12), [14](#domain-14). Test deduplication and competition for stock separately. Check amounts, refunds, and historical snapshots.
- **AI customer support.** [07](#domain-07), [08](#domain-08), [10](#domain-10), [11](#domain-11), [14](#domain-14), [15](#domain-15). Check tenant boundaries, insufficient sources, cost caps, handoff to a human, and stop conditions.
- **Database migration.** [09](#domain-09), [10](#domain-10), [12](#domain-12), [13](#domain-13), [14](#domain-14). Test upgrades from older versions, concurrent writes, backfills, resumption after interruption, recovery, and an actual restore.
- **Adding member login.** [04](#domain-04), [05](#domain-05), [06](#domain-06), [07](#domain-07), [08](#domain-08), [10](#domain-10), [12](#domain-12). Check revocation at logout, back navigation to a previous page, switching accounts, caches, and accessibility.
- **Adding a payment provider.** [02](#domain-02), [03](#domain-03), [07](#domain-07), [08](#domain-08), [09](#domain-09), [10](#domain-10), [11](#domain-11), [12](#domain-12), [13](#domain-13), [14](#domain-14). Test unknown payment outcomes, out-of-order or missing notifications, payment lookups, reconciliation, compensation, and exceptions that need manual handling.

<a name="adoption"></a>

## Four Rule Levels and Governance Options

| Suggested label | When to use it |
|---|---|
| MUST | Meet the requirement whenever it applies. When adopting the playbook, assess all 29 checks for applicability. |
| SHOULD | Adopt by default. Record the reason, cost, and alternative control for deviations. |
| CONDITIONAL | Define the trigger first. When triggered, the check is required. For example, check invalidation if you use a cache. |
| REFERENCE | Consider the pattern when you can identify a problem it would address. |

P0, P1, and P2 describe the risks and how to verify them. Use the four levels when extending the playbook for your project. Conditional rules apply when the situation specified in the playbook or project occurs. Existing P2 checks still require an applicability decision.

| Option | Upfront effort and maintenance | Dependencies, failures, and when to change course |
|---|---|---|
| A. Engineering knowledge base | Organize patterns and examples. Maintain the playbook and index. | Looking up information is easy, but people may miss it. Add the evidence requirements from option B when checks are repeatedly missed. |
| B. Engineering acceptance process | Set up applicability decisions, tests, and review evidence. Keep refining the examples. | Start with significant, recurring risks. Combine evidence that supports multiple checks so teams can refer to it without copying the entire playbook each time. |
| C. Automated engineering governance | Run repeatable checks in continuous integration (CI). Maintain the environment and failing examples. | Observe misclassifications before making reliable checks block changes. Mark tool failures as unverified and retain manual review and recovery paths. |

**Suggested order.** Start by consulting option A and bring the 29 acceptance checks into everyday reviews. Reuse the records from option B to develop focused examples and evidence, then move checks that can be decided mechanically into option C. Reviewers still judge whether the architecture adds needless complexity and whether the business conditions are appropriate. Before adding tools or paid resources, estimate one-time and recurring costs and see what the existing local tests already cover.

<a name="references"></a>

## Technical References

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) · [Core Web Vitals](https://web.dev/articles/vitals) · [OWASP ASVS](https://asvs.owasp.org/) · [Microsoft catalog of architecture patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- For semantics of requests and data copying, see [RFC 9110 §15.5.4](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.4) and [MDN on shallow copies](https://developer.mozilla.org/en-US/docs/Glossary/Shallow_copy). Confirm each service's deduplication window and parameter matching rules separately. See [Stripe's idempotent requests](https://docs.stripe.com/api/idempotent_requests) for an example.
- For messaging reliability, see [AWS on the transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) and [Microsoft on idempotent consumers](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer). For data migration, see [GitLab's examples of migrations without downtime](https://docs.gitlab.com/development/database/avoiding_downtime_in_migrations/).
- For retries and distributed writes, see [Google SRE on handling overload](https://sre.google/sre-book/handling-overload/) and [Martin Kleppmann's explanation of fencing tokens](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html). For recovery objectives, see [AWS on RPO and RTO](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html).

[Back to the domain index](#index) · [Fill in the acceptance checklist](../templates/acceptance-checklist.en.md) · [Attribution and license](../README.md#license)
