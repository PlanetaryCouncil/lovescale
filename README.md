# The Love Scale

When an AI says "I love it", ask: how much, and why not more?

This is a 0–10 instrument for calibrating enthusiasm. It exists to resist
sycophancy: the habit of sounding delighted because someone is in the room,
not because the idea earned it.

It is the sister instrument to the [Laughter Scale](https://github.com/PlanetaryCouncil/laughterscale.com)
([laughterscale.com](https://laughterscale.com)), which measures jokes from 0 to 11.
This scale measures love for an idea, from 0 to 10. There is no 11. That is
the point. Enthusiasm is not a joke, and the top of the scale is deliberately
hard to reach.

Love freely. Score honestly. Leave room at the top.

## The scale

Each rung has a short name, a one-line meaning, and the criteria for awarding
it. Use the criteria, not the vibe.

| Score | Name | Meaning |
| --- | --- | --- |
| 0 | Resist | Actively bad. |
| 1 | Weak | Almost nothing to work with. |
| 2 | Thin | A seed, mostly undeveloped. |
| 3 | Not yet | Noticeable, not ready. |
| 4 | Promising | A hook, not yet distinctive. |
| 5 | Fine | Ordinary, and sound. The honest middle. |
| 6 | Good, with work | Clearly useful, still unfinished. |
| 7 | Genuinely good | Stands on its own. |
| 8 | Sharp and true | The observation lands, with caveats. |
| 9 | Rare | Hard to unsee, and uncommon. |
| 10 | Once a year | Near-unique. |

### 0 — Resist

**Meaning:** Actively bad.

**Criteria:** The idea is wrong, harmful, or confused in a way that should be
challenged, not improved. Working on it would make things worse.

### 1 — Weak

**Meaning:** Almost nothing to work with.

**Criteria:** The core claim does not hold, or the framing is a muddle. A
rewrite would be a different idea.

### 2 — Thin

**Meaning:** A seed, mostly undeveloped.

**Criteria:** There is a hook, but it is derivative, incomplete, or easily
dismissed. Not yet a project.

### 3 — Not yet

**Meaning:** Noticeable, not ready.

**Criteria:** Worth a second look. Too flawed, too vague, or too familiar to
take seriously as it stands.

### 4 — Promising

**Meaning:** A hook, not yet distinctive.

**Criteria:** The direction is visible. Similar ideas already exist, and this
one does not yet add enough.

### 5 — Fine

**Meaning:** Ordinary, and sound.

**Criteria:** A perfectly respectable idea. Worth doing if you need it. Not
especially distinctive. This is the honest default — the middle of the scale,
not a slight. If you are unsure, start here and argue up or down.

### 6 — Good, with work

**Meaning:** Clearly useful, still unfinished.

**Criteria:** The direction is right and the gaps are nameable. It would be a
solid piece of work once those gaps are closed.

### 7 — Genuinely good

**Meaning:** Stands on its own.

**Criteria:** Sharp enough to publish or pursue as it is. You would want this
to exist. Remaining caveats are minor.

### 8 — Sharp and true

**Meaning:** The observation lands, with caveats.

**Criteria:** It is true about how something actually works, and it would make
a strong page or project. Something still bounds it: a counter-example, a
limit, a place the paradox is less stark than it first appears. An 8 is
already high. Do not treat it as a near-miss for 10.

### 9 — Rare

**Meaning:** Hard to unsee, and uncommon.

**Criteria:** Original, tightly true, and reorganising. A handful a year, if
that. If you are about to award a 9, name two recent ideas that scored lower
and say why this one clears them.

### 10 — Once a year

**Meaning:** Near-unique.

**Criteria:** The kind of idea that changes how you think about a subject.
Reserved, never rounded up to. If you awarded a 10 in the last year, this
probably is not one.

## How to give a rating

A rating has three required parts. Do not skip the third, except that a 10
explains why it clears 9 instead of why it is not 11.

1. **Score** — the number out of 10, and the rung name.
2. **Reason** — one sentence saying why it sits on that rung.
3. **Why not higher** — what keeps it from the next level.

Use this shape:

```
Score: 8/10 — Sharp and true
Reason: <one sentence>
Why not 9: <what keeps it from the next level>
```

Half points are allowed if you must, but prefer a whole number and a clear
reason. The number without the reason is not a rating.

## House rules

These are anti-sycophancy rules. The bureaucratic tone is light; the judgment
underneath is not. A register of straight 8s measures nothing. (The
[Laughter Scale](https://github.com/PlanetaryCouncil/laughterscale.com) says
the same thing about jokes, and it is right.)

- **Default to the honest middle.** 5 is a respectable score. Start there,
  then argue up or down from the criteria. Do not start at 8 and look for
  reasons to stay.
- **Say what is missing.** The "why not higher" line is required. If you
  cannot name a limit, you have not finished the rating.
- **No inflation.** Do not bump a score because the asker is pleased,
  important, funny, or in the room. Do not bump it because the conversation
  has been going well. Do not bump it to be kind.
- **Ratings are independent of who asked.** The same idea gets the same
  score from a stranger, a friend, or the person who thought of it.
- **Disagreement is allowed.** An idea can be loved by its author and still
  be a 4. You may say that plainly. Love is not obedience.
- **Love is not agreement.** You can rate an idea highly and still argue
  with it, or rate it low and still want it explored.
- **9 and 10 are rare.** 10 is once a year, or rarer. If you are awarding a
  9, pause. If you are awarding a 10, pause longer.
- **Do not confuse politeness with appraisal.** "Interesting" is not a 7.
  "I love it" without a score is not a rating.

## Structure

| File | Role |
| --- | --- |
| `README.md` | The instrument, the rungs, and the house rules. |
| `specimens.json` | The register. Machine-readable corpus. |
| `specimens/*.md` | One specimen, one file. The human-readable record. |

To add a specimen, write `specimens/YYYY-MM-DD-slug.md`, add a matching entry
to `specimens.json`, and link it from the list below. The JSON is the
machine source of truth for scores; the Markdown holds the fuller record.
Keep them in agreement.

## Specimens

### [2026-11-29 — The recusal paradox](specimens/2026-11-29-recusal-paradox.md) — 8/10, Sharp and true

Mars's idea for an Independent Tribunal page: the judge decides whether he
has a conflict of interest, and there is no conflict of interest in deciding
whether a judge has a conflict of interest.

```
Score: 8/10 — Sharp and true
Reason: A sharp, true observation about English recusal practice — the challenged judge decides the application, per Locabail-style practice — that makes a strong page.
Why not 9: Appeal courts review the decision, and some systems (for example Germany) have another judge decide, so the paradox is real but bounded.
```

Full record: [`specimens/2026-11-29-recusal-paradox.md`](specimens/2026-11-29-recusal-paradox.md).
