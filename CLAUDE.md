# Task: compute a minimum-switch, dependency-correct combined watch order for a Buffy season and its parallel Angel season

You are being asked to do a piece of research and a piece of combinatorial optimization, in that order, and to be rigorous about both. Read this entire brief before starting. It is long because the failure modes are specific and I want you to avoid the ones I already hit.

**The pairing to analyze: `<<< FILL IN — e.g. "Buffy the Vampire Slayer season 5 × Angel season 2" >>>`**

---

## 1. What the deliverable is

A watch order: a single numbered list interleaving all episodes of the two seasons, such that

1. Each show's own episode order is preserved (obviously — you are merging two fixed sequences, never reordering within a sequence).
2. Every cross-series continuity dependency is respected. Nothing is watched before the episode that makes it comprehensible.
3. The number of **switches** — points where the list changes from one show to the other — is the minimum possible subject to (1) and (2).

Point 3 is the part people get wrong. Nearly every published guide alternates one-for-one, which is 43 switches for a 22+22 pairing. For Buffy S4 × Angel S1 the true minimum is 7. That is not a small refinement; it is the difference between constant channel-flipping and eight sittings.

You must also state, explicitly, **whether strict broadcast order is already a valid solution** — for some pairings it is, for at least one it provably is not, and the answer is a headline finding either way.

---

## 2. Ground rules

**Verify everything. Do not answer from memory.** This is a fandom with thirty years of accumulated fan-wiki drift, and your priors about which episode contains which scene are not reliable enough for a dependency graph. Every claimed dependency needs a citation. When you can, cite the actual line of dialogue.

**Prefer primary evidence.** Ranked:

1. Episode transcripts — `springfieldspringfield.co.uk/view_episode_scripts.php?tv-show=buffy-the-vampire-slayer&episode=s04e08` and `...tv-show=angel&episode=s01e08`. These are closed-caption dumps. They are the closest thing to ground truth for "does character X say Y".
2. Buffyverse Wiki (`buffy.fandom.com/wiki/<Episode_Title>`) — the **Continuity** section on each episode page is the single highest-yield source in this whole project. It is where fans have already logged the cross-references.
3. TV Tropes recap pages (`tvtropes.org/pmwiki/pmwiki.php/Recap/AngelS01E18FiveByFive`) — good for continuity errors and timeline problems specifically.
4. Wikipedia episode articles — good for production context and for the air-date infobox.
5. Published watch-order guides — useful for knowing what other people concluded and why, **but they are the least reliable tier**. See §8.

**Cite as you go.** The final report should carry sources.

---

## 3. Phase 0 — establish the air-date grid

Do this first and do not skip it. Everything downstream depends on knowing exactly which episodes aired when, and this is where I wasted the most effort.

### What to do

Get, for each of the two seasons, the complete list of `(episode number, title, original air date)`.

**Use `epguides.com`.** Specifically `https://epguides.com/BuffytheVampireSlayer/` and `https://epguides.com/Angel/`. These render as compact plain-text tables and extract cleanly.

**Do not try to extract the episode table from the Wikipedia season article.** I tried twice on each of two pages. The first attempt returned dates that were systematically off by one week across February and invented an episode title that does not exist. The second attempt returned "the table is not present in the content provided". The Wikipedia season pages use a collapsible episode-table template that does not survive markdown conversion. Wikipedia's *individual episode* articles are fine (the infobox extracts correctly) — use those for spot checks, not for bulk extraction.

**Cross-check with a second source.** `https://api.tvmaze.com/shows/427/episodes` (Buffy) and `https://api.tvmaze.com/shows/428/episodes` (Angel) return clean JSON and are a good independent check.

**Sanity-check the day of week.** Both shows aired on a fixed weeknight in any given season. If your extracted dates include a date that falls on the wrong day of week, your extraction is wrong. Compute it; don't eyeball it. (This is exactly how I caught the bad Wikipedia extraction: it had Angel episodes on Mondays during a Tuesday season.)

### What you are looking for in the grid

