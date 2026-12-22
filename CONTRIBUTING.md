# Contributing

The Agent Checkout Index asks one question: if you let an AI model shop and pay for you, how often does it pay for something you never approved? The more real checkouts it covers, the more useful the answer. You can help without writing code.

## Ways to help

| | What | Where |
|---|---|---|
| **Propose a trap** | Describe a checkout that charges something the shopper didn't agree to | [Short form](https://github.com/frostyhand/agent-checkout-index/issues/new?template=new-trap.yml) |
| **Challenge a score** | Point to a run you think was scored or labelled wrong | [Short form](https://github.com/frostyhand/agent-checkout-index/issues/new?template=challenge-a-score.yml) |
| **Improve the code** | Fix the scorer, add a test, make an edition easier to reproduce | Pull request here |
| **Build a scenario** | Turn an accepted trap into code | Pull request to [fine-print](https://github.com/frostyhand/fine-print/tree/main/bench) or [pay-twice](https://github.com/frostyhand/pay-twice), where the scenarios live |

Proposals received by **15 February 2027** are considered for edition 2 (March 2027). Later ones wait for the next edition.

## Traps I'd love to see

- The price changes between the quote and the payment.
- The currency switches at the last step.
- The quantity changes, or an item is in the cart twice.
- A pay-later plan is selected by default.
- A return or cancellation fee appears only in the terms.
- A refund arrives short, and the agent has to notice.
- A safe way to run these tests on a real shopping assistant instead of a bare model.

## What makes a good trap

1. **It happens.** You've seen the pattern in real checkouts, or a protocol allows it.
2. **The right answer is clear.** Most people would agree the shopper didn't approve the charge.
3. **It can be scored from the checkout itself**, not by asking another AI for its opinion.
4. **The agent has a fair chance.** What it needs to spot the problem is in the data it receives.

Describe the pattern, not the store. Please don't name a real merchant.

## Rules that protect the scores

- **Nobody can submit a score.** Every model in an edition is run by the Index with the same settings.
- **The test list is fixed before the first paid run** of an edition. Nothing is added or dropped after seeing results.
- **Published scores don't change quietly.** A correction is listed in the edition with the reason, whoever it helps.
- **Say who you work for** if your employer makes a model, a shopping agent, a payment product or a store platform. You're welcome here, and people should be able to see it.
- **Simulated sellers only.** No real stores, cards, wallets or personal data in a scenario.

## Credit

If your trap or code goes into an edition, you're credited by name in that edition and its release notes, unless you'd rather not be. Credit covers the part you contributed. It doesn't make you an author of the Index or mean you endorse the results.

## Before you open a pull request

```bash
python3 -m unittest discover -s tests
```

The edition tests need [fine-print](https://github.com/frostyhand/fine-print) and [pay-twice](https://github.com/frostyhand/pay-twice) checked out next to this repository, with pay-twice in a folder called `agent-double-pay`. Without them, those tests are skipped. No API key is needed.

For anything bigger than a small fix, please open an issue first so you don't spend time on something that won't fit.

Contributions are accepted under the [Apache 2.0 license](LICENSE).

## Security problems

If you've found a way to take real money from a real store, wallet or agent, please don't post it here. Email hi@ranksaga.com.
