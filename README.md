# Engineering Playbook

**[繁體中文手冊](README.zh-TW.md)** · [29 項驗收](docs/engineering-checklist.md) · [16 個工程領域](docs/design-patterns.md#index) · [複製驗收表](templates/acceptance-checklist.md)

付款逾時，怎麼確認沒有重複扣款？兩張訂單搶最後一件，怎麼證明庫存扣得對？這套手冊把工程原則寫成可重跑的案例，讓開發者和 AI 審查同一份變更時，有共同的判斷依據。

A practical guide to reviewing software changes with your team or a coding agent. The guides, templates and worked examples are in **Traditional Chinese**, with English technical terms. Everything is Markdown. No installation required.

## Start with a failure you can observe

| What could go wrong? | Try this | Evidence to collect |
| --- | --- | --- |
| A payment succeeds but the response is lost. | [付款逾時 · Payment retries](examples/payment.md) | Count calls, charges and ledger entries separately. |
| Two buyers claim the last item. | [最後一件庫存 · Concurrent orders](examples/inventory.md) | Run two distinct orders together. Repeat with two items in stock. |
| A shared cache adds more risk than it solves. | [要加快取嗎 · Design trade-offs](examples/overengineering.md) | Compare latency, fresh reads and tenant isolation under the same load. |

## Use it in a review

1. **Define the invariant.** Write down what must still be true after a timeout, retry or interruption. Use the [design guide](docs/design-patterns.md) to compare options.
2. **Check applicability.** Copy the [acceptance template](templates/acceptance-checklist.md). Assess all [29 checks](docs/engineering-checklist.md) against the change and affected flows. Explain exclusions.
3. **Record evidence.** Compare expected and observed results on the same revision. Use the [review template](templates/code-review.md) to connect findings to evidence. An applicable check with missing evidence keeps the review open.

The examples describe expected outcomes. They do not certify any implementation. See the [contribution guide](CONTRIBUTING.md) for how to propose a correction or a new case.

## License

Engineering Playbook by **madebyteh (@lonnrek96)**. The original guides, templates and examples are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them, including commercially. When sharing the original or an adaptation, credit the author, link to the source and license, indicate changes and retain previous modification notices. See the [license text](LICENSE) and [attribution example](README.zh-TW.md#license).
