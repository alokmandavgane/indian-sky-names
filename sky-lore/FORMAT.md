# How this dataset is built

The other databases say what people *call* the sky and what they *draw* in it. This one records what
they *do* by it: the star whose rising starts the sowing, the skyline notch that fixes a feast, the
shadow that hands the water to the next field.

`practices.json`, `lore.json` and `time-words.json` are the originals. `README.md` is generated:

```bash
python3 build.py
```

The script also checks the rules below, and stops if a record breaks one.

## What belongs here

A record belongs in `practices.json` when someone **watches** something in the sky and that
**decides** something. Both fields are required. A calendar is recorded only where a watcher or a
sighting keeps it; this is not a study of calendars.

`lore.json` holds what people *say* of the sky and how they divide time by it, where nobody is described as
watching for a sign: stories of the Sun, Moon and stars, eclipse and comet beliefs, how the sky was made,
months and hours, instruments, and the people who know these things. It has the same fields as a practice
without `observed`, `when`, `decides`, `detail`, `place` and `status`, and a `topic` in place of `section` and `sky`.

A proverb, or a name for the rain of a star period, is `lore` or a time word when the source names nobody who acts on it.
The same star period is a practice when farmers sow by it, although the star itself is hidden behind the Sun then;
`observed` and `sky_test` say so.

The region group *Afghanistan and Central Asia* lies outside South Asia. It is here for comparison
with the star counts and skyline marks of Ladakh, Hunza and Chitral.

`time-words.json` holds words for what the sky measures out: phases of the Moon, seasons, leap
months, solstices, and the solar periods of the farming year. They are not names of stars, so they
are kept out of `star-names-local/`.

## Fields of a practice

| Field | Meaning |
|---|---|
| `id` | a slug, unique in the file |
| `section`, `region_group`, `sky` | headings for browsing |
| `subject`, `statement` | a title, and the practice in our own words |
| `observed`, `when`, `decides`, `detail` | what is watched, when, what it settles, and the detail that makes it itself |
| `place`, `region`, `community`, `language` | who and where, as far as the source says |
| `status` | `current`, `remembered`, `historical` or `unstated`, **as of the source's own date** |
| `terms` | native words, with romanisation and meaning as the source gives them |
| `modern_basis` | the star or event in modern terms |
| `sky_test` | our own calculation, where the date or the hour could be tested |
| `citation`, `also_cited`, `source_url` | the source, to the page. `source_url` is null when the only scan online is a private upload of a book still in copyright |
| `quote` | the source's words, present if and only if `source_access` is `public-domain` |
| `confidence` | `certain`, `likely`, `disputed`, or `unidentified` when no one can say which star is meant |
| `notes` | what a reader should be wary of |

A time word has the fields of a name in `star-names-local/`, with `denotes` for what it means and
`kind` for its heading.

## Rules

- **Read the source.** No record rests on a source that was not read, or on a second-hand report
  presented as first-hand.
- **Do not repair the sky.** Where a printed date cannot be right, the record keeps the source's
  words and says so in `sky_test` or `notes`.
- **Do not name a star the source does not name.** An unidentified star stays unidentified.
- **Old is not extinct, and printed is not alive.** `status` speaks for the year of the source only.
