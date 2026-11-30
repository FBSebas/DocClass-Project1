# Project 1 — presentation prep

*For the presentation of **Document Classification** (Júlia Llongarriu · Sebastián Fariña). Your deck has 9 slides: **slide 1 together · you: 2–3 (reading the keywords and the articles) · Júlia: 4–5 (counting and deciding) · you: 6–7 (main program and results) · Júlia: 8–9 (alternatives)**. Every number and output below was checked by running the code on the professor's data.*

**Contents:** 1 The concepts in brief · 2 The code, function by function · 3 Every concept in depth · 4 The script, slide by slide · 5 Questions and answers · 6 The morning cheat sheet (separate page)

---

## 1. The concepts behind the project, in brief

| Concept | One line |
|---|---|
| **Document classification** | Giving each document a category (topic) automatically, so it can be searched, sorted and filtered. |
| **Keywords as features** | A **feature** is a measurable property used to decide. Here: how many times each topic's keywords appear in the text. "goalkeeper" and "league" point to football; "the" points to nothing. |
| **Supervised vs unsupervised learning** | The statement's background. **Supervised**: a model learns from documents already labelled with their category. **Unsupervised**: it finds groups without labels. **Our program learns nothing**: it's a **rule-based classifier**, the categories and keywords are given to it. |
| **The rule** | Count every keyword of every category; a category wins only if it has **more than 50 %** of all the keyword hits (compared before rounding); otherwise **UNKNOWN**. |
| **The pipeline** | keywords file → `Read_Categories_Keywords` → for each article: `Document_Reader` → `Count_Frequencies` → `Classify_Doc` → one line in the classification file; at the end, the statistics file. |
| **Data structures** | list of categories · list of **sets** of keywords (parallel lists) · list of words · **dictionary of dictionaries** of counts · **dictionary of tuples** for the votes. All imposed by the statement. |
| **Files and encodings** | Read with `open`, in **UTF-8** or, if that fails, **Windows-1252** (4 of the 40 articles). Write the two reports with `"w"`. |
| **Errors** | A missing file raises `FileNotFoundError` and the program asks again; no keyword hits means no division (0 %). |
| **The `os` module** | `listdir` (names in a folder), `isdir`/`isfile` (does it exist, what is it), `join` (build a path on any system). |

---

## 2. The code, function by function

The order the program runs: `DocClass_Welcome` → ask the keywords file → `Read_Categories_Keywords` → ask the folder → for every file: `Document_Reader` → `Count_Frequencies` → `Classify_Doc` → `Line_Of_Document` → write; then the statistics.

### `Read_Text_File(filename)` — our helper (slide 3 — yours)
```python
def Read_Text_File(filename):
    try:
        f = open(filename, "r", encoding="utf-8")
    except:
        raise FileNotFoundError
    try:
        text = f.read()
    except UnicodeDecodeError:
        f.close()
        f = open(filename, "r", encoding="windows-1252")
        text = f.read()
    f.close()
    return text
```
- **First `try`**: opening fails only if the file can't be opened (doesn't exist, is a folder…). Then it raises `FileNotFoundError`, the statement's own model (p. 7).
- **Second `try`**: reading fails if the bytes aren't valid UTF-8 → `UnicodeDecodeError` → close, reopen as Windows-1252, read again.
- Always closed before returning. Used by Ex. 2 and Ex. 3, so it's written once.

### Ex. 1 `DocClass_Welcome()` (slide 2 — yours)
A **procedure** (no parameters, no `return`): one `print` per line of the statement's message, copied exactly, because the corrector compares text.

### Ex. 2 `Read_Categories_Keywords(filename)` (slide 2 — yours)
```python
for line in text.split("\n"):
    if ":" in line:
        parts = line.split(":")
        l_name = parts[0].split()
        if len(l_name) > 0:
            l_categories.append(l_name[0].lower())
            l_keywords.append(set(parts[1].lower().split()))
```
- `text.split("\n")` → the lines. A line without `:` (an empty one) is skipped.
- `line.split(":")` → `['space', ' planet orbit nasa   ']`.
- `parts[0].split()` → `['space']`; skipped if empty (a line like `: abc`).
- `parts[1].split()` with **no argument** cuts at **one or more** spaces and ignores the ones at the end → `['planet', 'orbit', 'nasa']` → `set(...)`.
- The name and its set are appended **together**, so position i of both lists is the same category (**parallel lists**).
- Returns `l_categories, l_keywords` (a tuple, unpacked by the caller).

