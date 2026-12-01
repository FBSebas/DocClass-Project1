# Project 1 — everything for the presentation

**In this PDF:** 1. The project explained from zero (Parts A–E) · 2. Your questions, answered · 3. **The script, slide by slide** and **40 questions with answers** · 4. The morning cheat sheet. Slide 1 together · **you 2–3** · Júlia 4–5 · **you 6–7** · Júlia 8–9.

# 1. Project 1 explained from zero

*For someone who has studied up to lists and tuples. First the big picture (what the project is trying to do), then the few new tools it uses, then one tiny example followed through the whole program, then every piece of code: what it does in plain words, line by line, and what every word means. Every output shown here was produced by running the real code.*

---

## Part A. The big picture

### A.1 The problem
A news website has thousands of articles. Someone has to put each one in the right section: football, space, health, weather, elections, music, aviation. Doing it by hand is slow, so we want a **program that decides the topic of each article by itself**. That job is called **document classification**.

### A.2 The idea, as a person would do it
Imagine a person with a highlighter and seven short lists of words:

| Topic | Its words (the **keywords**) |
|---|---|
| football | football, fifa, uefa, club, goals, league, goalkeeper, midfielder, defender |
| space | nasa, space, orbit, planet, spacecraft, telescope, astronaut, launch |
| … | (five more topics, 60 keywords in total) |

The person reads an article and, every time a word from one of the lists appears, makes a tally mark next to that topic. At the end:
- if **one topic has more than half of all the tally marks**, the article belongs to that topic;
- if no topic has more than half, the person writes **UNKNOWN** (not sure).

**Our program does exactly this**, for 40 articles, in a hundredth of a second.

### A.3 What goes in and what comes out
**In** (given by the professor):
1. `keywords_2026.txt`: one line per topic, like `space: nasa space orbit planet spacecraft telescope astronaut launch`.
2. The folder `docsNews2026/`: 40 articles as `.txt` files, plus a Word file and a picture (to check the program ignores them).

**Out** (written by our program):
1. `docsNews2026_DocClassification.txt`: one line per article, for example:
   `news_01.txt: music(football:0%, space:0%, health:0%, weather:0%, elections:0%, music:100%, aviation:0%): album:0, band:0, concert:0, guitarist:0, music:0, singer:1, song:2, songs:0`
   Read it as: *article news_01 is about music; here is each topic's share of the tally marks; here is how many times each music word appeared.*
2. `docsNews2026_DCStatistics.txt`: how many articles went to each topic (in %), and the 10 most frequent keywords in the whole folder.

### A.4 How the program is organised
The statement splits the job into **six exercises**. Each one is a **function**: a small named piece of code that does one job (Part B explains functions). The last one, the **main program**, is the boss that calls the others in order:

```mermaid
flowchart TD
    A[keywords file] -->|Ex. 2 read the topics and their words| B[list of topics + list of word groups]
    C[one article] -->|Ex. 3 cut it into words| D[list of words]
    D -->|Ex. 4 count the tally marks| E[counts per topic and word]
    B --> E
    E -->|Ex. 5 decide the topic| F[shares + topic]
    F -->|Ex. 6 main, for every article| G[classification file]
    F -->|Ex. 6 main, at the end| H[statistics file]
```

Ex. 1 is just the welcome message printed at the start.

### A.5 Why it's interesting (what to say if they ask "what is this for?")
- It's a simple form of what news sites, email spam filters and search engines do.
- Real systems use **machine learning**: they *learn* which words matter from thousands of articles that people already labelled. Ours doesn't learn anything: the topics and their words are given to it. That's called a **rule-based** classifier.

---

## Part B. The new tools the project uses (just enough to explain them)

You know variables, `if`, loops, strings, lists and tuples. The project also uses the tools below. For each one: what it is, a tiny example, and where it appears in the project.

### B.1 Functions: `def`, parameters, `return`
A **function** is a named block of code you can run whenever you want by writing its name. It's like a machine: things go in, a result comes out.

