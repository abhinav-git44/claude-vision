# Claude Vision

**Empower your building vision.**

Claude Vision is a proposed Claude feature that helps people decide *what* to build before they build it. Instead of acting on the first answer an AI gives them, users explore four genuinely different solutions, compare them honestly against their own goals and constraints, decide with a stated level of confidence, and then have Claude start building the chosen one.

> Concept prototype created by Abhinav Chaudhary for a product management assignment. Not an Anthropic product.

- **Prototype on GitHub Pages (demo mode):** https://abhinav-git44.github.io/claude-vision/
- **Prototype in Claude (live generation and building):** https://claude.ai/artifact/6CCWC1vdBujfHcmLZYXoZv
- **Product brief (PDF):** [docs/Claude Vision - Product Brief.pdf](docs/Claude%20Vision%20-%20Product%20Brief.pdf)

## The problem

When people ask AI how to solve a problem, they get one plausible answer and act on it. They rarely see the alternatives, trade-offs or risks, so many commit to the wrong approach and find out late. Now that building is cheap, the costly mistake is choosing the wrong thing to build.

## How it works

| Step | What happens |
|---|---|
| 1. Describe | The user states the problem in a sentence, by typing or speaking, and can attach documents. Extra context is optional; anything missing is assumed and labelled. |
| 2. Compare | Claude generates four fundamentally different solutions, each with a picture of it in use, cost, time to first results, and why it could work or fail. Goals derived from the problem can be reordered, and every score updates. |
| 3. Decide | One plain-language recommendation, its weakest point, a confidence level kept separate from the score, what would change the recommendation, and the cheapest test to run first. |
| 4. Act | One click on **Start building here** and Claude begins building the chosen solution with the full context. The whole plan can be downloaded. |

### Underneath

- **Structured generation:** four solutions in one fixed structure, plus the problem type and the goals that define success.
- **Diversity check:** each solution is classified on six traits; near-duplicates are replaced automatically.
- **Explainable scoring:** seven weighted criteria, each score with a written reason and its basis.
- **Confidence:** calculated separately from the lead margin, input completeness, test results and open risks.
- **Realistic planning:** cost and time from a schedule that accounts for team size, dependencies, shared tools, integration and testing.
- **Honesty labels:** every figure is tagged as from the user, an estimate, Claude's assumption, or generated live.

## Running the prototype

`index.html` is a single self-contained page. Open it in any browser to use the prepared demonstration. Live generation, building and voice input need Claude itself, so they work when the page is opened as the Claude artifact linked above. Outside Claude, the page says so and offers the demo or a copyable request instead.

## Repository contents

| Path | Contents |
|---|---|
| `index.html` | The full prototype |
| `docs/Claude Vision - Product Brief.pdf` | Four-page product brief: problem, solution and how it works |
| `docs/brief-source.html` | Source used to render the brief |
