# Labelling guide (v0.3, draft)

One rule per decision. When unsure, follow the closest example. Anything marked **OPEN** still needs a decision; record it here once decided so every row is labelled the same way.

## 1. Format

- Mark spans inline: `[text]{LABEL}`. Unmarked words are the task title.
- One row per task. Columns: `id, text_marked, priority, category, ref_datetime, gold_due, gold_duration_min, source, split`.
- Datetimes: `YYYY-MM-DD HH:MM`. Date only (no time stated): use 09:00 (`tgl 7` → `2027-01-07 09:00`).

## 2. Span labels

| Label | What | Include in span | Examples |
|---|---|---|---|
| `PERSON` | Someone the task involves | Honorifics, family terms, nicknames and relationship words | `[Bu Rina]`, `[Pak Budi]`, `[mama]`, `[adek]`, `[ayang]`, `[bestie]`, `[spv]`, `[client]`, `[vendor]` |
| `DATE` | A day | Words like tgl/tanggal | `[besok]`, `[lusa]`, `[Jumat]`, `[tgl 12 Jan]`, `[21 dec]` |
| `TIME` | A time of day or a time range | "jam", am/pm, period words | `[jam 3]`, `[2:30pm]`, `[nanti sore]`, `[jam 10-11]` |
| `LOCATION` | Where the task happens | Place names | `[Indomaret]`, `[kampus]`, `[sekolah]` |
| `DURATION` | A duration stated explicitly | Number and unit | `[20 mins]`, `[1 jam]`, `[setengah jam]` |

Do **not** tag:
- Urgency words (`urgent`, `urg`, `asap`, `penting`, `imp`). They affect priority (and `asap` sets `gold_due`, see section 3), but aren't spans.
- Brands, apps and services that aren't places (`netflix`, `claude subscription`).
- Destinations where the task doesn't happen: `packing for bandung trip` (you pack at home).
- Pronouns (`dia`, `aku`, `kamu`, `mereka`): `lari pagi sama dia` has no PERSON span.

When `[besok]{DATE} [pagi]{TIME}` appear together, tag them as two separate spans.

## 3. Converting dates and times (`gold_due`)

`ref_datetime` = the moment the task was written. Vary it across rows (weekends, late night, end of month/year).

| Phrase | Rule |
|---|---|
| besok / lusa | ref date +1 / +2 |
| weekday (`Jumat`) | Next upcoming one. If today's that weekday, it means next week (today +7). |
| `Jumat depan` / `jumat dpn` | the coming Friday (nearest) |
| minggu depan | Next Monday, date only |
| `tanggal 7`, `21 dec` | Next date that hasn't passed yet (written 18 Dec → 7 Jan) |
| jam 1–6 with no pagi/pm | Afternoon: +12 (`jam 2` → 14:00) |
| jam 7–11 with no pagi/malam/am/pm | Use **context words** in the task (see list below). No context word: morning (`meeting jam 8` → 08:00) |
| Context words (any hour) | Evening: dinner, makan malam, nonton, nongkrong, hangout, bukber, party → pm (`dinner jam 7` → 19:00).<br>Morning: sarapan, breakfast, subuh, sahur → am (`sahur jam 3` → 03:00, overriding the 1–6 rule) |
| pagi / siang / sore / malam (tonight) | 07:00 / 13:00 / 17:00 / 19:00 |
| Time of day already passed today | Next day |
| Time range (`jam 10-11`) | `gold_due` = start |
| `jumat prtm` / `jumat pertama` / `jumper` | First Friday of this month if it hasn't passed; otherwise the first Friday of next month (written 21 Dec → 1 Jan). **OPEN:** if today is the first Friday |
| `H-2`, `H-1`, `D-day` with no event date in the text | `gold_due` empty, even if a time is given. Still tag them as `DATE`. With the date in the text (`d-day 31 dec`), use that date |
| `today` / `hari ini` / `max today` / `ddl today` / `asap`, no time | Today 22:00 (end of day) |
| `weekly`, no day | Coming Sunday (weekday rule), 09:00 |
| Other repeat words (`daily`, `bulanan`), no day or time | `gold_due` empty. **OPEN:** recurring tasks |
| No date or time | `gold_due` empty, unless the activity implies one (below) |

