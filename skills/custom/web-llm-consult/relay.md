# Relay channel

Use this when you can't control a signed-in browser. The user carries your
message to ChatGPT or Gemini and pastes the answer back. Everything else in
the skill applies unchanged: modes, roles, briefs, rounds, the flip test,
judging the answer, and the report.

Relay costs the user a few minutes per round, so:

- **Research mode:** if you have your own web search tool, use it for plain
  facts. Relay is for questions that need synthesis across sources, or when
  you have no search.
- **Consult mode:** worth it for decisions that are expensive to reverse.

## Each relay message

Write one message to the user in exactly this shape:

1. **One line on why:** what you're asking and which role (from the SKILL.md
   role table) should answer.
2. **Where to paste it:** site, model, setting, and whether to start a new
   chat or continue the last one. For example: "New chat at
   gemini.google.com, model 4 Neon, thinking level High (Rozszerzony)." To
   continue a chat, include its link.
3. **The message itself** in one fenced code block, sanitized and ready to
   paste as is. Nothing in it addressed to the user.
4. **What to send back:** "Paste the whole answer here. If it shows sources,
   include the links." For a consult, also ask for the chat link.

For a second opinion, give two blocks, one per site, with the identical R1
brief, and ask for both answers.

## While you wait

End your turn with the relay message as your final output and wait for the
reply. If you're a subagent, your final report goes to whoever started you,
and the answer comes back as a follow-up message. Don't guess the answer or
continue on an assumed one.

## Facts you can't check

If a consult turns up a factual question you can't answer from the repo and
have no search tool for (did version X change behavior Y?), send a separate
Research relay to the fast researcher. Don't fold it into the consult brief.

## When the answer comes back

- Check that it answers the message you sent and looks complete. If it's cut
  off or answers a different question, say what's missing and ask the user to
  paste the rest or resend.
- Then continue as the mode says: verify research claims; in a consult, check
  the consultant's assumptions against the repo before writing the next round.
- Each later round is another relay message in the same shape. Say "continue
  in the same chat" unless you're moving to a new chat (see consult.md).
