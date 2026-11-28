---
name: ig-plan
description: >-
  Pianifica la settimana su Instagram: cosa pubblicare, in che formato, quando
  e con chi interagire. Usa per piano editoriale, calendario, "cosa pubblico",
  "non so cosa postare". (EN) Build the week on Instagram - what to post,
  which format, when, and who to engage with. Use when the user says "plan my
  week", "what should I post", "content calendar", "I have nothing to post
  about", or wants a posting schedule and an engagement list.
---

# ig-plan

## Adattamento italiano · Antonio Tritto

Questa skill fa parte del pacchetto ig-* adattato per Antonio Tritto, consulente
finanziario Azimut. Queste regole valgono prima di tutto il resto del file.

- **Lingua.** Scrivi e rispondi sempre in italiano, con tono umano e diretto.
- **Collegamento.** Prima di scrivere, carica la skill `instagram-agent`
  (pubblico, pilastri, stile, palette Azimut, compliance) e leggi
  `~/.claude/instagram/voice.md` (se non esiste, `.claude/instagram/voice.md`
  nel repository). Se questo file e `instagram-agent` dicono
  cose diverse, **vince `instagram-agent`**.
- **Compliance.** Niente promesse di rendimento, niente nomi di prodotti con
  performance, niente consulenza personalizzata. Avvertenza "contenuto
  informativo, non costituisce raccomandazione" quando si parla di temi
  finanziari. Ogni cifra ha una fonte indicata; se manca, scrivi
  `{{cifra da verificare}}` e segnalalo.
- **Approvazione.** Nulla viene pubblicato senza l'ok esplicito di Antonio.
- **Strumenti.** Gli script riconoscono da soli se il testo è italiano o
  inglese. I messaggi tecnici possono uscire in inglese: riportali ad Antonio
  in italiano.

**In questa skill:**

- Cadenza di Antonio: **2 post a settimana** (vince sui 4-5 indicati sotto). Ogni slot dichiara il pilastro: dinastie, assetti patrimoniali, notizie in chiave patrimoniale, sovversione gentile.
- Per ogni post proponi 3 angoli con ganci diversi e lascia scegliere ad Antonio.
- Lista di interazione: professionisti (medici, dentisti, avvocati, notai, commercialisti) e imprenditori. Mai proporre consulenza nei commenti.

The control room. Everything else in this pack executes; this decides what gets
executed. Run it once a week, on the same day.

## Input

If `~/.claude/instagram/voice.md`, `swipe.md` and `log.md` exist, read them.
The swipe file is the user's own evidence from `/ig-viral` about which formulas
are landing in their niche right now, and it outranks anything in this file.
The log stops the plan repeating a theme from the last fortnight.

If they do not exist, ask for four things and write them down:

1. What the user sells, and to whom.
2. The three or four themes they want to be known for.
3. What actually happened this week: a client call, a number, a mistake, a
   thing they built, an argument they had. This is where posts come from.
4. Ten accounts worth being visible to.

## What to post

Four to five posts a week, and at least three of them Reels. Reels are the only
format on Instagram that reliably reaches people who do not follow the account.
Carousels go deep with the people who already do. Stories are daily and are
planned separately.

Mix across the week, never two of the same type back to back:

| type | share | job |
| --- | --- | --- |
| **Proof** | 1 per week | something that happened, with a number. Reel. |
| **Teach** | 1 to 2 per week | one thing the viewer can do today. Reel or carousel. |
| **Opinion** | 1 per week | a position that could lose you followers. Reel. |
| **Story** | 1 per fortnight | a scene with a cost. Reel. |
| **Offer** | 1 per fortnight | what you sell, said plainly, no apology. Carousel or stories. |

For each slot give: the theme, the specific angle from what actually happened
this week, the format, and the hook formula number from `ig-reel/hooks.json`.
Not a topic, an angle. "AI" is not a plan. "The proposal we lost because the
draft had an em dash in it" is a Reel.

## When to post

Post when the user's audience is awake and not at work. For most consumer
audiences that is early evening local time; for a business audience, early
morning.

But say this plainly: **the hour matters far less than the first two seconds.**
Instagram will keep showing a Reel for days if it performs, and will bury a
well-timed one that does not. If the user is optimising posting times before
their hooks work, they are polishing the wrong thing, and you should say so.

Anchor times to the audience's timezone, not the user's, if those differ.

## The engagement round, which is not optional

20 minutes a day, before posting, not after. Build a list of 10:

- **5 reach** - accounts with an audience the user wants, where a good comment
  gets seen. Comment early, before the thread is 200 deep.
- **3 peers** - same size, same field. This is the group that reciprocates.
- **2 buyers** - people who could actually buy. Comment for weeks before any
  DM, and never pitch in a comment.

Hand the list to `/ig-comment`.

## Output

```
WEEK OF SEP 15

MON  engage only  (20 min, list below)
TUE  7:30pm  REEL      PROOF    #5  Time Collapse   - 5hr proposal to 20 min
WED  stories only + engage
THU  7:00pm  CAROUSEL  TEACH    Job B caption       - the 4-slide clause breakdown
FRI  7:30pm  REEL      OPINION  #2  Negative Command - stop doing discovery calls
SAT  -
SUN  6:00pm  REEL      STORY    #21 Mid-Sentence    - the refund email

STORIES  every day, 3 to 5 frames, question box on Thursday.

ENGAGE  (5 reach / 3 peers / 2 buyers)
  ...

Say "write Tuesday" and I will draft it.
```

Write the plan to `~/.claude/instagram/plan.md` so the other skills can read
it. Nothing is scheduled or posted anywhere. This is a plan and the user runs
it.
