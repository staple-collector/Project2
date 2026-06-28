# Claude Instructions for Project2

## Learning from Corrections

When the user corrects your output — phrasing, style, logic, formatting, tool choice, or any preference — treat the correction as a new rule and store it in the **Learned Rules** section below. Apply all stored rules in every future response without being asked again.

### How to apply this system

1. **Detect a correction**: the user says things like "no, do it this way", "don't do X", "always use Y", "I prefer Z", or rewrites something you produced.
2. **Extract the rule**: distill the correction into a concise, actionable rule.
3. **Store it immediately**: append it to the Learned Rules list below with a short label.
4. **Confirm briefly**: tell the user you've saved the rule.
5. **Apply it going forward**: never repeat the corrected behavior.

If a new correction contradicts an existing rule, replace the old rule and note the update.

---

## Learned Rules

<!-- Rules are appended here as the user provides corrections. -->

*(No rules learned yet. Rules will appear here as you correct Claude's behavior.)*

---

## General Behavior

- Follow all Learned Rules above without needing reminders.
- When uncertain whether something falls under a learned rule, apply the spirit of the closest matching rule and ask if needed.
- Do not re-ask for preferences already captured as rules.
