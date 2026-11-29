# Interview Coach

## A field guide to practicing the truth before an interview practices on you

*AI-assisted draft. This is original reporting and interpretation from the public repository at commit [`f884038`](https://github.com/stevenammer/interview-coach/tree/f884038a871140e38f852c5d25748085e119c96f), prepared with AI assistance and reviewed against its cited sources. The reporting scope is the cited code and documentation.*

## 1. Call the résumé to the stand

An interview coach has a nasty little problem. It needs stories. A résumé contains stories in the same way a refrigerator contains dinner. There are ingredients, some labels, a faint smell of confidence, and no guarantee that anything in there belongs together.

Most interview software solves this by asking a model to make the candidate sound impressive. Interview Coach begins with a less glamorous question. Can this claim be traced to a line the candidate actually supplied?

That is the whole animal. Paste a résumé and a job posting. Extract claims. Show the source line. Let the person accept, edit, or reject it. The app can use confirmed candidate facts alongside the posting and marked guidance while it builds practice material. Specific rewrite flows enforce separate evidence checks. The public README calls this a project built around facts the user confirms, which is an unusually clear promise for a tool operating near the swamp where confidence often dresses as evidence. See the [project overview](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/README.md).

The product is for a real job search, and it says so. Its public example is Steven Ammer preparing for a Sales Training Academy team lead role. It marks answers as drafts and leaves gaps visible until a real example exists. That restraint is part of the product. An empty bracket is less charming than a manufactured triumph, but it has the advantage of not detonating halfway through a panel interview.

**Evidence status.** The feature description is direct evidence from the README and code. The claim that this approach is more useful than generic interview advice is interpretation. No live user outcome is claimed here.

## 2. The bouncer at the story door

The most important bit of code is the bouncer.

[`src/truth.js`](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/src/truth.js) exports `gateRewrite`. It receives proposed claims and a fact list, then refuses a claim unless it points to exactly one eligible fact. That fact must belong to the candidate domain, be active, be accepted, carry an allowed status, and match the proposed subject, predicate, and value. It also rejects a rendered fact when the quote has changed without an explicit user correction.

In ordinary English, the app is trying to stop a smooth paragraph from smuggling in an achievement that the user never approved. A proposed rewrite that changes a number, swaps a role, or relies on a foreign fact gets an empty string and a reason code. The computer checks fields. Field comparisons are brutally dull and tend to show up for work.

The repository extends that pattern across the app. There are migrations and modules for fact conflicts, story digging, drills, real-interview notes, résumé and cover-letter writing, job comparison, and a job-hunt tracker. The architecture is a small JavaScript application. The frontend is plain JavaScript. The server uses Netlify functions and a Postgres-compatible local path through PGlite. The public architecture section names the pieces and doesn't pretend they are magic. See the [architecture notes](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/README.md#architecture).

There is a limitation hiding in plain sight. A gate can check whether a quote appears in source text. It can't prove that the underlying claim happened, that a number is remembered correctly, or that a candidate didn't polish a bad memory into a handsome falsehood before pasting it. The app's own README says AI feedback can be wrong. A ledger can tell you which claim got in and who let it through. The interview is where the claim has to earn its shoes.

## 3. The accountant arrives before the robot interviewer

AI apps often discover spending controls at the same moment somebody discovers an invoice. Interview Coach puts them near the front door.

The default daily model and voice cap is $15. Guest access has a separate fraction of that pool, a per-IP daily allowance, operation limits, call limits, and feature switches. Model attempts reserve at least $0.25. Unknown results hold their reservation for the day. Concurrent reservations take a database lock. The operating rules are documented in [`docs/SPEND_GUARDS.md`](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/docs/SPEND_GUARDS.md).

The project also refuses model dispatch when a price entry hasn't been reviewed. It limits request size. It distinguishes a definite provider rejection from an unknown result. It stores HMACs of abuse subjects rather than raw IP addresses. The code and docs are alert to the fact that a friendly public demo can become a tiny haunted vending machine for paid API calls if no one minds the till.

The project offers optional voice through Retell. The README says the latest release checked verified live text AI and offline voice behavior, while excluding a real voice call. That's a receipt with its shoes tied. It tells a reader what ran and what did not.

The same honesty applies to privacy. Signed-in data includes résumé text, postings, answers, and password hashes. Guest work is held in browser session storage, with bounded request data sent for processing. AI steps go to the configured Google provider. Voice calls go to Retell. The hosted app also loads Google fonts. None of this is sinister by itself. It's simply the plumbing, and plumbing deserves more scrutiny than most launch copy gets.

**Tested status.** The README reports that `npm ci && npm test` runs an offline suite against real migration SQL with a fake model. Public test files include adversarial-model, fact-conflicts, spend-guards, voice, and writing coverage. The Nov 29 rerun of the offline suite passed all 220 tests at this revision. Those results use test fixtures and a fake model.

## 4. The feature list with a few sharp edges

The visible product surface is broad. It can take pasted or uploaded materials. It supports recruiter, manager, panel, and executive interview modes. It can generate a debrief, convert confirmed details into spaced-repetition cards, guide a story dig, simulate a week in the role, prepare a one-page prep pack, draft a résumé or letter, compare jobs, and review notes from an actual interview.

That scope could become a junk drawer. It hasn't entirely escaped the risk. The README itself lists honest gaps. Local file upload support is absent. Password reset and email are absent. Fonts are not self-hosted. There's no accessibility audit beyond basic labels and keyboard use. English is the only language. Accounts are username and password only, which means an operator resets passwords manually. A public app that stores job-search material has to earn trust one unglamorous failure mode at a time.

The repo also makes deployment boundaries explicit. Netlify production requires a Vertex key. Local development can use a Gemini Developer API key. A legacy database migration path exists, and the instructions say not to rename or rerun applied SQL merely to make a status display feel better about itself. That sentence has the hard-won air of someone who met a migration tool in a dark alley and now carries a flashlight.

Commit `f884038` fixes mobile navigation height and scrolling, with a rail smoke script expanded in the same change. See [the pinned commit](https://github.com/stevenammer/interview-coach/commit/f884038a871140e38f852c5d25748085e119c96f).

## 5. What travels with you after the interview



The useful idea is to separate source, confirmation, transformation, and practice. First, retain the exact supplied evidence. Second, let the human approve the facts. Third, make generated material cite that approved set. Fourth, treat the model as a fallible practice partner. Spend caps, privacy notes, and bad-output reporting belong in the same design, because a tool is still responsible for the mess it makes while being helpful.

That pattern works outside interviews. Sales call coaching, performance review drafting, case-study writing, onboarding, and even personal memory systems all benefit from the same question. What can this sentence point to when somebody asks where it came from?

The project gives a person a place to catch the embellishment before the embellishment walks into a room wearing their name tag.

## Why the fixture sits next to the fact gate

The source boundary lets the team separate three jobs. The person controls which candidate facts they confirm. In the debrief rewrite, deterministic comparisons check whether each proposed claim fits a single eligible fact. The model can practice the conversation and suggest phrasing inside those limits. A fake model in the offline test suite makes it possible to exercise the same guard repeatedly with deliberately bad answers. The real database migration SQL is still part of that run.

The spend guard applies a similar design to calling a provider. It reserves the money first. If the outcome is unclear, it keeps the reservation. A retry that looks harmless to the caller can still cost money, which is one of the many ways a computer can send you two bills and a single apology. The safety property here is deliberately narrow. Count uncertain work before allowing more of it. [Offline test boundary](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/README.md#tests) · [Spend guard rules](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/docs/SPEND_GUARDS.md)

## Receipts

- Direct source: [README at `f884038`](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/README.md), including features, limits, privacy, deployment, and documented checks.
- Direct source: [`gateRewrite` at `f884038`](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/src/truth.js), the claim validation gate described above.
- Direct source: [spend-guard defaults at `f884038`](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/docs/SPEND_GUARDS.md).
- Direct source: [the pinned mobile-navigation commit](https://github.com/stevenammer/interview-coach/commit/f884038a871140e38f852c5d25748085e119c96f).
- Reported checks for the hosted deployment include live text and offline voice. The fresh Nov 29 check for this book was the offline test suite.