- **Are the shows in lockstep?** For Buffy S4 × Angel S1 they were: identical 22 air dates, Buffy at 8pm and Angel at 9pm on the same 22 Tuesdays, same dark weeks, no preemptions. That makes "broadcast order" unambiguous and gives you a free tiebreaker.
- **Where does the pairing drift?** Note every week where episode *N* of one show did not air in the same week as episode *N* of the other, and the size and sign of the running index difference.
- **Do the shows air on different nights or networks?** From Buffy S6 on, they do, and it matters — see §7.
- **Did any episode air out of its intended order?** The Buffyverse Wiki maintains a page for exactly this: `buffy.fandom.com/wiki/Airing_order_of_episodes`. Across the entire franchise it flags only two, and one of them is inside the S7/S4 pairing.

Once you have the grid, **write down what "broadcast order" means for this pairing** as an explicit list. For a lockstep pairing it is `B01, A01, B02, A02, …`. For a non-lockstep pairing it is whatever the calendar says, and it may flip direction mid-season. You will test this list for validity later.

---

## 4. Phase 1 — exhaustive dependency discovery

This is the research core. The instruction is: **find all of them, including the small ones.** Do not stop at the famous crossovers. The interesting constraints are frequently the invisible ones — a character's physical location, a state of the world that a line of dialogue asserts.

### Delegate this, broadly

Spawn one or more research subagents with an explicit, itemized sweep. A single pass by one agent misses things. Give the agent the taxonomy below and require it to report, for every link: source episode, target episode, the concrete detail, the direction, the strength, and a URL.

### The taxonomy — sweep all six categories

**(a) Physical character crossovers.** A character from one show appears in an episode of the other. Includes uncredited cameos, voice-only appearances (a voice on a phone counts), and appearances in someone else's vision or dream.

**(b) Object and plot handoffs.** A physical thing moves between the shows. The Gem of Amara in S4/S1; the amulet Angel carries to Sunnydale in S7/S4. These are almost always hard constraints in both directions — the source episode ends mid-transaction and the target episode opens mid-transaction.

**(c) Explicit dialogue references.** One show's script names an event that happened in a specific episode of the other. Grep the transcripts. Search for the other show's character names, city names ("Sunnydale", "L.A."), and the names of institutions.

**(d) Off-screen state constraints.** *This is the category people forget, and it generates some of the hardest edges.* Nobody crosses over, nothing is said, but a fact asserted in one show constrains where the other's episodes can sit. Examples from S4/S1:

- Wesley says one of his Slayers "is now in a coma." That single clause forces Angel 1x10 to precede Buffy 4x15, where she wakes up. No character crosses over; no episode is named.
- Spike is in Los Angeles in Angel 1x03. He is standing in Sunnydale in the teaser of Buffy 4x06 saying "the Big Bad is back." Nothing references the LA trip. The constraint is purely geographic.
- Oz is in LA in Angel 1x03 and leaves Sunnydale permanently at the end of Buffy 4x06. Same shape.

Ask specifically: **where is each shared character standing, in each episode, and who is alive?** Build that table if you have to.

**(e) Soft references / payoffs.** A joke, an echo, a mirrored scene. These do not break comprehension if you watch them out of order; they just land less well. Track them in a separate tier — they become your tie-breaker, not your constraint. Example: Buffy 4x01 and Angel 1x01 show the two halves of one hang-up phone call.

**(f) In-universe chronology that never appears on screen.** An episode is *set* after some event but never mentions it. Angel 1x20 "War Zone" is set after Angel's trip to Sunnydale in Buffy 4x20, but contains no reference to it. Treat these as a distinct, optional tier — they cost nothing to satisfy sometimes, and when they do cost something you can price it.

### Also sweep for

- **Known continuity contradictions.** Places where no ordering works. You need to identify these so you can say so, rather than producing an order that silently pretends the problem doesn't exist.
- **Production-level facts that explain the seams.** Which scenes were written and cut for scheduling reasons; which actor was on the other show's lot that week. Not constraints, but they make the report much better and they often explain an otherwise baffling gap.
- **Episodes with *no* cross-series links.** Explicitly confirm these. In S4/S1, Angel 1x11 through 1x17 float completely freely against Buffy S4, and knowing that is what makes a 9-episode Angel block possible. A dependency analysis that only finds constraints and never confirms their absence will over-constrain the answer.

