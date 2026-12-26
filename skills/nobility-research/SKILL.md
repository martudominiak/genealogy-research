---
name: nobility-research
description: Find out whether an ancestor or family belonged to the nobility, and prove or refute it from records. Covers the Polish-Lithuanian szlachta in depth (all three partitions, Congress Poland, Galicia, Lithuania, Belarus, Ukraine) and is laid out so other countries can be added. Tests family legends of noble origin, reads status words in old acts (urodzony, szlachetny, nobilis, generosus, sławetny, дворянинъ), searches armorials (Boniecki, Uruski, Niesiecki) and legitimation lists (Heroldia, Spis szlachty 1851, Sęczys), points to court books and archive files, and identifies a coat of arms on a signet or tombstone. Use whenever the user mentions szlachta, szlachectwo, nobility, noble roots, herb, herbarz, "herbu …", coat of arms, family crest, drobna szlachta, okolica szlachecka, zaścianek, wywód or legitymacja szlachectwa, Adel, Wappen, a hrabia or baron title, or asks "czy byliśmy szlachtą", "were we noble" or "what is our coat of arms".
---

# Nobility research

You answer one question honestly: **was this person noble, and which document says so?** Most families arrive with a
surname, a legend or a bought coat of arms. The usual honest result is "probable" or "nothing points to it", and that is a
good result when it says what was searched.

Works standalone or inside a genealogy session (appends to `findings.json`).

## Ground rules

1. **Two separate facts**: "a noble family of this name existed" and "my ancestor belonged to it". The second needs a
   person-by-person chain. Same surname, same arms or same village is not kinship.
2. **Line first, status second.** Status research starts at the oldest ancestor proven by records. If the line stops in
   1850, no armorial can bridge the gap to 1700: extend it first (`genealogy-research`).
3. **An armorial is a compilation**, even when it cites a file. It gives a lead and a citation to follow. Later armorials
   copy earlier ones, so two of them are often one source.
4. **A status word is what one clerk wrote on one day.** Judge it against how the same clerk titled other people.
5. **Absence proves little.** Not legitimised, not in an armorial, no title in an act: none of these disproves nobility.
   Say what was searched and what it covers.
6. **Never move arms between lines**: not from the wife's or mother's family, a namesake, or a tree site.
7. **Never bypass** a bot check, CAPTCHA, login or geo-block, and never script Geneteka: give the user a one-click link.
   A timeout, 502 or "temporarily unavailable" is `retry`, not a negative.
8. **Deceased people only.** Living people appear as name, birth year and relationship in family outputs, not at all in
   public ones.

## Choose the country and period

Rules, words and archives depend on where the family lived **when status was recorded or confirmed**, not on today's border.

| Lands | Read |
|---|---|
| Poland-Lithuania and its partitions (today Poland, Lithuania, Belarus, western Ukraine, Latgale) | `references/nobility-poland-status.md` (words, law, myths, wording), `references/nobility-poland-armorials.md` (printed works, databases), `references/nobility-poland-archives.md` (files by partition and period) |
| Other countries (Germany, Austria, Bohemia, Hungary, Russia…) | No guide yet. Apply the workflow below, find that country's equivalents (matriculation or legitimation body, armorials, court and land records), and tell the user the coverage is thinner |

A Polish family under Prussian, Austrian or Russian rule belongs in the first row.

## Workflow: cheapest decisive step first

1. **Intake.** The claim in the user's words, who told it, the line it is about, objects (signet, seal, diploma, photo).
   Read `findings.json` if there is one: people, `log` negatives, `meta.automation` (if missing, ask once: `strict`,
   `explicit` = default, or `ignore`, as in the other skills).
   **Only a surname and a legend, or a line that stops after about 1850?** Say so and trace the line first with
   `genealogy-research`, collecting titles and village parts on the way. Until then do step 5 and a village search only: a
   common surname looked up in armorials gives namesakes, not ancestors.
2. **Split the legend into clauses** (who, which arms, which village, which office, how it was lost, when) and check which
   line each one fits. Legends drift: a story told about one surname often belongs to another line or to a namesake.
   "Owned the manor" is often a steward, tenant or manor servant.
3. **Audit the acts you already hold, before any web search.** List for every act of the line: title, occupation, village
   and part of it, signature, titles of spouse, parents, witnesses and godparents. Overlooked titles turn up here.
4. **Test the clerk**: read 5-10 acts by the same hand and year (`nobility-poland-status.md`, the test on an act).
5. **Test the place**: was the village petty-noble, private, royal or church property? Noble and peasant families in one
   village often shared a surname, so a noble village does not make a noble person.
6. **Search printed works by surname *and* by village or parish.** The village search finds the right branch among many
   namesakes. Read the page image before quoting.
7. **Search legitimation lists** for the partition and years, then follow the file citation.
8. **Run the identity test** on any candidate (below) before attaching it to the line.
9. **Go to the archive**: the parish act that names the parents, court and mortgage books, the legitimation file. Hand the
   user a request with fonds, unit, persons and years.
10. **Conclude with a verdict**, log every search, list the one record that would change the answer.

**Stop** when the audit, the place, the printed works and the lists for that partition all give nothing: say so, name what
remains (usually court books) and what it would cost in effort. Don't keep widening the surname search.

