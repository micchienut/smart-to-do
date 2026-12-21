# Labelling guide (v0.2, draft)

One rule per decision. When unsure, follow the closest example. Anything marked **OPEN** still needs a decision; record it here once decided so every row is labelled the same way.

## 1. Format

- Mark spans inline: `[text]{LABEL}`. Unmarked words are the task title.
- One row per task. Columns: `id, text_marked, priority, category, ref_datetime, gold_due, gold_duration_min, source, split`.
- Datetimes: `YYYY-MM-DD HH:MM`. Date only (no time stated): `YYYY-MM-DD`.

## 2. Span labels

| Label | What | Include in span | Examples |
|---|---|---|---|
| `PERSON` | Someone the task involves | Honorifics and family terms | `[Bu Rina]`, `[Pak Budi]`, `[mama]`, `[adek]` |
| `DATE` | A day | Words like tgl/tanggal | `[besok]`, `[lusa]`, `[Jumat]`, `[tgl 12 Jan]`, `[21 dec]` |
| `TIME` | A time of day or a time range | "jam", am/pm, period words | `[jam 3]`, `[2:30pm]`, `[nanti sore]`, `[jam 10-11]` |
| `LOCATION` | Where the task happens | Place names | `[Indomaret]`, `[kampus]`, `[sekolah]` |
| `DURATION` | A duration stated explicitly | Number and unit | `[20 mins]`, `[1 jam]`, `[setengah jam]` |

Do **not** tag:
- Urgency words (`urgent`, `asap`, `penting`). They only affect priority.
- Brands, apps and services that aren't places (`netflix`, `claude subscription`).
- Destinations where the task doesn't happen: `packing for bandung trip` (you pack at home).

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
| No date or time | `gold_due` empty |

## 4. Duration (`gold_duration_min`)

- Stated (`20 mins`, `1 jam`): that value.
- Time range (`jam 10-11`, `10.00-11.30`): the length of the range (60, 90). Tag the whole range as one `TIME` span, not `DURATION`.
- Open-ended (`sampe selesai`): empty.
- Not stated: empty (Empty keeps "not stated" separate from "0 minutes".)

## 5. Category (choose one)

| Category | Covers | Edge cases |
|---|---|---|
| work | Job, internship, professional networking | `post linkedin graduation` → work |
| study | Classes, exams, thesis, including thesis experiments | `run indobert thesis` → study |
| personal | Self-care, chores, family, friends, hobbies | `cuci piring`, `dinner w/ friends`, `cas powerbank`, `tidur siang` |
| errands | Buying things, paying bills and subscriptions, admin | `beli obat`, `bayar netflix`, `bayar BPJS` → errands |
| health | Exercise, doctor visits | `gym`, `kontrol gigi`. |

Rule of thumb: **what you're doing** beats the topic. Buying medicine is errands; seeing a doctor is health.

## 6. Priority

- **high**: urgency word (`urgent`, `asap`, `penting`), or a hard external deadline (submit, pay by a date).
- **low**: routine with no deadline (`cuci piring`, `cas powerbank`).
- **medium**: everything else.

## 7. Changelog

- v0.1: first draft from seed and raw rows.
- v0.2: decided weekday/"depan", sore = 17:00, unstated duration = empty, `tidur siang` → personal. Hours with no am/pm now use context words (e.g. dinner → pm).