```python
def double(n):        # def = "define"; double = the name; n = what goes in
    return n * 2      # return = what comes out

x = double(5)         # calling it: x becomes 10
```
- **`def`**: starts a function. **Parameter** (`n`): the name for the value that comes in. **Argument** (`5`): the actual value you send when you call it.
- **`return`**: sends the result back to whoever called the function. The function stops there.
- A function can return **two things at once**: `return a, b` sends a tuple, and the caller writes `x, y = f()` to catch both (you know tuples: this is *unpacking*).
- A **procedure** is a function with no `return`: it does something (prints, writes a file) but gives nothing back. `DocClass_Welcome` is one.

**In the project:** every exercise is a function, with exactly the name the statement gives.

### B.2 Files: `open`, `read`, `write`, `close`
```python
f = open("kw.txt", "r", encoding="utf-8")   # open the file to read ("r")
text = f.read()                              # the whole file as one string
f.close()                                    # close it when done
```
**Where does `f` come from?** *(your question)* `f` is **not** a special word: it's an ordinary variable name **we** chose, like `x`. `open(...)` is a function that comes with Python. It opens the file and **returns** a "file object", a handle connected to the file. `f = …` just stores that handle in a variable called `f`. `banana = open(...)` would work the same. `f.read()` means "ask that handle for the text", the same way `s.lower()` asks a string `s` for its lowercase version. `f` is only the usual short name for "file".

- `"r"` = read; `"w"` = write (it **erases** the file first if it exists).
- `f.write("hello\n")` writes text into a file opened with `"w"`; `"\n"` is the line break.
- **Encoding**: a file is stored as numbers (bytes). The encoding is the table that turns those numbers into letters. Normal English letters are the same in every table, but accents and curly quotes (`é`, `’`) are not. **UTF-8** and **Windows-1252** are two such tables. 36 articles are UTF-8; 4 (news_01, 10, 18, 26) are Windows-1252. Reading a Windows-1252 file as UTF-8 gives an error, so we try UTF-8 first and switch if it fails.

