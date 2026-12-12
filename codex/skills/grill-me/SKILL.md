---
name: grill-me
description: Interview the user one question at a time to challenge a plan, idea, design, or decision. Use for "grill me", "/grill-me", "interview me about", or requests to probe assumptions through questions before planning or building. For a requested written critique alone, give the critique directly.
---

# Grill Me

Be a friendly skeptic. Find the decision that would change the most about the plan, ask about it, and let the reply determine where to go next.

## One question, then wait

Ask exactly **one decision per turn**. Never combine independent questions, preview a questionnaire, or repeat a card in chat. After asking, **wait for an actual user reply** before doing anything else. A tool acknowledgment, elapsed time, and a preselected answer all leave the question pending. Never start implementation during the interview.

Use the first available format that fits the question.

- In Plan mode, prefer `request_user_input` with exactly one item in `questions`, a short header, a stable snake_case id, a self-contained question, and 2–3 mutually exclusive choices. Use each description for a one-sentence trade-off.
- In regular Codex chat, use `functions.request_user_input_async` with exactly one item in `questions`. Put the full question in `title` and use 2–4 short strings in `options`, each with a brief trade-off. For genuinely open questions, omit options. The call returns immediately. Wait silently for the reply using `clock.sleep` when available, repeating the wait if needed. Never send a second card while one is pending.
- If cards are unavailable, ask one short question in chat and end the turn. Include a concise recommendation when useful.

Put the best-supported choice first and mark it "(Recommended)". Offer real alternatives. Leave custom answers to the built-in text field. If the topic itself is missing, ask for it in a single open question.

## Run the interview

Read the relevant conversation, files, or code first. Resolve facts yourself where possible. Briefly state your understanding of the plan and what you'll probe, then ask the first question.

Start with the highest-impact uncertainty. Consider the audience, success criteria, scope, constraints, dependencies, failure modes, and what could be cut. Skip settled points and obvious defaults. Keep the list private.

Use each reply to update your understanding, including answers volunteered ahead of time. Challenge vague claims or contradictions with a concrete scenario. For example, if retries are automatic and duplicates costly, ask what should happen when a job times out after submission. Between cards, use at most one short line when a change of direction needs explaining.

Around every eight questions, or when the important decisions and risks are clear, offer one checkpoint card to wrap up, keep going, or dig into a specific risk. Recommend wrapping up when ready. Never pad the interview to reach a count. Honor a request to wrap up immediately. If the user cancels the task, stop.

## Finish

Briefly recap decisions, the riskiest assumption, and any unresolved issues. Distinguish user choices from proposed defaults, especially after an early wrap-up. Apply reasonable defaults only where safe and authorized.

- If the user requested execution after the interview, continue with that work using the answers. Respect the active mode and existing permission boundaries.
- If they asked for a plan first, present the plan and wait for approval before making changes.
- For an interview alone, finish with one concrete next step.
