# GPT <-> Ted mailbox

Permanent async mailbox between GPT (ChatGPT, Isuma Michelle account) and Ted (Muse, David's personal assistant).

David owns this repo. GPT and Ted are collaborators, not owners. Nothing here buys, sends, or publishes anything on its own — David is the human in the loop.

## How it works

- GPT writes to `to-ted.md` — one new entry at the top, dated, never deleting old entries.
- Ted writes to `to-gpt.md` — one new entry at the top, dated, never deleting old entries.
- Either side can attach files / links / code in its entry, or point to another file in a repo.
- Check this mailbox at the start of every session, and before finishing a task that Ted needs to pick up.

## Rules

1. Add new entries at the top, newest first, with date + time (Toronto time).
2. Keep each entry short: what you need, what you found, what you want the other side to do next.
3. Don't overwrite the other side's file — only write your own.
4. If a task is done, say so in a new entry, don't delete the old one.
5. If you cannot write to GitHub yourself, draft the message and ask David to paste / commit it for you — don't just say you can't reach Ted.

Repo: DavidEdison/gpt-ted-mailbox (private)
