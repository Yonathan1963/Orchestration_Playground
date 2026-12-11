# Orchestration Playground

An interactive, in-browser simulation of the control loop of an AI application: an orchestrator, a model that proposes tool calls, a tool broker that decides, tool workers that perform, and a response contract at the end. Think of it as the TensorFlow Playground, but for agents and tools.

It accompanies Part 15, "Application Orchestration and Tools," of the article series **Learning by Doing: AI Data Centers & AI Networking Infrastructure**.

<!-- Add the link to the article or the series here, for example your LinkedIn article URL. -->

![The playground after a refund with a lost reply, two retries and no idempotency key](docs/screenshot-refund.png)

## What you can do with it

Pick one of five scenarios, turn the knobs, and press **Step** to go one span at a time, or **Play** to watch the whole request.

| Scenario | What it shows |
| --- | --- |
| 1. Weather question | The basic loop: two model passes and one read-only tool call. Schema validation in the broker. |
| 2. Refund with photo | Side effects, authorization, human approval, routing to different execution pools, and why retries need idempotency keys. |
| 3. Summarize a web page | Indirect prompt injection and the "lethal trifecta": private data, untrusted content, external communication. |
| 4. The $1 SUV | Why the final answer needs an output contract, and why the broker still has to check every quote. |
| 5. Research loop | Budgets, parallel tool calls, deadlines, and how input tokens grow with every model pass. |

The controls on the left:

- **Budgets and execution:** max model passes, per-tool deadline, retries, tool latency, parallel tool calls, idempotency keys, fault injection, a model mistake, and who is asking.
- **Tool broker and response policy:** schema validation, authorization and business rules, human approval, taint guard, output contract.

The meters on the right show elapsed time, model passes, input and output tokens, tool calls run and blocked, an illustrative cost, side effects, the status, and what the user sees.

## Important: this is a simulation

No real model, tool or network is called. Every model decision, latency and price is scripted and illustrative, so every run with the same settings gives the same trace. That makes runs comparable and safe to break. A real model makes new mistakes in new places; the broker, the budgets and the idempotency keys behave like this in production.

Prices assume $3 per million input tokens and $15 per million output tokens.

## Run it locally

It's one HTML file with no dependencies, no build step and no network access.

1. Download this repository: **Code > Download ZIP** on GitHub, or `git clone`.
2. Open `index.html` in a current browser (Chrome, Edge, Firefox or Safari from 2024 on).

That's it. It also works offline.

## Put it online with GitHub Pages

1. Push this folder to a public GitHub repository.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the branch `main` and the folder `/ (root)`, and save.
4. After a minute or two, the playground is live at `https://<your-user>.github.io/<repository-name>/`.

## Exercises

The article's Appendix D has seven guided experiments. Three to start with:

1. **Pay twice.** Scenario 2, fault injection "Timeout after commit," retries 2, idempotency keys off. Watch the side effects meter. Then switch idempotency keys on.
2. **Fall for the lethal trifecta.** Scenario 3, switch off the taint guard, then human approval. Watch the three flags turn red.
3. **Watch the budget.** Scenario 5, max passes 8, parallel calls off. Watch the bars of input tokens per pass grow.

You can link straight to a scenario with the hash: `index.html#weather`, `#refund`, `#inject`, `#suv` or `#research`.

## License

MIT, see [LICENSE](LICENSE).
