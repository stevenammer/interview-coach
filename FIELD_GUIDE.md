# Interview Coach: a field guide

*Updated December 17, 2026. Written with AI help, in my voice, from my newsletters and the files in this repo.*

## The short version

Interview Coach helps you practice for a real interview with your real stories. You paste your résumé and the job posting. It pulls out every claim and shows you the exact line it came from. You confirm what's true. Then you run a mock interview, typed or by voice, and the feedback only gets to use the facts you confirmed.

[Try it free](https://ammer-interview-coach-app.netlify.app/). You can practice as a guest, no account needed.

## Why I built it

I'm job hunting. Every job site I uploaded my résumé to offered to punch it up with AI, for a fee. Punch it up. Not make it true.

That's a trap. A shiny answer that isn't quite true sounds great right up until the panel asks a follow-up and it falls apart in your hands.

So I built the opposite. The example workspace is me, practicing in public for a sales training team lead role. My answers are marked "draft, still practicing," and the gaps literally say `[add a real example]` until I have a true story to put there. An empty bracket isn't charming. It also won't blow up in the middle of an interview.

## The bouncer at the door

The most important code in the app is a function called [`gateRewrite`](src/truth.js). Think of it as a bouncer.

When the AI suggests a better version of your answer, every claim in it has to point to exactly one fact you already approved. Same subject, same detail, same number. If the AI changes a number, swaps a job title or sneaks in something you never said, the claim gets turned away with a reason code.

It's a dumb, boring field-by-field comparison. That's why it works. Boring checks show up for work every day.

What it can't do: prove your original story actually happened, or that you remembered the number right. That part's still on you.

## The money guard

A free public AI app can turn into a vending machine for somebody else's API bill. So the spend limits went in near the front door, not after the first scary invoice.

- A daily cap on model and voice spend, $15 by default.
- Guests get their own slice of that, plus per-network limits.
- Every model call reserves at least a quarter up front. If the result is unclear, the reservation holds for the day.
- If a price hasn't been reviewed, the call doesn't happen.

If a day's budget runs out, the app pauses until tomorrow. Every limit is written down in [the spend guards doc](docs/SPEND_GUARDS.md).

## Honest gaps

- AI feedback can be wrong. Treat it like a practice partner, not a judge.
- No password reset or email. Accounts are username and password, and an operator resets passwords by hand.
- No accessibility audit beyond basic labels and keyboard use. English only.
- Voice runs through Retell, AI steps go to Google, and the hosted app loads Google fonts. That's the plumbing, and you deserve to know where your words go.

The offline test suite runs against the real database migrations with a fake model that gives deliberately bad answers. On the November 29 rerun, all 220 tests passed. That's fixtures and a fake model, not real users.

## What travels with you

The pattern works way beyond interviews. Keep the exact source. Let the human approve the facts. Make anything generated cite those facts. Treat the model as a helper that can be wrong. Sales call coaching, performance reviews, onboarding and case studies all get better when every sentence can answer one question: where did this come from?

## If you only check one thing

Open the [example workspace](https://ammer-interview-coach-app.netlify.app/) and compare one of my draft answers to the facts behind it.

## Receipts

- [README at `f884038`](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/README.md): features, limits, privacy and checks.
- [`gateRewrite` at `f884038`](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/src/truth.js): the claim gate.
- [Spend guards at `f884038`](https://github.com/stevenammer/interview-coach/blob/f884038a871140e38f852c5d25748085e119c96f/docs/SPEND_GUARDS.md)
- [Current README](README.md) for anything newer.