### Ex. 3 `Document_Reader(filename)` (slide 3 — yours)
```python
clean = ""
for c in text:
    if c.isalnum():
        clean = clean + c.lower()
    else:
        clean = clean + " "
l_words = clean.split()
```
- Letters and digits are kept, in lowercase; **every other character becomes a space**; `split()` cuts at the spaces (several in a row make no empty words).
- `"NASA-team couldn't"` → `"nasa team couldn t"` → `['nasa', 'team', 'couldn', 't']` (exactly the statement's example).
- Order and repeated words are kept.

### Ex. 4 `Count_Frequencies(l_words, l_categories, l_keywords)` (slide 4 — Júlia)
- **Loop 1**: for each category i, an inner dictionary with every keyword at 0 → the statement's "0 if it doesn't appear", and no `KeyError` later.
- **Loop 2**: for each word, for each category i, `if word in l_keywords[i]` → `+= 1`. `in` on a set compares **whole words**: "teams" is not "team".
- Returns `{category: {keyword: count}}`.

### Ex. 5 `Classify_Doc(d_frequencies)` (slide 5 — Júlia)
- **Loop 1**: `d_totals[category]` = sum of its keyword counts; `total_all` = sum of all.
- **Loop 2**: `exact_percentage = d_totals[category] * 100 / total_all` only if `total_all > 0`, else 0 (no division by zero).
- `d_votes[category] = (count, round(exact_percentage))` — the tuple stores the **rounded** value.
- `if exact_percentage > 50: doc_category = category` — the decision uses the **exact** value. Starts as `"UNKNOWN"`.
- Returns `d_votes, doc_category`.

### Ex. 6 the main program (slide 6 — yours)
| Step | Code | What it does |
|---|---|---|
| 1 | `DocClass_Welcome()` | the message |
| 2–3 | `while len(l_categories) == 0:` + `try`/`except FileNotFoundError` | asks the keywords file until it exists **and** has categories |
| 4 | `while not Folder_Has_Txt(folder_name):` | asks the folder until it exists and has a txt file |
| — | counters | `total_txt`, `d_category_docs` (each category + UNKNOWN at 0), `d_keyword_totals` (each keyword at 0) |
| 5 | `for file_name in sorted(os.listdir(folder_name)):` | every name, alphabetically |
| | `file_path = os.path.join(folder_name, file_name)` | the full path (mandatory) |
| | `if Is_Txt(file_name):` Ex. 3 → 4 → 5, then `Line_Of_Document` | one line per article |
| | `else:` "Attention: the following non txt file has been detected: …" | the `.docx` and the `.png` |
| 6 | percentages with `"{0:.2f}".format(...)`; top 10 | the statistics file |

**Helpers:** `Is_Txt` (`file_name[-4:].lower() == ".txt"`), `Folder_Has_Txt` (a search: stops at the first txt), `Line_Of_Document` (builds `news_01.txt: music(football:0%, …): album:0, …`, keywords alphabetical).

**Top 10:** two parallel lists, keywords in alphabetical order and their totals. Ten times: find the position of the maximum (strict `>`, so a tie keeps the first, which is the alphabetical one), write it, `del` it from both lists.

---

## 3. Every concept in depth (what to say if they dig)

### 3.1 Why a set for the keywords
- The only question asked of a keyword collection is **"is this word a keyword?"**.
- A **set** stores each element by its **hash** (a number computed from the value), so `word in s` jumps straight to where the word would be: about the same time for 9 keywords or 9,000. A **list** compares one by one.
- A set also **can't hold duplicates**: a keyword repeated in the file is stored once.
- Cost: no order (the output sorts the keywords alphabetically for that reason) and no positions.

### 3.2 Why a dictionary of dictionaries for the counts
- `d_frequencies["space"]["nasa"]` reads as "the count of nasa in space": **each number carries its own labels**.
- A dictionary finds a value by its **key**, not its position. Keys must be **immutable / hashable** (strings here); values can be anything (here another dictionary).
- Since Python 3.7 dictionaries keep **insertion order**, so the categories come out in the keywords file's order.
- It's exactly the statement's required return type.

### 3.3 Parallel lists
- `l_categories[i]` and `l_keywords[i]` describe the same category. That's why `Count_Frequencies` loops by index `for i in range(len(l_categories))`: the position links the two lists.
- Risk: if one list were changed without the other, they'd go out of step. (Alternative: one dictionary `{category: set}` — slide 9.)

### 3.4 Encodings
- A file is bytes; an **encoding** is the table that turns bytes into characters. English letters are the same in UTF-8 and Windows-1252; accents and curly quotes (`é`, `’`) are not.
- **36 articles are UTF-8** (or plain ASCII); **news_01, 10, 18 and 26 are Windows-1252**. Read as UTF-8, they raise `UnicodeDecodeError`.
- Why try UTF-8 first: a Windows-1252 file is almost never valid UTF-8, but most bytes are valid Windows-1252, so reading UTF-8 first and falling back is the safe order.
- Detail: Windows-1252 leaves 5 bytes undefined (`81 8D 8F 90 9D`), so even the fallback can fail on a strange file. None of the 40 does.
- Without `encoding=`, Python uses the computer's default, which differs between Windows and Mac: always give it.

### 3.5 Exceptions
- **`try`/`except`**: run risky code; if a given error happens, jump to the `except`.
- Ours: `except:` → `raise FileNotFoundError` (the statement's own model). The bare `except` also catches "it's a folder" or "no permission", and turns them into the one error the main expects.
- **`raise`** creates an error on purpose; the **main** catches it and asks again.
- `except UnicodeDecodeError:` catches only the encoding problem.
- In the main's file loop: `try` → `except FileNotFoundError: print(...)` → **`else:`** runs only if there was no error.

### 3.6 Percentages, rounding and the 50 % rule
- The tuple stores `round(exact)`, but the decision uses `exact > 50`. Example: 50.4 % → stored 50, but **classified** (50.4 > 50). Comparing the rounded value would wrongly say UNKNOWN.
- **Strictly** greater: 50 % exactly (a 2–2 tie) is UNKNOWN.
- Percentages add up to 100, so **at most one** category can pass 50 %: no need to search for the maximum.
- **Rounded percentages may not add to 100**: three categories with 1 hit each → 33, 33, 33 (= 99). That's normal rounding.
- Python's `round` rounds halves to the **even** number: `round(12.5)` = 12, `round(13.5)` = 14 ("banker's rounding"). None of the 40 articles hits an exact half.

### 3.7 The `os` module
| Function | Gives |
|---|---|
| `os.listdir(folder)` | the **names** inside the folder, no order guaranteed (we `sorted` them) |
| `os.path.isdir(x)` / `os.path.isfile(x)` | True if x exists and is a folder / a file |
| `os.path.join(folder, name)` | `docsNews2026/news_01.txt` on Mac, `docsNews2026\news_01.txt` on Windows |

Why `join` is mandatory: `listdir` gives only the name; to open it you need the folder in front, with the right separator for the system.

### 3.8 Statistics and the top 10
- A keyword is counted **once per document** in the folder totals, even if it belonged to two categories (it's one word in the text). In this keywords file no keyword is in two categories (60 keywords, all distinct), so it never happens here.
- The top 10 uses the course's **running maximum** 10 times, deleting the winner each time. Ties: strict `>` keeps the first found, and the list is alphabetical → ties come out alphabetically (`covid` beats `disease` and `singer`, all at 11).

### 3.9 Program structure
- **Functions before `if __name__ == "__main__":`, main under it** (the statement's template). The guard means: run the main only when this file is run directly, not when another file imports it.
- **Procedure vs function**: `DocClass_Welcome` is a procedure (prints, no `return`); the others return values.
- Names follow the statement exactly; variables follow **PEP 8** (lowercase with `_`).

### 3.10 How fast it is
- The work is roughly **words × categories** set lookups: 14,750 words in the 40 articles × 7 categories. The whole folder is classified in about **0.01 s** on a laptop.

### 3.11 Results on the professor's data
- 40 txt files: football 15.00 %, space 12.50 %, health 15.00 %, weather 15.00 %, elections 15.00 %, music 12.50 %, aviation 10.00 %, UNKNOWN 5.00 % (news_06 and news_30: **not a single keyword** in 366 and 398 words).
- Top keyword: `space`, 73 hits; then club 27, flight 23, nasa 20.
- The `.docx` and `.png` get the "Attention" line.

---

## 4. The script, slide by slide

*Who speaks: slide 1 together · **you 2–3** · Júlia 4–5 · **you 6–7** · Júlia 8–9. Learn **all nine**: the professors can ask either of you about any slide. Speak to the professors, not to the slide. About 1 minute per slide; the whole talk ≈ 9–10 minutes. Point at the code line you're talking about.*

**Slide 1 — Cover (together)**
> **Júlia:** "Good morning. We're Júlia and Sebastián, and this is our Project 1."
> **You:** "It's a Python program that classifies news articles by counting how many times each topic's keywords appear. I'll start with how it reads the keywords and the articles; Júlia will explain how it counts and decides the category; I'll show the main program and the results; and Júlia will finish with other data structures we could have used."

**Slide 2 — `Read_Categories_Keywords` (you)**
> "The program starts with `DocClass_Welcome`, which prints the introduction the statement asks for. Then `Read_Categories_Keywords` reads the keywords file. Each line has the category before the colon and the keywords after it. We split at the colon; `split()` with no argument handles keywords separated by several spaces and spaces at the end of the line, and `set()` removes duplicates. The category and its set are appended at the same time, so both lists share the same index. That's why we call them parallel lists."

**Slide 3 — `Document_Reader` and `Read_Text_File` (you)**
> "Both files are read by one helper, `Read_Text_File`. Four of the forty articles are saved in Windows-1252, not UTF-8. So we try UTF-8, and if reading raises `UnicodeDecodeError`, we reopen the file as Windows-1252. `Document_Reader` then goes character by character: letters and digits are kept in lowercase, anything else becomes a space. A final `split()` gives the words in their original order. For example, 'NASA-team couldn't' becomes nasa, team, couldn, t, exactly as in the statement. Now Júlia will explain how we count the keywords."

**Slide 4 — `Count_Frequencies` (Júlia)**
> "The first loop builds a dictionary for each category, with every keyword at zero, so a keyword that never appears still shows zero. The second loop checks each word of the article against each category's keyword set and adds one where it matches. Membership compares whole words, so 'teams' doesn't count as 'team'. The result is a dictionary of dictionaries: first the category, then the keyword. Next, how we decide the category."

**Slide 5 — `Classify_Doc` (Júlia)**
> "Classify_Doc has two steps. First, it adds up the hits of each category and the total of all the hits. Second, it computes each category's share of the total. If there are no hits at all, every share is zero, so we never divide by zero. We store the count and the **rounded** share in `d_votes`, but we decide with the **exact** share, because the statement says to compare before rounding: 50.4 % rounds to 50 but should still win. A category wins only if it has strictly more than half of the hits. Since all the shares add up to 100, at most one category can pass 50 %, so we don't need to look for a maximum. If none passes, the label stays UNKNOWN. Sebastián will now show the main program."

**Slide 6 — the main program (you)**
> "Thanks. The main follows the statement's steps. It asks for the keywords file until it exists and has categories, and for the folder until it exists and contains at least one text file. Then, for every file in the folder, in alphabetical order, it builds the path with `os.path.join`, which the statement makes mandatory so the path works on Windows and Mac. A text file goes through Exercises 3, 4 and 5, and `Line_Of_Document` writes its line. Any other file gets the 'Attention' line. While classifying, we count the documents of each category and the hits of each keyword in the whole folder. The statistics file writes the shares with two decimals, and the top 10 is found by picking and removing the largest count ten times. Ties are broken alphabetically."

**Slide 7 — results (you)**
> "This is a real line from the output, for news_01. It gives the label, music; every category's share, in the keywords file's order; and the counts of the music keywords. 'Song' appears twice and 'singer' once, so music has 3 of 3 hits: 100 %. In the whole folder, 40 text files were classified, and 2 are UNKNOWN: news_06 and news_30 contain none of the keywords at all. The most frequent keyword is 'space', with 73 hits. We also tested a missing input, which asks again, and an exact 50/50 tie, which stays UNKNOWN. Júlia will finish with the alternative data structures."

**Slide 8 — nested list alternative (Júlia)**
> "The statement asks us to propose other data structures. The obvious one is the statement's own example: a list of lists instead of the dictionary of dictionaries. Each row is a category and each position a keyword, so `freq[i][j]` is the count of keyword j in category i. The access is direct by position. The cost is that the numbers mean nothing on their own: we must keep the category list and each keyword list in exactly the same order as the counts, while the dictionary carries the names next to the counts."

**Slide 9 — other alternatives (Júlia)**
> "Five more. Keyword lists instead of sets would keep the file's order, but checking a word means scanning the list, and duplicates could appear. A dictionary from category to its keyword set would keep each name next to its set, which removes the risk of the parallel lists getting out of step. A list of (category, keyword, count) tuples is easy to sort for a report, but finding one count means scanning. Two lists for the counts and shares would replace the tuples, but must stay aligned with the labels. And a dictionary of word counts would count repeated words directly, but loses the word order the statement requires. The simplest change we'd try is the category-to-set dictionary. Thank you — we're happy to take questions."

---

## 5. Questions and answers

*Short answers you can say out loud. The first group is the most likely.*

### About your code
1. **Why do you use a set for the keywords?** — Because the only operation is "is this word a keyword?", and a set answers that directly by hashing, without scanning; it also removes duplicate keywords.
2. **Why does `Count_Frequencies` loop with `range(len(...))` and not `for category in l_categories`?** — Because we need the same position in two lists: category i goes with keyword set i.
3. **Why do you put every keyword at 0 first?** — The statement asks for 0 when a keyword doesn't appear, and `+= 1` on a key that doesn't exist would raise `KeyError`.
4. **What happens if a document has no keywords?** — `total_all` is 0, so we skip the division, every share is 0 %, and the label is UNKNOWN. That happened with news_06 and news_30.
5. **Why compare before rounding?** — The statement says so, and it changes the result near 50 %: 50.4 % rounds to 50 but is more than half.
6. **Can two categories both pass 50 %?** — No: the shares add up to 100, so if one has more than half, the rest together have less than half.
7. **What if two categories have exactly 50 %?** — Neither is strictly greater than 50, so UNKNOWN. We tested it.
8. **Why do you read in two encodings?** — Four articles are saved in Windows-1252; reading them as UTF-8 raises `UnicodeDecodeError`. We try UTF-8 first and fall back.
9. **Why UTF-8 first and not Windows-1252 first?** — Almost any byte sequence is valid Windows-1252, so it would "succeed" on a UTF-8 file and turn accents into wrong characters. A Windows-1252 file with accents is almost never valid UTF-8, so UTF-8 first detects the problem.
10. **What does `os.path.join` do and why is it mandatory?** — It joins the folder and the file name with the right separator for the system (`/` on Mac, `\` on Windows), so the program works on both.
11. **Why do you sort `os.listdir`?** — `listdir` has no guaranteed order; sorting makes the output the same on every computer.
12. **How does `Document_Reader` treat "couldn't" or "15-year-old"?** — Every non-letter, non-digit is a separator: couldn / t; 15 / year / old. That's the statement's own example.
13. **Is "teams" counted as "team"?** — No, `in` on a set compares whole words, as the statement requires.
14. **How do you break ties in the top 10?** — Alphabetically: the list is sorted alphabetically, and the strict `>` keeps the first maximum. covid, disease and singer all have 11; covid is 10th.
15. **What does the bare `except` do in `Read_Text_File`?** — Any failure to open the file (missing, a folder, no permission) becomes the `FileNotFoundError` the main expects, which is the statement's model on page 7.
16. **What is `if __name__ == "__main__":` for?** — The main runs only when the file is executed directly, not when it's imported by another program (for example the professor's corrector importing our functions).
17. **Why `"{0:.2f}".format(x)`?** — The statement asks for two decimals always: 12.5 prints as 12.50.
18. **Why is `DocClass_Welcome` a procedure?** — It only prints; it has no result to return.
19. **What if the folder name ends with `/`?** — The output file name uses the folder name without the final slash.
20. **What happens with the `.docx` and the `.png`?** — `Is_Txt` is False, so they're not read; the "Attention" line is written for each.
21. **What if the keywords file has a blank line or a line without a colon?** — It's skipped; only lines with a colon and a name become categories.
22. **What if the keywords file is empty?** — `l_categories` comes back empty, the program prints "the file contains no data" and asks again.
23. **How long does it take?** — About a hundredth of a second for the 40 articles: roughly 14,750 words × 7 category checks.

### About the concepts (more general)
24. **Is this machine learning?** — No. It's a rule-based classifier: the categories and keywords are given. A machine-learning classifier would *learn* which words matter from labelled examples (supervised learning).
25. **Supervised vs unsupervised?** — Supervised learns from labelled data (documents with their category); unsupervised finds structure without labels (for example, clustering similar articles).
26. **How would you make the classifier better?** — Count word forms together ("goal" and "goals": "goal" appears 17 times in these articles and isn't a keyword); ignore stop words; weight rare words more than common ones (TF-IDF); or learn the keywords from labelled examples (for example a Naive Bayes classifier).
27. **Why might an article be misclassified?** — A keyword can appear in an unrelated context ("launch" a product, not a rocket), and the rule only looks at counts, not meaning.
28. **What's the difference between a list, a tuple, a set and a dictionary?** — List: ordered, changeable, by position. Tuple: ordered, unchangeable. Set: unordered, unique elements, fast membership. Dictionary: key → value, fast lookup by key.
29. **What can be a dictionary key or a set element?** — Only immutable (hashable) values: numbers, strings, tuples of those. Not lists, sets or dictionaries.
30. **Why do the percentages in one line sometimes not add to 100?** — Each is rounded separately: three equal shares give 33 + 33 + 33 = 99.
31. **What does `round(2.5)` give?** — 2: Python rounds halves to the even number.
32. **What's the complexity?** — Proportional to the number of words times the number of categories, because each set check is constant time on average.
33. **Why not `collections.Counter` or `with open(...)`?** — We used only the course material; both would work (`Counter` counts all words, `with` closes the file automatically).
34. **How did you test it?** — With every example in the statement (Ex. 2–5, same outputs), with wrong file and folder names, with a 50/50 tie, with a keywords file of 3 different categories, and by recounting the top 10 with an independent method.
35. **What was hardest?** — The two encodings, defining a "word", and matching the exact output formats the corrector compares.
36. **Who did what?** — Be honest and specific about your own part (prepare one sentence).

### About the alternatives (slides 8–9)
37. **Which alternative would you choose?** — The category-to-set dictionary: it removes the parallel lists and their risk of going out of step, and lookup by name is direct. But the statement fixes the types at the function boundaries, so we kept them.
38. **Why not a list of lists everywhere?** — Fast by position, but the numbers lose their names: every list must stay in the same order, and the output would need the names re-attached.
39. **Advantage of a list of tuples?** — Easy to sort and print as a report; the cost is a full scan to find one count.
40. **Could `l_words` be a dictionary of counts?** — It would make counting faster, but loses the order of the words, which the statement requires from `Document_Reader`.

### If they ask something you don't know
- Say what you **do** know, then: "I'm not sure about that detail; I'd check it by running…" Never invent.
- Two honest open points you can mention yourselves: the statement's example writes `UNKNOWN (` with a space while its format line has none (we followed the format line), and the statement gives no tie rule for the top 10 (we chose alphabetical).