### Activities that imply a day or time

If the text states no day or time but the activity implies one, use the table. If only a time is implied, the day is today (next day if that time has passed). An explicit day or time in the text always wins (`gereja sore` → Sunday 17:00).

| Activity | Day | Time |
|---|---|---|
| `gereja`, `misa` (church) | Coming Sunday | 09:00 |
| `soljum`, `solat jumat` | Coming Friday | 12:00 |
| `morning …` / `… pagi` (`morning walk`, `lari pagi`) | today | 07:00 |
| `brunch` | today | 10:00 |
| `maksi`, `makan siang`, lunch | today | 13:00 |
| `jemput anak`/`jmpt anak` (dr sekolah) | today | 13:00 |
| `after office` | today | 18:00 |
| `dinner`, `makan malam`/`makan malem` | today | 19:00 |

`misa jumat prtm` follows the `jumat prtm` rule, since the text states the day.

**OPEN:** activity names that contain a time word (`tidur siang`, `makan malem`, `maksi`): tag as `TIME` or leave untagged?

## 4. Duration (`gold_duration_min`)

- Stated (`20 mins`, `1 jam`): that value.
- Time range (`jam 10-11`, `10.00-11.30`): the length of the range (60, 90). Tag the whole range as one `TIME` span, not `DURATION`.
- Open-ended (`sampe selesai`): empty.
- Not stated: empty (Empty keeps "not stated" separate from "0 minutes".)
- Never put your own estimate here, even if you know roughly how long the task takes. This column is what the parser should extract from the text. Estimates belong in the task log (`estimate_min`), which feeds the duration-bias feature.

## 5. Category (choose one)

| Category | Covers | Edge cases |
|---|---|---|
| work | Job, internship, professional networking | `post linkedin graduation`, `portfolio website` → work |
| study | Classes, exams, thesis, including thesis experiments | `run indobert thesis` → study |
| personal | Self-care, family, friends, hobbies | `dinner w/ friends`, `cas powerbank`, `tidur siang` |
| errands | Buying things, paying bills and subscriptions, admin, household chores | `beli obat`, `bayar netflix`, `bayar BPJS`, `cuci piring`, `laundry`, `sapu rumah` → errands |
| health | Exercise, doctor visits | `gym`, `kontrol gigi`. |

Rule of thumb: **what you're doing** beats the topic. Buying medicine is errands; seeing a doctor is health.

## 6. Priority

- **high**: urgency word (`urgent`, `urg`, `[URG]`, `asap`, `penting`, `imp`, `important`), or a hard external deadline (submit, pay by a date, exams such as `ujian`, `OSCE`, `D-DAY`). A month alone (`bayar uang sklh juli`) is not a hard deadline.
- **low**: routine with no deadline (`cuci piring`, `cas powerbank`), or a relaxed word (`santai`).
- **medium**: everything else.

## 7. Changelog

- v0.1: first draft from seed and raw rows.
- v0.2: decided weekday/"depan", sore = 17:00, unstated duration = empty, `tidur siang` → personal. Hours with no am/pm now use context words (e.g. dinner → pm).
- v0.3 (2026-12-23): date-only = 09:00; `today`/`asap` = 22:00; `weekly` = Sunday; `jumat prtm`/`jumper` = first Friday of the month; activities that imply a day or time (church, soljum, morning/pagi, brunch, maksi, school pickup, after office, dinner); chores → errands; estimates never go in `gold_duration_min`. New OPEN items: recurring tasks, activity names with time words, first Friday written on that day. A month alone is not a hard deadline for priority. Pronouns are not PERSON; nicknames and relationship words are. Added urgency words `urg`, `[URG]`, `imp`; exams are hard deadlines. `H-n`/`D-day` without an event date: `gold_due` empty, tag as DATE. `santai` → low; `client` and `vendor` are PERSON; portfolio → work.
