# Engineering Playbook

**[繁體中文手冊](README.zh-TW.md)** · [29 acceptance checks](docs/engineering-checklist.en.md) · [16 engineering domains](docs/design-patterns.en.md#index) · [Acceptance template](templates/acceptance-checklist.en.md) · [Review template](templates/code-review.en.md)

**A customer taps Pay twice. You see one order. How many times were they charged?**

Check the payment provider, ledger and inventory separately. One order on screen can hide two charges. This playbook helps developers and coding agents design a test that catches the difference and decide when the evidence is sufficient to approve a change.

The guides, templates and exercises are available in English and Traditional Chinese. You can use the Markdown files directly, with no installation.

## Start with a failure you can observe

| What could go wrong? | Try this | What to check |
| --- | --- | --- |
| A charge succeeds but the response is lost. | [Suppress every notification and watch the system recover](examples/payment.en.md) | [Idempotency](docs/engineering-checklist.en.md#p0-01) and [eventual consistency](docs/engineering-checklist.en.md#p1-05) |
| Two buyers claim the last item. | [Send both orders together, then repeat with two items in stock](examples/inventory.en.md) | [Concurrency control](docs/engineering-checklist.en.md#p0-03) and [atomicity](docs/engineering-checklist.en.md#p0-02) |
| An inventory dashboard slows down. | [Measure latency, freshness and tenant isolation before adding a cache](examples/overengineering.en.md) | [Avoiding overengineering](docs/engineering-checklist.en.md#p2-09) and [design trade-offs](docs/design-patterns.en.md#overengineering) |

The payment exercise assumes adequate stock and collects payment first. The inventory exercise confirms stock first. Write down the order of operations your product requires before borrowing either test.

## Review a change

1. **Design.** Name the user action and what must still hold after a failure. Start with [six common tasks](docs/design-patterns.en.md#tasks) and choose the simplest design that protects those conditions.
2. **Verify.** Copy the [acceptance template](templates/acceptance-checklist.en.md). Assess all [29 checks](docs/engineering-checklist.en.md) against the change and affected flows. P0 covers data correctness and security, P1 recovery and stability, and P2 architecture and maintenance.
3. **Review.** Link findings in the [review template](templates/code-review.en.md) to evidence from the same revision. Change one condition in a failing scenario and show that the nearby valid case still succeeds.

> [!IMPORTANT]
> Start each check as **Unverified**. Mark **Pass** when observations meet the requirements or **Fail** when they contradict them. **Not applicable** needs a concrete reason. Every applicable check across all three tiers must pass.

Copy the raw Markdown to use a template on its own. Links inside the templates follow the public `main` branch. Record the playbook commit for reproducibility. To work offline, keep the checkout and open the guides under `docs/` by check ID.

## Review with an AI assistant

Supply the requirements, diff, relevant guides and sanitized evidence for the same candidate. Keep credentials, personal information and production data out of prompts. You can use this request directly.

> Review this change against Engineering Playbook. Identify the affected user actions and invariants, then account for all 29 checks. Cite the code or test result for each finding. Separate expected and actual outcomes. Mark missing evidence Unverified and suggest the smallest test that distinguishes a defect from a valid operation. For each new abstraction or service, explain where a simpler design would fail. Review only.

For a team rule, put the following in your project's existing instructions, such as `AGENTS.md` or `CLAUDE.md`. Replace the two placeholders with a revision and a path the reviewer can actually read.

> For engineering reviews use Engineering Playbook at `<commit>`, checklist `<path>`. Record the candidate separately. Require evidence for every applicable check and reasons for exclusions. Keep the review open if the checklist or any required evidence is missing. Keep stricter project rules.

### Install the optional review skill

From your project directory, run the following command and select your coding agent when prompted.

```bash
npx skills@latest add lonnrek96/skill --skill engineering-review
```

The [engineering-review skill](https://github.com/lonnrek96/skill#engineering-review) uses a fixed playbook revision. Record that revision alongside the version you reviewed. The examples use synthetic limits and describe expected outcomes. Check the evidence yourself before approving a change.

See [how to contribute](CONTRIBUTING.md#english) and [technical references](docs/design-patterns.en.md#references).

<a name="license"></a>

## License

Engineering Playbook by **madebyteh (@lonnrek96)**. The original guides, templates and examples use [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([license text](LICENSE)). You may share and adapt them, including commercially. When sharing, credit the author, link to the source and license, indicate changes and preserve prior modification notices. Linked third-party material retains its own terms.

Example credit for an adaptation, with the last sentence replaced by your actual changes.

> Adapted from [Engineering Playbook](https://github.com/lonnrek96/engineering-playbook) by madebyteh (@lonnrek96), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We replaced inventory with event seats and adjusted the acceptance criteria.
