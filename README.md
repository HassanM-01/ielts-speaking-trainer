# IELTS Speaking Trainer

A voice app that runs a full IELTS Speaking practice test, then grades it and explains the score in Spanish.

I built it with Claude Code for a friend, a nurse whose first language is Spanish. Claude Code wrote the code from a written plan (`SPEC.md`). I made the decisions, and tested each step by talking to the app before moving on to the next one.

## What it does

1. An examiner's voice asks the questions and the app listens. No clicks are needed between turns.
2. Parts 1 and 2 follow a script, like the real test. In Part 3, Claude asks follow-up questions based on the answer.
3. Claude grades the transcript against the official IELTS speaking descriptors. It has to quote evidence before it gives each score.
4. The results show what to fix, two answers rewritten one step up, and words to save.
5. Past sessions are kept, with a chart of full-test scores.

## How I knew the grading was working

I took the test twice: once as myself, and once as a much weaker speaker.

| Test | Before the fix | After the fix |
|---|---|---|
| Me, a fluent speaker | 7.0, too low | 8.0 |
| Me, as a weaker speaker | Not run | 4.0 |

The first score was too low because the grader counted speech-to-text mistakes as grammar mistakes. It quoted "This facial expressions" as a grammar error, although I had said "His".

I changed the grading instructions in three ways:
- Check whether the speech-to-text could have caused an error before counting it.
- Weigh errors against how much was said, and separate one-off slips from repeated ones.
- Treat phrases like "you know" as normal speech unless they replace content.

Then I graded the same saved test again. The second test checked that the fix hadn't made the grader too generous.

This is two tests by one person, not a formal study. The score leaves out pronunciation, because the grader only sees text.

## Choices worth a look

- **The exam never waits on the AI.** Every model call during the exam has a deadline and a scripted question to fall back on (`src/session/part3.ts`).
- **It starts Part 3 replies early.** A request goes out after one second of silence and is cancelled if the person keeps talking.
- **Knowing when someone has finished.** Pausing after "because" doesn't end the turn (`src/session/endpointing.ts`).
- **Keys stay on the server.** The browser never gets the Claude or database key. A sign-in phrase and a daily limit control the cost.
- **It keeps working if the database is down.** The finished test stays in the browser until it can be saved.

## What isn't built yet

- The NCLEX clinical mode
- Difficulty levels and the help panel
- Quick five-minute practice

`SPEC.md` describes the full plan, including these.

## Built with

TypeScript, React, Vite and Tailwind. Vercel functions, Supabase, the Claude API and the browser's own speech recognition and voices.

## Run it

You need Node.js, Microsoft Edge or Chrome, a Claude API key and a Vercel project. A Supabase project is needed for saved history.

```
npm install
npm test
npm run dev
```

Set these in Vercel, or in a local `.env.local` file that you never commit:

`ANTHROPIC_API_KEY`, `EXAMINER_MODEL`, `GRADE_MODEL`, `APP_PASSPHRASE`, `SESSION_SECRET`, `DAILY_SESSION_CAP`, `SUPABASE_URL`, `SUPABASE_SECRET_KEY`, `CRON_SECRET`

Run `supabase/migrations/0001_init.sql` in Supabase. To use grading, add the official descriptors to `api/prompts/ielts-descriptors.md`.

This copy leaves out my friend's details, my working notes and the earlier commit history.