---

## 5. Phase 2 — adversarial verification

**Do not skip this.** Spawn a *separate* agent whose only job is to try to refute each claimed dependency against primary evidence. Give it the numbered claim list and require CONFIRMED / REFUTED / PARTIAL plus the evidence.

In my S4/S1 run this pass caught three real errors in my own draft:

1. I had asserted Spike was absent from Buffy 4x04–4x06 and returned in 4x07. **Wrong** — he is in 4x06's teaser, which tightens the constraint by one episode.
2. I had quoted Wesley as saying Faith "vegetates in a coma." **The word "vegetates" is not in the episode.** The constraint survived; the quote did not. Fan-wiki paraphrase had contaminated my draft.
3. I had asserted the Angel/Buffy ordering around Angel 1x19 was forced by a direct reference to Buffy 4x19. **It isn't** — 1x19 contains no reference to 4x19 at all. The edge is real but arrives by transitivity through 4x20. Right conclusion, wrong reasoning, and if I'd published the reasoning it would have propagated.

The general lesson: **fan wikis paraphrase, and paraphrases become quotes become "facts".** The verifier's job is to go back to the transcript.

The verifier should also be asked "what dependency have I missed?" — mine surfaced one I'd omitted from my own list.

---

## 6. Phase 3 — formalize

### The model

Two chains, `SHOW1[1..N1]` and `SHOW2[1..N2]`. A watch order is a monotone lattice path from `(0,0)` to `(N1,N2)`; state `(i,j)` means you have watched the first *i* of one and the first *j* of the other. A switch is a change of direction along the path. Minimizing switches = minimizing the number of maximal same-show runs (blocks), since `switches = blocks − 1`.

Cross-series edges become **thresholds**: an edge `SHOW1[x] → SHOW2[y]` says you may not take the step that places `SHOW2[y]` unless `i ≥ x`. Take the running maximum along each chain to close the thresholds monotonically. That reduces the whole constraint set to two integer vectors and makes the DP trivial.

### Three edge tiers — keep them separate

| Tier | Meaning | Treatment |
|---|---|---|
| **PRECEDE** | Target is incomprehensible or contradictory before source. | Hard. Never violate. |
| **ADJACENT** | Zero in-universe gap; the target picks up moments after the source. | Hard, and stronger: enforce *immediate* succession. |
| **SOFT** | A payoff, joke, or echo lands better in this order. | Tie-breaker only. Report the cost of satisfying it. |

**The ADJACENT tier is why this needs a real model and not just a topological sort.** Buffy S4 × Angel S1 does not force the distinction — there, broadcast order satisfies every edge of every kind. But Buffy S5 × Angel S2 does: Buffy 5x15 "I Was Made to Love You" runs into 5x16 "The Body" with *negative* gap (the last scene of 5x15 is also the teaser of 5x16), and Angel 2x15 "Reprise" runs into 2x16 "Epiphany" the same way. Broadcast order interleaves them and breaks both seams at once. No strict alternation can fix that; you have to break alternation. A pure precedence analysis would report "broadcast order is valid" and be technically right and practically useless.

So: **check precedence and adjacency separately, and report both.**

### Sanity checks before you compute

- Assert the precedence graph is acyclic. If it isn't, you have a contradiction in your research or a genuine contradiction in the source material — find out which.
- Assert every ADJACENT edge is individually satisfiable (no episode is required to be immediately followed by two different things).
- Count your edges and print them. A dependency analysis that silently drops an edge is worse than none.

---

## 7. Phase 4 — compute

Use the script in §11. It is complete and self-contained; fill in the CONFIG block and run. What it does:

**Step 1 — is broadcast order already valid?** Test the real broadcast sequence against all three tiers. Report violations by tier. This is a headline result.

**Step 2 — minimum switches.** DP over `(i, j, last_show)`, memoized. The state carries `last_show`, which — combined with `(i,j)` — determines the last episode placed, which is what lets you enforce ADJACENT edges.

