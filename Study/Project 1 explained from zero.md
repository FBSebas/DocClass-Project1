# Project 1 explained from zero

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