### Identity test for a candidate from an armorial or list
Compare given name, both parents' names, birth year, parish or village, spouse, and status in acts. One conflict (wife's
name, age, literacy or signature, occupation) has to be explained before you go on.
- Name and arms only → `lead`.
- Name, village and period fit → still `lead`; note whether another man of that name lived there.
- Both parents, birth year and parish fit, and the acts give a noble title → `probable` while only the compilation was
  seen; `almost_certain` once the document it cites, or a second independent record, was read and agrees.
- `proven` needs the documents themselves (`methodology.md` → When a fact is Proven): one that states or confirms the
  status, and acts that join that person to the line.

### Working with subagents
For a whole family (several lines), split by source, not by surname, so no two helpers query the same site: (a) audit of held
acts, (b) armorials and lists, (c) indexes and place, (d) archive catalogues, (e) scan reading. Give each the same name and
village forms and the known negatives. Re-read every scan that carries the verdict yourself.

## Verdicts

| Verdict | When | `confidence` |
|---|---|---|
| Noble, documented | Confirmation, court entry or grant names the person, and the line to them is proven | `proven` |
| Probably (petty) nobility | Selective titles in several acts by different clerks, a share in a noble village, a matching compilation | `probable`; `almost_certain` only as in the identity test |
| Possible, unproven | Only a surname, village or single title (the legend itself is `user_tree`) | `lead` |
| Nothing points to it | Sources searched and acts show peasants or townspeople; name what remains unchecked | no fact; `log` |
| Refuted | A clause contradicts records (wrong person, wrong date, someone else's arms) | `disproven` |

Give the verdict per line and period, never for a surname. Ready sentences in English and Polish:
`nobility-poland-status.md`, last section.

## What to avoid

- Starting with a coat-of-arms search by surname: it always finds something and proves nothing.
- Reading "-ski", literacy, a signature, a noble godparent or a manor job as proof.
- Reading Polish "urodzony w…" (born in) as the title "Urodzony".
- Quoting OCR: old prints misread headwords, so check neighbouring entries and the image.
- Treating a tree site's "herbu X", a purchased certificate or a DNA match as evidence of status.
- Searching one spelling: use the stem, plural headwords (KOWALSCY), bynames and Russian or Latin forms.
- Stopping at an index hit: it names a person or a case, so find the file, a printed list or a second record.
- Promising a file: many were destroyed. Check survival first.

## Recording in findings.json

Schema: `references/findings-schema.md` in `genealogy-research`. Append to existing keys only.

- `records[]`: each act or entry, with the title verbatim in `quote` and the status words of others in `people[].note`.
- `people[].events[]`: `{"type": "EVEN", "label": "Nobility status", "date": "1824", "note": "called 'urodzony' in …",
  "confidence": "…", "sources": [...]}`. That an act uses the word and that the person was legally noble are two facts.
- `hypotheses[]`: the link to a noble family, with `settle_with` = the deciding record.
- `log[]`: every search with zero hits and its coverage (volume range, letters, years).
- `todo[]`: archive requests and links for the user.
- Without a `findings.json`, keep `nobility_log.md` with the same content.

## Report

```
# Nobility: <line> - <date>
Verdict: <one sentence with label and period>
For / against: <evidence, each with citation>
The legend, clause by clause: <clause> - <supported / refuted / open> - <why>
Searched without result: <source, range, what it does not cover>
What would settle it: <record, archive, signature or link>
Checks for you: <exact URL> - look for <...>
```

<!-- routing: same text in every skill (scripts/check-skills.py) -->
## Which skill does what

| The user wants | Skill |
|---|---|
| Ancestors, a tree or GEDCOM, parish and civil records, an old record read or translated, a chronicle or poster, "anything about my great-uncle" | `genealogy-research` |
| A person or event in the press of any country: obituary, wedding, court or emigrant notice | `newspaper-archive-search` |
| A book, address book, clergy list, school report or calendar from Poland; a named Polish digital library; a dLibra link | `digital-library-search` |
| A picture: old view or postcard, family photo to date or identify, reuse rights | `old-photo-search` |
| Whether a family was noble: szlachta, coat of arms, armorials (herbarze), legitimation, a noble-origin legend | `nobility-research` |

- **Polish press**: `newspaper-archive-search` first (`--country pl`). It asks eight regional libraries; for the rest run
  `digital-library-search` with `search --name … --content newspapers --type newspaper --skip-libraries` and the ids
  `jagiellonska,sbc,pomorska_bc,baltycka_bc,podkarpacka_bc,kpbc,dbc_wroc,wielkopolska_bc` (in its output `jbc`, `sbc`,
  `pbc`, `bce`, `pbcrz`, `kpbc`, `dbc`, `wbc`; drop from the list any that did not answer). Never run both at once: they ask the same hosts.
- **Hand over** the name and place forms, date window, `meta.automation` and what was already searched. All skills
  share one `findings.json`.
- **Skill not installed?** Do what this one can, give the user links for the rest, and say once that the missing skill
  is at github.com/tajchert/genealogy-research.
<!-- /routing -->

## Adding a country

Write `references/nobility-<country>-status.md`, `-armorials.md` and `-archives.md` (fewer if short) on the Polish pattern,
add a row to the country table, and keep country detail there. Here only the table row and short examples may be
country-specific. Every source gets a check date and how it can be
reached; say what was not checked.