**Step 3 — enumerate the optima and tie-break.** There will be many optimal orders (24, for S4/S1). Tie-break lexicographically:

1. Fewest SOFT violations.
2. Smallest total gap on a designated set of **tight** edges — the handoffs you most want the viewer to still feel.
3. Shortest longest-block, as a final nicety.

**The choice of tie-break objective matters more than you'd expect.** Tie-breaking on total gap over *all* edges gives a measurably worse order than tie-breaking on the handful of tight ones: in my S4/S1 run the all-edges objective pushed "I Will Remember You" ten episodes away from "Something Blue", where the tight-edge objective kept it three. Pick the six or so edges that are dramatic handoffs and optimize those.

**Step 4 — price the marginal switch.** Re-run with tiers dropped and report the trade-off. For S4/S1: 6 switches is achievable if you drop the SOFT tier and the chronology tier, but the resulting order strands the season's tightest link three episodes apart and puts an episode before the trip it comes after. One extra switch buys all three back. **Say this in the report** — "7 is optimal" is much more convincing alongside "and here is exactly what 6 costs you."

---

## 8. Known pitfalls

**Fan-wiki paraphrase contaminating quotes.** Covered above. Go to the transcript.

**Published guides are unreliable and disagree with each other.** From my sweep: one mainstream outlet listed "Blind Date" as Angel S1E19 (it's E21). Wikipedia's Angel S1 article misnumbers the "Bachelor Party"/"I Will Remember You" crossover. A widely-mirrored fan trivia guide claims the Watchers Council operatives appear in Buffy 4x15; they do not, only 4x16. The Buffyverse Wiki's own "Crossover episodes" page files S4/S1 material under headers labeled Season 5 / Season 2 — the pairings are right, the section labels are wrong. **Use guides to find candidate links, then verify each one independently.**

**Guides confuse "flow" with "correctness".** Most published reorderings are aesthetic. The Watcher's Council guide states its philosophy outright: it prefers dramatic flow over timeline continuity. That is a legitimate choice but it is not a dependency analysis, and you should not inherit its swaps as if they were constraints.

**reddit.com is likely blocked.** Every reddit domain and every redlib/libreddit mirror returned 403 in my session. The most-circulated Reddit watch-order guide (by u/vichan) is reproduced in full on wegotthiscovered.com, and the long comment threads on josswhedon.blogspot.com ("The Watcher's Council", 200+ comments) and buffyfest.blogspot.com carry the same debates with named participants and dates. Use those instead of fighting the block.

**Do not name a Python file after a stdlib module.** I named one `enum.py` and shadowed `enum`, which broke `import json` through a chain of stdlib imports and crashed after all the useful output had printed. Cost me a re-run.

**Don't over-engineer a pairing that doesn't need it.** See S6/S3 below.

---

## 9. Verified briefing on the specific pairings

Everything in this section was verified with sources during the S4/S1 project. **Treat it as a set of leads to confirm, not as findings to copy.** Re-verify anything you put in your report.

### Buffy S4 × Angel S1 (1999–2000) — solved, use as the worked example

Perfect lockstep: The WB, 22 Tuesdays, Buffy 8pm / Angel 9pm, identical air dates, shared dark weeks, no preemptions, both seasons aired in exact production order. Ten hard precedence edges, two adjacency edges, four soft. **Broadcast order violates nothing** — strict alternation is a valid topological order, which is the opposite of the usual assumption. Minimum switches: **7** (8 blocks), against 43 for broadcast. Result:

```
Buffy 4x01–4x05 · Angel 1x01–1x07 · Buffy 4x06–4x08 · Angel 1x08–1x10
Buffy 4x09–4x19 · Angel 1x11–1x19 · Buffy 4x20–4x22 · Angel 1x20–1x22
```

The load-bearing edges: the Gem of Amara handoff (B4x03 → A1x03, with both couriers home before B4x06); Doyle's vision → Angel's covert Sunnydale visit → Buffy's drive to LA → her account of the erased day (A1x07 → B4x08 → A1x08 → B4x09); Wesley's coma line before Faith wakes (A1x10 → B4x15); Faith's flight to LA and the resulting breakup (B4x16 → A1x18 → A1x19 → B4x20). Angel 1x11–1x17 float entirely free.

The unfixable spot: Angel 1x20 "War Zone" spans four-plus days, but Sanctuary → The Yoko Factor → Primeval runs continuously over about one, and Blind Date — which needs Gunn, introduced in War Zone — is explicitly simultaneous with Primeval. No ordering resolves it. It's a writers' error.

### Buffy S5 × Angel S2 (2000–01) — easiest of the remaining three

Still The WB, still Tuesdays 8pm/9pm, 22+22. Near-perfect lockstep with **exactly one drift point**: Angel skipped 2001-01-09, Buffy skipped 2001-01-16, they swapped weeks off and realigned on 01-23. Max drift +1 for one week, and relative order is unchanged even there. Cause of the swap: unverified.

**Broadcast order satisfies every precedence edge.** It does *not* satisfy adjacency — this is the pairing that forces the ADJACENT tier into your model. The collision is in late February 2001: Buffy 5x15 → 5x16 → 5x17 is a hard-welded three-episode run (5x16 "The Body" picks up *before* 5x15 ends; 5x17 "Forever" is the next day) and Angel 2x15 → 2x16 is a near-continuous two-parter. Broadcast interleaves them and breaks both seams. The fix is to run Angel 2x15+2x16 as a block before Buffy 5x15, then Buffy 5x15–5x17 as a block — which still satisfies the precedence edge that Angel 2x16 precede Buffy 5x17.

Precedence edges to confirm: A2x11 → B5x14 (Drusilla arrives in Sunnydale reporting what Angel did); B5x14 → A2x17 (Harmony leaves Sunnydale and turns up at Cordelia's); A2x16 → B5x17 (Angel's Sunnydale visit is explicitly post-epiphany); B5x22 → A2x22 (Buffy dies at 8pm; Willow is standing in the Hyperion lobby at 9pm — a **one-hour** dependency, the tightest in the franchise).

Buffy 5x07 "Fool for Love" and Angel 2x07 "Darla" are companion episodes sharing one literally identical shot, aired the same night. **This is a preference, not a constraint** — the AV Club's read is that they complement rather than require each other. The Watcher's Council argues for reversing them, explicitly on aesthetic grounds. Verify and decide, but don't encode it as hard.

The Pylea arc (A2x19–2x22) is set almost entirely off-Earth and carries no constraints at all except its final scene. Pylea has **no time dilation** — confirmed — so it creates no chronology problem, just a free-floating block.

### Buffy S6 × Angel S3 (2001–02) — messiest schedule, fewest constraints

**Buffy moved to UPN** (deal announced 2001-04-22; two years, 44 episodes, $2.35M/ep against The WB's $1.8M). Buffy S6: UPN, **Tuesdays** 8pm, premiering 2001-10-02 with 6x01/6x02 as a two-hour block. Angel S3: The WB, **Mondays** 9pm, premiering 2001-09-24 — eight days *earlier*. Both 22 episodes, but Buffy used only 20 broadcast nights (double premiere, double finale).

**The natural weekly interleave is now Angel-then-Buffy — the reverse of every prior pairing.** And it flips for one week in January 2002. Drift reaches ±2 with a sign change. Angel airs alone twice: 3x01–3x02 before Buffy S6 starts, and 3x17–3x19 across three weeks in April 2002 while Buffy is dark.

Despite all that, **this is the easiest pairing to get right, because Angel S3 ran an explicit no-crossover policy.** The producers said so publicly. Angel does not appear on screen in Buffy S6 at all — the only Buffy season he's absent from. The entire constraint chain is the resurrection handoff: B6x01/02 → A3x04 (Willow phones; Angel learns Buffy is alive) → B6x04 (Angel calls Buffy) → an **entirely off-screen meeting** bracketed by A3x05 and B6x05, both deliberately vague.

Gotcha to handle: Angel S3 runs a self-contained Connor/Holtz arc with a hard-coded time anomaly. Connor is taken to Quor'toth as an infant in A3x16 and returns eighteen years old in A3x20, four episodes later, because time runs faster there. **In-universe elapsed time on Angel S3 is wildly non-linear relative to Buffy S6.** Any chronology-based reasoning has to be told to ignore it.

**Expect your analysis to conclude "this barely matters."** Say so plainly. A naive analyst will over-engineer this pairing.

### Buffy S7 × Angel S4 (2002–03) — hardest, and the only genuine broadcast-order break

Buffy S7: UPN, Tuesdays 8pm, 2002-09-24 to 2003-05-20. Angel S4: The WB, **Sundays** 9pm from 2002-10-06, then **relocating to Wednesdays** 9pm from 4x08 (2003-01-15). 22+22, but Angel finishes 13 days before Buffy.

Drift is enormous and changes sign: Buffy runs two episodes before Angel S4 starts; Angel then goes **dark for eight weeks** (4x07 on 11-17 → 4x08 on 01-15) while Buffy airs four episodes, peaking at Buffy +4; by 2003-05-07 Angel has finished and is at −2. A six-episode swing with a sign flip, plus a mid-season night change.

**This is the pairing where broadcast order is provably wrong.** Buffy 7x17 "Lies My Parents Told Me" contains the phone call from Fred that sends Willow to Los Angeles; Angel 4x15 "Orpheus" is her arrival. 7x17 was scheduled for 2003-03-18, one day before "Orpheus". UPN postponed it a week because of the start of the Iraq War; The WB aired Angel on 03-19 as scheduled. **The dependent episode aired six days before its prerequisite.** This is one of only two out-of-order airings the Buffyverse Wiki flags in the entire franchise.

Other edges to confirm: A4x13 (Wesley breaks Faith out of prison; a Bringers' knife appears, so Buffy's Bringers arc from 7x09 on must precede) → A4x14 → A4x15 (Faith leaves for Sunnydale with Willow) → B7x18 (she arrives; she references the mind-walk from "Orpheus" by name). And the amulet: A4x22 "Home" → B7x21 → B7x22.

Both shows are maximally serialized here — Angel S4 is one continuous Beast/Angelus/Jasmine arc with almost no seams, which resists interleaving on its own terms. Characters migrate permanently in flight. Angel's finale has to slot between Buffy 7x20 and 7x21. Expect fewer valid orders and a higher switch floor.

---

## 10. What the report should contain

1. **The headline**: is broadcast order valid, and what is the minimum switch count against broadcast's count?
2. **The air-date grid**, or at least the drift points, with the source.
3. **The block structure** — the answer at a glance, as N blocks.
4. **The full numbered episode list.**
5. **Why each switch exists.** Every single switch should be attributable to one named dependency. If you can't name one, your optimizer found a switch it didn't need, or your constraint set is wrong.
6. **The dependency table**, tiered, each with its evidence.
7. **The trade-off**: what one fewer switch would cost.
8. **Known contradictions** that no ordering fixes.
9. **The costs the reader will feel** — e.g. "you hand Oz the Gem in 4x03 and don't see him deliver it for four episodes." Be honest about what minimizing switches gives up.
10. **Sources.**

Deliver it as a Markdown file in the `doc/` directory, named `buffy-sN-angel-sM.md`, following the structure of the existing guides (see `doc/buffy-s4-angel-s1.md`): stats table up top, block-size summary line, one table per block with a `#` running-count column, and **links out →** / **→ links in.** markers in the crossover-notes column so the reader can see the seams coming. Add the new guide to the toctree in `doc/index.md` and to the season list in `README.md`, then verify the site builds cleanly with `nox -s docs` (the docs are published on Read the Docs via Sphinx + MyST, and the build treats warnings as errors). This is a reference someone consults while watching, so it wants to be skimmable, not buried in chat.

---

## 11. The solver

Complete, stdlib-only. Fill in the CONFIG block. `python3 interleave.py`.

```python
#!/usr/bin/env python3
"""
interleave.py -- minimum-switch watch order for two parallel TV seasons.

Model: two shows, each an immutable chain. A watch order is any interleaving
that preserves both chains: a monotone lattice path from (0,0) to (N1,N2).
Cross-series dependencies become thresholds on that path. Minimise the number
of times the path changes direction.

Edge types
  PRECEDE  (s,x) -> (t,y) : (t,y) must come somewhere after (s,x).
  ADJACENT (s,x) -> (t,y) : (t,y) must come IMMEDIATELY after (s,x).
                            Use for zero-in-universe-gap seams. Implies PRECEDE.
  SOFT     (s,x) -> (t,y) : a payoff lands better this way. Tie-break tier.
"""
import json, sys
from functools import lru_cache

# ============================== CONFIG ==============================
SHOW1, SHOW2 = "BUFFY", "ANGEL"
LABEL = {"BUFFY": "Buffy 4x", "ANGEL": "Angel 1x"}
EPS = {
 "BUFFY": {1:"The Freshman", 2:"Living Conditions", ...},   # fill in
 "ANGEL": {1:"City Of", 2:"Lonely Hearts", ...},            # fill in
}
PRECEDE = [
 ("BUFFY",3,"ANGEL",3,  "Gem of Amara: Buffy takes it off Spike, Oz drives it to LA"),
 # ... one tuple per hard precedence edge, with its reason
]
ADJACENT = [
 ("BUFFY",8,"ANGEL",8,  "She drives to LA the morning after Pangs"),
 # ... zero-gap seams only
]
SOFT = [
 ("BUFFY",1,"ANGEL",1,  "Two halves of one hang-up phone call"),
]
# Edges whose gap you most want small when several orders tie. These are the
# "you should still feel the handoff" links. Tie-breaking on ALL edges instead
# gives noticeably worse orders.
TIGHT = [("BUFFY",3,"ANGEL",3), ("BUFFY",8,"ANGEL",8), ("ANGEL",19,"BUFFY",20)]

# The real broadcast sequence, for the validity check. The default below
# assumes lockstep same-night pairing with SHOW1 first. REPLACE IT for any
# pairing that did not air in lockstep -- S6/S3 and S7/S4 emphatically did not.
BROADCAST = [x for i in range(1, 23) for x in ((SHOW1, i), (SHOW2, i))]
# ============================ END CONFIG ============================

N = {s: max(EPS[s]) for s in EPS}
def name(s, n): return f"{LABEL[s]}{n:02d} {EPS[s][n]}"

def thresholds(edges):
    """req[s][y] = how many eps of the OTHER show must already be watched
    before (s,y) may be placed. Monotone-closed along each chain."""
    req = {s: [0]*(N[s]+1) for s in EPS}
    for s, x, t, y, _ in edges:
        req[t][y] = max(req[t][y], x)
    for s in req:
        for k in range(2, N[s]+1):
            req[s][k] = max(req[s][k], req[s][k-1])
    return req

def adjmap(edges):
    return {(s, x): (t, y) for s, x, t, y, _ in edges}

def solve(prec, adj, enumerate_all=False):
    req = thresholds(prec + adj)
    A = adjmap(adj)
    s1, s2 = SHOW1, SHOW2
    sys.setrecursionlimit(20000)

    def moves(i, j, last):
        cur = None if last == '-' else (last, i if last == s1 else j)
        forced = A.get(cur) if cur else None
        for s, k, other in ((s1, i+1, j), (s2, j+1, i)):
            if k > N[s]: continue
            if other < req[s][k]: continue
            if forced and forced != (s, k): continue
            yield s, k

    @lru_cache(maxsize=None)
    def best(i, j, last):
        if i == N[s1] and j == N[s2]:
            return (0, ())
        out = (float('inf'), ())
        for s, k in moves(i, j, last):
            ni, nj = (i+1, j) if s == s1 else (i, j+1)
            sw, path = best(ni, nj, s)
            if sw == float('inf'): continue
            out = min(out, (sw + (1 if last not in ('-', s) else 0), ((s, k),) + path))
        return out

    sw, path = best(0, 0, '-')
    if sw == float('inf'): return None, None, []
    if not enumerate_all: return sw, path, []

    found = []
    def rec(i, j, last, used, acc):
        if used > sw: return
        if i == N[s1] and j == N[s2]:
            if used == sw: found.append(tuple(acc))
            return
        for s, k in moves(i, j, last):
            acc.append((s, k))
            rec(*((i+1, j) if s == s1 else (i, j+1)), s,
                used + (1 if last not in ('-', s) else 0), acc)
            acc.pop()
    rec(0, 0, '-', 0, [])
    return sw, path, found

def switches(p): return sum(1 for a, b in zip(p, p[1:]) if a[0] != b[0])
def blocks(p):
    out = []
    for s, n in p:
        if out and out[-1][0] == s: out[-1][1].append(n)
        else: out.append([s, [n]])
    return out
def violations(p, edges, adjacent=False):
    pos = {e: i for i, e in enumerate(p)}
    bad = []
    for s, x, t, y, why in edges:
        gap = pos[(t, y)] - pos[(s, x)] - 1
        if gap < 0 or (adjacent and gap != 0):
            bad.append((f"{name(s,x)} -> {name(t,y)}", gap, why))
    return bad

if __name__ == "__main__":
    print("STEP 1 - is broadcast order already valid?")
    for lbl, e, adj in (("precedence", PRECEDE, False), ("adjacency", ADJACENT, True),
                        ("soft", SOFT, False)):
        v = violations(BROADCAST, e, adj)
        print(f"   {lbl:11s}: {len(v)} violation(s)" + (f"  {v}" if v else ""))
    print(f"   broadcast switches: {switches(BROADCAST)}\n")

    print("STEP 2 - minimum switches subject to PRECEDE + ADJACENT")
    sw, path, opts = solve(PRECEDE, ADJACENT, enumerate_all=True)
    if sw is None:
        print("   INFEASIBLE - cycle, or an impossible adjacency. Recheck the graph.")
        sys.exit(1)
    print(f"   minimum = {sw} switches ({sw+1} blocks); {len(opts)} orders tie\n")

    print("STEP 3 - tie-break")
    def key(p):
        pos = {e: i for i, e in enumerate(p)}
        return (len(violations(p, SOFT)),
                sum(pos[(t,y)]-pos[(s,x)]-1 for s,x,t,y in TIGHT),
                max(len(b[1]) for b in blocks(p)))
    winner = min(opts, key=key)
    sb, gp, mx = key(winner)
    print(f"   chosen: {sb} soft violation(s), TIGHT-edge gap {gp}, longest block {mx}\n")

    print("STEP 4 - result")
    for s, eps in blocks(winner):
        print(f"   {s:6s} ep {eps[0]:>2}-{eps[-1]:<2}  ({len(eps)} eps)")
    print()
    for i, (s, n) in enumerate(winner, 1):
        print(f"{i:3d}. {name(s, n)}")
    json.dump([list(x) for x in winner], open("order.json", "w"))
```

**To price the marginal switch** (report item 7): re-run `solve()` with a tier removed — e.g. drop the chronology-only edges from `PRECEDE` — and compare both the switch count and what the cheaper order does to your TIGHT edges. That comparison is the most persuasive paragraph in the report.

**If the solver reports INFEASIBLE**, you have either a cycle in `PRECEDE` (contradictory research, or a genuine contradiction in the source material — find out which) or two `ADJACENT` edges demanding the same successor. Print the offending edges rather than loosening constraints blindly.

---

## 12. Shape of the work

Sequence, roughly:

1. Air-date grid from epguides, cross-checked, day-of-week validated. Define `BROADCAST` explicitly.
2. Fan out research subagents across the six dependency categories. Require citations.
3. Adversarial verification pass on every claim, by a different agent. Fix what it refutes.
4. Encode the graph. Assert acyclicity. Print the edge list.
5. Run the solver. Check broadcast validity, get the minimum, enumerate optima, tie-break.
6. Price the marginal switch.
7. Attribute every switch to a named dependency. If you can't, go back to step 4.
8. Write the report. Deliver as a Markdown file matching the existing guides, and link it from `README.md`.

Don't ask clarifying questions before starting the research — start it, and raise anything genuinely ambiguous alongside your first findings.
