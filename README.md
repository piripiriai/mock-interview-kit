# Mock interview kit

Run a 30-minute practice interview with a partner, a timer and a [copy of the scorecard](scorecard.md). Choose one of the three cases below. If you are the candidate, stop reading at the first question and let your partner handle the rest.

## Run of show

| Minutes | Interviewer | Candidate |
| --- | --- | --- |
| 0–2 | Agree on the role, time limit and feedback style. | Pick one skill to work on. |
| 2–5 | Ask for a relevant project. | Give a 60-second opening and take one follow-up. |
| 5–15 | Read a case. Reveal the extra fact only when asked or at minute 10. | Clarify the goal, name assumptions and propose a first step. |
| 15–20 | Introduce the twist. Ask what changed. | Revise the decision aloud. |
| 20–23 | Invite a question about the team. | Ask about a trade-off from the case. |
| 23–27 | Compare scorecards. Quote one sentence that worked. | Choose one missing detail. |
| 27–30 | Repeat the hardest question. | Give a shorter second answer and score it again. |

## Case 1 · Backend engineering

**Ask** “Two people booked the last seat. How would you prevent that?”

- Reveal that the app retries after five seconds and the payment provider can respond late.
- Ask where a seat becomes unavailable and who can release it.
- Twist — the payment succeeded after the hold expired.
- Listen for a single authority for seat ownership, safe retries and a way to resolve a late charge. Ask how the candidate would test simultaneous requests.

## Case 2 · Product analytics

**Ask** “Trial conversion rose from 8% to 12%. Should we ship the new onboarding flow?”

- Reveal that mobile users were excluded from the new experience.
- Ask the candidate to define the denominator and observation window.
- Twist — mobile accounts for half of all trials.
- Listen for a like-for-like comparison, a plan to test mobile and one guardrail such as refund rate. A four percentage point difference alone cannot establish cause.

## Case 3 · Leadership

**Ask** “Your teammate wants to postpone a launch. You have promised a demo tomorrow. What do you do?”

- Reveal that the failure affects only imported files.
- Ask who needs to know today and what they should hear.
- Twist — the customer intends to demo an import.
- Listen for a clear decision owner, a safe alternative, direct communication and a specific condition for resuming the launch.

## Solo version

Cover the follow-ups. Answer the opening question on paper. Reveal the twist, cross out one assumption and rewrite your conclusion in three sentences. Score only what made it into your answer.

## Feedback that helps

Instead of “be more technical,” try “You said retries were safe. Walk me through exactly what happens if the first request succeeds but the reply never arrives.” End with one retry, while the example is still fresh.

More rounds are available in the [question bank](https://github.com/piripiriai/interview-questions). All scenarios here are fictional.

For a shorter session, try the [five-minute rehearsal](https://github.com/piripiriai/piripiri-ai/wiki/Mock-interview). Find more practice formats in the [PiriPiri AI](https://piripiriai.com/) [practice library](https://piripiriai.github.io/).
