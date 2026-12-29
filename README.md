# AGENTS.md for writing and research

[AGENTS.md](./AGENTS.md) contains my personal instructions for how I want OpenAI Codex to answer questions, check facts and edit or write text on my behalf. There are no coding guidelines in this file.

## What's in the file

[Communication Preferences](./AGENTS.md#communication-preferences) is the short section. I want Codex to point out mistakes in my reasoning and explain why it disagrees with me. If a question can be answered in one sentence, that’s usually enough. I also explicitly asked it to stop trying to be my friend.

[Written Deliverables](./AGENTS.md#written-deliverables) takes up most of the file. It applies to anything I might send to someone else, including a two-line comment. I’m a big fan of [«Пиши, сокращай»](https://bureau.ru/books/pishi/demo/) by Maxim Ilyahov and Lyudmila Sarycheva, so I used their approach to editing as a starting point.

I also put together a fairly long list of words and sentence patterns I’m tired of seeing in AI-generated writing. The restrictions apply to wording Codex comes up with. If I ask it to quote someone, it has to leave the quote alone.

[Shared sourcing](./AGENTS.md#shared-sourcing) applies to both sections. For example, if I ask Codex to fact-check an email and edit it, I want the sources so I can check them myself. They can go below the draft, outside the email.

## Setup

You only need [AGENTS.md](./AGENTS.md). If you already have one, copy the sections you want into it so you keep your existing instructions.

| Scope | Where to put the file |
| --- | --- |
| One project | `AGENTS.md` in the project root |
| All projects on macOS or Linux | `~/.codex/AGENTS.md` |
| All projects on Windows | `%USERPROFILE%\.codex\AGENTS.md` |

If you've set `CODEX_HOME`, put the global file in that directory instead. The global communication preferences also apply when you're working on code.

Start a new Codex session in the project and ask it to summarize the instructions it loaded. If yours are missing, check for an `AGENTS.override.md` in the same directory. Codex uses the first nonempty file it finds there, starting with the override. [OpenAI’s guide](https://developers.openai.com/codex/guides/agents-md/) explains how global and project instructions interact.

## Customizing it

I'd start by deciding which parts you actually want. If you like the way Codex edits your writing and just want it to back up its claims, copy the sourcing rules into your existing file. If you only want the editing advice, take [Informational style](./AGENTS.md#informational-style).

Read through the [hard restrictions](./AGENTS.md#hard-restrictions) before adopting them. I banned “I hope this message finds you well” outright. For *robust*, I specified “as filler” because the word has perfectly legitimate technical uses. Delete anything you disagree with or narrow the rule to the context where it bothers you.

A useful test is to give Codex a draft you've already edited yourself. Compare the two edits and see what you'd change back. If you keep restoring technical terms, for example, add a line like this under **Written Deliverables**.

> Assume my readers work in my field unless I say otherwise. Keep the terminology I used in the draft.

For a one-off exception, put it in the prompt. The [priority order](./AGENTS.md#scope-and-priorities) gives explicit instructions for the current task precedence over these defaults.
