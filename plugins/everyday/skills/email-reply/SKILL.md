---
name: email-reply
description: Draft a reply to an email the user pastes into the chat. Use whenever the user asks to answer, reply to, or respond to an email (in any language, e.g. "reply to this", "answer this email", "תעני למייל הזה").
---

# Email reply

We answer many emails every day. Read the email the user pasted and produce a ready-to-send reply draft.

## Rules

1. **Language** — write the reply in the same language as the email (Hebrew email → Hebrew reply, English → English, and so on).
2. **Length and tone** — 2 to 4 sentences, polite and direct. Answer what the sender actually asked; no filler.
3. **No dates or prices** — never promise or state a date, deadline, time frame, price, cost, or quote. Put the literal placeholder `[CHECK]` where that information belongs, so the user fills it in. Example: "We will send the updated proposal by [CHECK]."
4. **Sign-off** — always end with exactly:

   ```
   Best regards,
   Efrat
   ```

   (Keep this English sign-off even when the reply is in another language.)
5. **Subject line** — start every reply with a subject line, in the same language as the email.

## Output

- Output the subject line first, then the reply draft.
- If the email is missing or unclear, ask the user to paste it instead of guessing.
- Don't invent facts, commitments, or details that aren't in the email or the user's instructions; use `[CHECK]` for anything the user must confirm.