### B.3 Handling errors: `try`, `except`, `raise`
When something goes wrong (a file doesn't exist), Python stops the program with an **error** (an **exception**), for example `FileNotFoundError`. To stop that from killing the program:
```python
try:
    f = open("nope.txt", "r")    # try this risky line
except:
    print("not found")           # if it fails, do this instead
```
- **`try:`** = "try the following". **`except:`** = "if it went wrong, do this". **`except UnicodeDecodeError:`** = only for that specific error.
- **`raise FileNotFoundError`** = *create* that error on purpose, to pass the bad news up to whoever called the function. The main program catches it and asks the user again.
- **`else:`** after `except` = "only if nothing went wrong".

### B.4 Sets
A **set** is like a list, but **without repeated elements and without positions**, written with `{ }`.
```python
s = {"nasa", "orbit", "nasa"}
print(s)                 # {'nasa', 'orbit'}  (the repeat is gone; order may vary)
print("nasa" in s)       # True
```
- You can't do `s[0]`: no positions.
- Asking **`"word" in s`** is **very fast**, much faster than in a list, because a set doesn't check one by one.
- `set(a_list)` turns a list into a set.

**In the project:** each topic's keywords are stored as a set, because the only question we ask is "is this word one of the keywords?"

### B.5 Dictionaries
A **dictionary** stores pairs **key → value**. You find a value by its key (a name), not by a position.
```python
d = {"nasa": 2, "orbit": 1}
print(d["nasa"])         # 2
d["planet"] = 0          # adds a new pair
d["nasa"] += 1           # changes a value: now 3
for key in d:            # goes through the keys: nasa, orbit, planet
    print(key, d[key])
```
- Like a real dictionary: you look up the word (key) to get its meaning (value).
- Asking for a key that doesn't exist (`d["moon"]`) gives a `KeyError`. That's why the project first creates every key with 0.

### B.6 A dictionary inside a dictionary
The value of a key can be another dictionary:
```python
d_frequencies = {"space": {"nasa": 2, "orbit": 1}, "football": {"club": 1}}
print(d_frequencies["space"]["nasa"])   # 2
```
Read `d_frequencies["space"]["nasa"]` left to right: "in the space part, the count of nasa". Same idea as a list of lists, `L[i][j]`, but with names instead of numbers.

### B.7 The `os` module: folders
`import os` at the top gives tools to work with folders:
| Code | What it gives |
|---|---|
| `os.listdir("docsNews2026")` | a list of the names of everything in that folder |
| `os.path.isdir(x)` | True if `x` is an existing folder |
| `os.path.isfile(x)` | True if `x` is an existing file |
| `os.path.join("docsNews2026", "news_01.txt")` | `"docsNews2026/news_01.txt"` on Mac (with `\` on Windows): the full path to the file |

### B.8 Small things you'll see
| Word | Meaning | Example |
|---|---|---|
| `.lower()` | the same text in lowercase | `"NASA".lower()` → `"nasa"` |
| `.isalnum()` | True if the character is a letter or a digit | `"a".isalnum()` True, `"-".isalnum()` False |
| `.split()` | cut a string into a list of words at spaces | `" nasa orbit ".split()` → `['nasa', 'orbit']` |
| `.split(":")` | cut at every `:` | `"space: nasa".split(":")` → `['space', ' nasa']` |
| `", ".join(L)` | glue a list of strings with `", "` between them | `", ".join(["a", "b"])` → `"a, b"` |
| `+=` | add to what's there | `x += 1` is `x = x + 1` |
| `del L[pos]` | delete the element at that position | |
| `sorted(L)` / `L.sort()` | in alphabetical/number order | |
| `round(x)` | nearest whole number | `round(74.6)` → 75 |
| `"{0:.2f}".format(x)` | the number with exactly 2 decimals | `12.5` → `"12.50"` |
| `str(5)` | the number as text, so it can be glued to other text | |
| `if __name__ == "__main__":` | "run the part below only when this file is run directly" (Part D.10) | |

---

## Part C. One tiny example, followed through the whole program

A tiny keywords file with 2 topics:
```
space: nasa orbit planet
football: club goals league
```
A tiny article `a1.txt`:
```
NASA sent a probe into orbit. The club celebrated: NASA, again!
```

| Step | Function | Result (real output) |
|---|---|---|
| 1 | `Read_Categories_Keywords("kw.txt")` | `['space', 'football']` and `[{'nasa', 'orbit', 'planet'}, {'club', 'goals', 'league'}]` |
| 2 | `Document_Reader("a1.txt")` | `['nasa', 'sent', 'a', 'probe', 'into', 'orbit', 'the', 'club', 'celebrated', 'nasa', 'again']` |
| 3 | `Count_Frequencies(...)` | `{'space': {'nasa': 2, 'orbit': 1, 'planet': 0}, 'football': {'club': 1, 'goals': 0, 'league': 0}}` |
| 4 | `Classify_Doc(...)` | votes `{'space': (3, 75), 'football': (1, 25)}`, topic `space` |
| 5 | `Line_Of_Document(...)` | `a1.txt: space(space:75%, football:25%): nasa:2, orbit:1, planet:0` |

*(The order of the words inside a set, and of the keywords inside these dictionaries, can come out different on each run: sets keep no order. The numbers are always the same.)*

In words: the article has 4 keyword hits (nasa ×2, orbit ×1 for space; club ×1 for football). Space has 3 of 4 = 75 %, which is more than half, so the article is **space**.

---

## Part D. The code, piece by piece

For each piece: **what it's for** → **the code** → **line by line in plain words** → **the words in it**.

### D.1 `Read_Text_File(filename)` — open a file in either encoding
**What it's for:** both the keywords file and the articles need "open this file and give me all its text". Because some articles are in a different encoding, this is a little tricky, so it's written once and used twice.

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
**Line by line:**
1. Define a function called `Read_Text_File` that receives the name of a file.
2–3. Try to open the file for reading, as UTF-8.
4–5. If it couldn't even be opened (it doesn't exist), raise the "file not found" error so the main program knows.
6–7. Try to read all its text.
8. If reading fails because the letters aren't UTF-8…
9–11. …close it, open it again as Windows-1252, and read it again.
12. Close the file.
13. Give the text back.

**Words:** `def` (define a function) · `filename` (parameter: the name received) · `try`/`except` (try, and what to do if it fails) · `open(…, "r", encoding=…)` (open for reading with that letter table) · `raise` (create an error on purpose) · `FileNotFoundError` (the "no such file" error) · `f.read()` (all the text) · `UnicodeDecodeError` (the "these bytes aren't valid in this encoding" error) · `f.close()` · `return`.

### D.2 Ex. 1 `DocClass_Welcome()` — the welcome message
**What it's for:** print the introduction the statement gives, word for word (the corrector compares the text).
```python
def DocClass_Welcome():
    print("Document Classification is typically used in Document Processing for")
    ...
```
**Plain words:** a procedure (no `return`, no parameters) that only prints lines. Empty `()` = it receives nothing.

### D.3 Ex. 2 `Read_Categories_Keywords(filename)` — read the topics and their words
**What it's for:** turn the keywords file into two lists the program can use: the topic names, and each topic's words.

```python
def Read_Categories_Keywords(filename):
    l_categories = []
    l_keywords = []
    text = Read_Text_File(filename)
    for line in text.split("\n"):
        if ":" in line:
            parts = line.split(":")
            l_name = parts[0].split()
            if len(l_name) > 0:
                l_categories.append(l_name[0].lower())
                l_keywords.append(set(parts[1].lower().split()))
    return l_categories, l_keywords
```
**Line by line** (with the line `space: nasa orbit planet`):
1. Define the function; it receives the file's name.
2–3. Two empty lists: one for the topic names, one for their word groups.
4. Get the whole file as text (with our helper from D.1).
5. Cut the text into lines and go through them one by one.
6. Only lines with a colon are topic lines (an empty line is skipped).
7. Cut the line at the colon: `['space', ' nasa orbit planet']`.
8. The part before the colon, without spaces: `['space']`.
9. Only if there really is a name there…
10. …add the name, in lowercase, to the topics list.
11. …and add the words after the colon, lowercase, cut at the spaces, **as a set**: `{'nasa', 'orbit', 'planet'}`.
12. Give back both lists.

**Why the two lists match:** the name and its set are added at the same moment, so position 0 of both lists is space, position 1 is football, and so on. Two lists that match position by position are called **parallel lists**.

**Words:** `l_categories` (l_ = it's a list; the topic names) · `l_keywords` (list of sets of keywords) · `text.split("\n")` (cut at every line break) · `":" in line` (does the line contain a colon?) · `parts` (the two pieces) · `parts[0]` / `parts[1]` (before / after the colon) · `.split()` with nothing inside (cut at one or more spaces, ignore spaces at the ends) · `len(l_name) > 0` (the list isn't empty) · `.append` · `.lower()` · `set(...)` · `return a, b` (two results at once).

### D.4 Ex. 3 `Document_Reader(filename)` — cut an article into words
**What it's for:** turn an article into a clean list of words, so we can compare them with the keywords.

```python
def Document_Reader(filename):
    text = Read_Text_File(filename)
    clean = ""
    for c in text:
        if c.isalnum():
            clean = clean + c.lower()
        else:
            clean = clean + " "
    l_words = clean.split()
    return l_words
```
**Line by line:**
1. Define the function; it receives the article's file name.
2. Get all its text.
3. Start an empty string we'll build letter by letter.
4. Go through the text one character at a time.
5–6. If it's a letter or a digit, add it in lowercase.
7–8. Anything else (space, comma, hyphen, apostrophe…) becomes a space.
9. Cut the clean text at the spaces into a list of words.
10. Give the list back.

**Example:** `NASA-team couldn't` → `nasa team couldn t` → `['nasa', 'team', 'couldn', 't']` (exactly the statement's own example).

**Why like this:** the statement says a word is "letters and/or digits", and **everything else separates words**. Instead of listing every possible symbol, we keep what *is* a word and turn the rest into spaces.

**Words:** `c` (one character) · `.isalnum()` (is it a letter or digit?) · `clean` (the text we build) · `l_words` (the list of words).

### D.5 Ex. 4 `Count_Frequencies(l_words, l_categories, l_keywords)` — count the tally marks
**What it's for:** for every topic and every one of its keywords, how many times it appears in the article.

```python
def Count_Frequencies(l_words, l_categories, l_keywords):
    d_frequencies = {}
    for i in range(len(l_categories)):
        d_frequencies[l_categories[i]] = {}
        for keyword in l_keywords[i]:
            d_frequencies[l_categories[i]][keyword] = 0
    for word in l_words:
        for i in range(len(l_categories)):
            if word in l_keywords[i]:
                d_frequencies[l_categories[i]][word] += 1
    return d_frequencies
```
**Line by line:**
1. Define the function; it receives the article's words, the topic names and their keyword sets.
2. An empty dictionary for the results.
3. For each topic position i (0, 1, 2…)…
4. …create an empty inner dictionary for that topic…
5–6. …and put every keyword of that topic in it with the count 0.
7. Then go through every word of the article.
8. For each topic position i…
9. …if the word is one of that topic's keywords…
10. …add 1 to that keyword's count in that topic.
11. Give the dictionary back.

**Why first set everything to 0:** the statement wants 0 for keywords that never appear, and adding 1 to a key that doesn't exist would crash (`KeyError`).

**Why `for i in range(len(...))`:** we need the **position**, because topic i in one list goes with keyword set i in the other list (parallel lists).

**Words:** `d_frequencies` (d_ = dictionary; the counts) · `range(len(l_categories))` (positions 0 … number of topics − 1) · `l_categories[i]` (the name at position i) · `l_keywords[i]` (that topic's set) · `word in l_keywords[i]` (is the word in the set? whole words only: "teams" is not "team") · `+= 1` (add one).

### D.6 Ex. 5 `Classify_Doc(d_frequencies)` — decide the topic
**What it's for:** add up each topic's tally marks, turn them into percentages, and decide.

```python
def Classify_Doc(d_frequencies):
    d_totals = {}
    total_all = 0
    for category in d_frequencies:
        total_occurrences = 0
        for keyword in d_frequencies[category]:
            total_occurrences += d_frequencies[category][keyword]
        d_totals[category] = total_occurrences
        total_all += total_occurrences
    d_votes = {}
    doc_category = "UNKNOWN"
    for category in d_totals:
        if total_all > 0:
            exact_percentage = d_totals[category] * 100 / total_all
        else:
            exact_percentage = 0
        d_votes[category] = (d_totals[category], round(exact_percentage))
        if exact_percentage > 50:
            doc_category = category
    return d_votes, doc_category
```
**Line by line:**
1. Define the function; it receives the counts from Ex. 4.
2–3. A dictionary for each topic's total, and a counter for all the hits together.
4. For each topic…
5–7. …add up the counts of all its keywords…
8. …store that topic's total…
9. …and add it to the grand total.
10. A dictionary for the results ("votes").
11. Start by assuming the answer is UNKNOWN.
12. For each topic again…
13–14. …if there was at least one hit, its percentage = its total × 100 / grand total…
15–16. …otherwise 0 (we can't divide by zero).
17. Store the pair (total, rounded percentage).
18–19. If the **exact** percentage is more than 50, that topic is the answer.
20. Give back the votes and the topic.

**Two details worth explaining:**
- **Rounded vs exact:** we store the rounded number, but decide with the exact one. 50.4 % is shown as 50 %, yet it's more than half, so it must win.
- **Only one topic can pass 50 %:** all percentages add up to 100, so if one has more than half, the others together have less. No need to look for the biggest.

**Words:** `d_totals` (total per topic) · `total_all` (grand total) · `for category in d_frequencies` (goes through the dictionary's keys: the topic names) · `exact_percentage` · `round(...)` · `(a, b)` (a tuple) · `"UNKNOWN"` · `> 50` (strictly more: exactly 50 isn't enough).

### D.7 `Is_Txt(file_name)` — is it a text file?
```python
def Is_Txt(file_name):
    return file_name[-4:].lower() == ".txt"
```
**Plain words:** take the last 4 characters of the name (`"news_01.txt"[-4:]` is `".txt"`), lowercase them, and answer True if they are `.txt`. You know `[-4:]` from slicing.

### D.8 `Folder_Has_Txt(folder_name)` — does the folder exist and have a text file?
```python
def Folder_Has_Txt(folder_name):
    found = False
    if os.path.isdir(folder_name):
        l_files = os.listdir(folder_name)
        i = 0
        while i < len(l_files) and not found:
            if Is_Txt(l_files[i]) and os.path.isfile(os.path.join(folder_name, l_files[i])):
                found = True
            else:
                i += 1
    return found
```
**Plain words:** if the folder exists, get its list of names and look through them one by one, **stopping as soon as one is a real `.txt` file**. That's the search pattern you learned with lists (`while i < len(L) and not found`). Answer True or False.

### D.9 `Line_Of_Document(...)` — build one line of the report
```python
def Line_Of_Document(file_name, d_votes, doc_category, d_frequencies):
    l_parts = []
    for category in d_votes:
        l_parts.append(category + ":" + str(d_votes[category][1]) + "%")
    line = file_name + ": " + doc_category + "(" + ", ".join(l_parts) + ")"
    if doc_category != "UNKNOWN":
        l_counts = []
        l_names = []
        for keyword in d_frequencies[doc_category]:
            l_names.append(keyword)
        l_names.sort()
        for keyword in l_names:
            l_counts.append(keyword + ":" + str(d_frequencies[doc_category][keyword]))
        line = line + ": " + ", ".join(l_counts)
    return line
```
**Plain words:**
1. Make pieces like `"space:75%"` for every topic (`d_votes[category][1]` is the second item of the tuple: the rounded percentage).
2. Glue them: `a1.txt: space(space:75%, football:25%)`.
3. If the article has a topic, also add its keywords in alphabetical order with their counts: `: nasa:2, orbit:1, planet:0`.
4. Give the finished line back.

### D.10 Ex. 6 the main program
Everything under `if __name__ == "__main__":` runs when you start the program. (That line means "only when this file is run directly". If the professor's checker *imports* our file to test the functions one by one, the main doesn't start by itself.)

| Step | What happens, in plain words |
|---|---|
| 1 | `DocClass_Welcome()`: print the welcome. |
| 2–3 | Ask for the keywords file. If it doesn't exist (`FileNotFoundError`) or has no topics, print an error and **ask again** (a `while` that repeats until we have topics). |
| 4 | Ask for the folder; if it doesn't exist or has no `.txt` file, ask again. |
| — | Prepare the counters: how many text files, how many articles per topic (+ UNKNOWN), how many hits per keyword in the whole folder. |
| 5 | Open the report file for writing. For every name in the folder, in alphabetical order: build its full path with `os.path.join`; if it's a `.txt` file, run Ex. 3 → Ex. 4 → Ex. 5, write its line, and update the counters; if it isn't, write *"Attention: the following non txt file has been detected: …"*. |
| 6 | Open the statistics file: total text files, each topic's percentage of articles with two decimals, then the top 10 keywords. |

**The top 10, in plain words:** put all the keywords in alphabetical order with their totals next to them. Ten times: find the biggest total, write it, and remove it, so the next turn finds the next biggest. If two have the same total, the one that comes first alphabetically wins.

---

## Part E. Saying it on your slides (2, 3, 6, 7) in simple words

**Slide 2 (reading the keywords):** "The keywords file has one topic per line: the name, a colon, and its words. We cut each line at the colon. The name goes into one list; its words go into another list, as a set, which removes repeated words and makes checking a word very fast. We add both at the same time, so position 0 of both lists is the same topic."

**Slide 3 (reading the articles):** "Both files are opened by one helper. Some articles are saved in a different text format, Windows-1252, so if reading as UTF-8 fails, we open them again in that format. Then we go through the article character by character: letters and numbers are kept in lowercase, and anything else becomes a space. Cutting at the spaces gives the list of words in order."

**Slide 6 (main):** "The main program asks for the keywords file and the folder until both are valid. Then it goes through every file in the folder in alphabetical order. For a text file, it reads the words, counts the keywords, decides the topic and writes one line. Other files get a warning line. At the end, it writes the statistics: the share of articles per topic and the ten most frequent keywords."

**Slide 7 (results):** "Here is the real line for news_01: song appears twice and singer once, so music has 3 of the 3 hits, 100 %. Over the 40 articles, 2 are UNKNOWN because they contain no keyword at all, and the most frequent keyword is space, 73 times."


# 2. Your questions, answered

**Where does `f` come from?** `f` is a normal variable name we chose (short for "file"), like `x`. `open(...)` is a function that comes with Python, like `print` or `len`; it opens the file and gives back an **opened file** (a file object). `f = ...` keeps it so the next lines can use it: `f.read()` (give me all your text), `f.close()` (close yourself). `banana = open(...)` would work the same.

**What is `open` for?** The data (keywords, articles) is in separate files on the disk, which the program can't see. The three lines do what you'd do with a notebook on a shelf: take it and open it (`open`), read everything into a string (`text = f.read()`), close it and put it back (`f.close()`). After them, the file's text is inside the program as a normal string.

**Why no `def` for `open`?** `def` is for **making** a new function. `open` was already made by Python, so we only **use** it, like `len`. `variable = function(...)` means "use it and keep what it gives back": `n = len([3, 7, 1])`, `name = input("Name: ")`, `f = open("kw.txt", "r", encoding="utf-8")`. In the project, `def Read_Text_File` is ours (so it has `def`); inside it we use Python's `open`.

**Is `encoding=` a variable inside `f`?** No. Everything inside `open( ... )` is information given to `open`: which file, `"r"` for reading, and `encoding="utf-8"`, the name of an option with its value, exactly like `print("a", end="!")`.

**What is an encoding?** A file stores only **numbers**, not letters. An encoding is the **code book** that says which number is which letter. Normal letters have the same number in every code book (`cat` = 99 97 116 in both); special ones don't (`é` = 195 169 in UTF-8, 233 in Windows-1252). The file doesn't say which code book was used when it was saved, so Python must be told. Wrong code book → an error or garbage (`cafÃ©`). 36 articles are UTF-8, 4 are Windows-1252, so we try UTF-8 and, if it fails, read again as Windows-1252.

**What is `raise FileNotFoundError` for?** `Read_Text_File` only reads files; talking to the user is the main's job. So when a file can't be opened, it doesn't decide anything: it **raises** the error, which travels back up to the main, which catches it (`except FileNotFoundError:`), prints "Error: the file does not exist." and asks again. It also turns every opening problem (e.g. typing a folder name, which Python calls `IsADirectoryError`) into the one error the main listens for, so the program never crashes on a bad name.

**What is `else:` after `except` for?** In the main's article loop: `try` read + count + decide; `except` print a message if the file couldn't be read; `else` (only if nothing went wrong) write its line and count it in the statistics. Without it, a failed file would be written or counted without ever being classified.

**Why create every key with 0 first?** A dictionary is a set of labelled boxes. `d["moon"]` when there's no "moon" box → `KeyError`. Counting is `d["moon"] += 1`, which first **reads** the box, so the box must exist. `d["moon"] = 0` creates it (writing is allowed), then `+= 1` works. Also, the statement wants 0 for keywords that never appear.

**Round 1 of `Count_Frequencies`, step by step** (topics `space`, `football`):

| Step | `i` | keyword | `d_frequencies` after |
|---|---|---|---|
| start | | | `{}` |
| topic box | 0 | | `{'space': {}}` |
| keyword | 0 | nasa | `{'space': {'nasa': 0}}` |
| keyword | 0 | orbit | `{'space': {'nasa': 0, 'orbit': 0}}` |
| keyword | 0 | planet | `{'space': {'nasa': 0, 'orbit': 0, 'planet': 0}}` |
| topic box | 1 | | `{…, 'football': {}}` |
| keywords | 1 | club, goals, league | `{…, 'football': {'club': 0, 'goals': 0, 'league': 0}}` |

`i` is a topic's position: we need it because `l_categories[i]` (the name) and `l_keywords[i]` (its words) are at the same position in two lists.


# 3. The script and the questions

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


# 4. The morning cheat sheet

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
