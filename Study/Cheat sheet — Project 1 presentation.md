# Project 1 — morning cheat sheet

**Who speaks:** 1 together · **you 2–3** (keywords file, reading articles + encodings) · Júlia 4–5 (counting, deciding) · **you 6–7** (main program, results) · Júlia 8–9 (alternatives). ≈ 1 min per slide. Know all nine: questions can go to either of you.

| Function | One sentence |
|---|---|
| `Read_Text_File` | try UTF-8; on `UnicodeDecodeError` reopen as **Windows-1252** (news_01, 10, 18, 26); can't open → `raise FileNotFoundError` |
| `Read_Categories_Keywords` | split each line at `:`; name + `set(keywords)` appended together → **parallel lists** |
| `Document_Reader` | `isalnum()` kept lowercase, anything else → space; `split()` → words in order |
| `Count_Frequencies` | every keyword at 0 first (no `KeyError`), then `+1` when `word in` the set → **dict of dicts** |
| `Classify_Doc` | totals → share = count × 100 / total (**0 if no hits**); tuple stores `round`; **decide with exact > 50** |
| main | re-ask file and folder (validation `while`); `sorted(os.listdir)`; `os.path.join`; txt → line, else "Attention"; stats `{0:.2f}`; top 10 = max ×10, ties alphabetical |

**Key facts:** 40 txt · 2 UNKNOWN (news_06, news_30: zero keywords) · top keyword `space` 73 · football/health/weather/elections 15 % · space/music 12.5 % · aviation 10 % · UNKNOWN 5 % · ~0.01 s.

**Why, in one line each**
1. **Set**: "is it a keyword?" answered by hashing, no scan; no duplicates.
2. **Dict of dicts**: each count carries its labels `d["space"]["nasa"]`.
3. **Exact before rounding**: 50.4 % rounds to 50 but is more than half.
4. **Strictly > 50**: a 50/50 tie stays UNKNOWN; only one category can pass 50 %.
5. **UTF-8 first**: Windows-1252 accepts almost any bytes, so it would never fail.
6. **`os.path.join`**: right separator on Mac and Windows (mandatory).
7. **`sorted(listdir)`**: same order on every computer.
8. **`__main__` guard**: main runs only when the file is run, not imported.
9. **Rounded shares may sum to 99**: 33 + 33 + 33.
10. **Not machine learning**: a rule-based classifier; ML would *learn* the keywords from labelled examples (supervised).

**Alternatives (slides 8–9, Júlia):** nested list `freq[i][j]` (direct by position, but names must stay aligned) · keyword **lists** (file order, but scanning + duplicates) · **dict category → set** (no parallel lists: the one we'd choose) · list of **(cat, kw, n)** tuples (sortable, scan to find) · **parallel lists** for votes (aligned by hand) · **dict of word counts** (fast counting, loses word order).

**Improve it:** "goal" ≠ "goals" (count word forms), ignore stop words, weight rare words (TF-IDF), learn keywords from labelled data (Naive Bayes).

**Open points to mention honestly:** `UNKNOWN (` space in the statement's example vs its format line (we used no space); no tie rule given for the top 10 (we used alphabetical).

**Don't know? →** say what you do know, then "I'd check it by running it". Never invent.
