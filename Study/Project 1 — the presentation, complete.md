# Project 1 — the presentation, complete

**Order:** 1. The project explained from zero · 2. Your code, line by line · 3. The script, slide by slide · 4. Questions and answers · 5. If they dig deeper · 6. Alternatives for every part of the code.
**Who speaks:** slide 1 together · **you 2–3** · Júlia 4–5 · **you 6–7** · Júlia 8–9. The one-page cheat sheet is a separate PDF.

# 1. The project explained from zero

### 1.A The big picture

#### A.1 The problem
A news website has thousands of articles. Someone has to put each one in the right section: football, space, health, weather, elections, music, aviation. Doing it by hand is slow, so we want a **program that decides the topic of each article by itself**. That job is called **document classification**.

#### A.2 The idea, as a person would do it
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

#### A.3 What goes in and what comes out
**In** (given by the professor):
1. `keywords_2026.txt`: one line per topic, like `space: nasa space orbit planet spacecraft telescope astronaut launch`.
2. The folder `docsNews2026/`: 40 articles as `.txt` files, plus a Word file and a picture (to check the program ignores them).

**Out** (written by our program):
1. `docsNews2026_DocClassification.txt`: one line per article, for example:
   `news_01.txt: music(football:0%, space:0%, health:0%, weather:0%, elections:0%, music:100%, aviation:0%): album:0, band:0, concert:0, guitarist:0, music:0, singer:1, song:2, songs:0`
   Read it as: *article news_01 is about music; here is each topic's share of the tally marks; here is how many times each music word appeared.*
2. `docsNews2026_DCStatistics.txt`: how many articles went to each topic (in %), and the 10 most frequent keywords in the whole folder.

#### A.4 How the program is organised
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

#### A.5 Why it's interesting (what to say if they ask "what is this for?")
- It's a simple form of what news sites, email spam filters and search engines do.
- Real systems use **machine learning**: they *learn* which words matter from thousands of articles that people already labelled. Ours doesn't learn anything: the topics and their words are given to it. That's called a **rule-based** classifier.

---

### 1.B The new tools the project uses (just enough to explain them)

You know variables, `if`, loops, strings, lists and tuples. The project also uses the tools below. For each one: what it is, a tiny example, and where it appears in the project.

#### B.1 Functions: `def`, parameters, `return`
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

#### B.2 Files: `open`, `read`, `write`, `close`
```python
f = open("kw.txt", "r", encoding="utf-8")   # open the file to read ("r")
text = f.read()                              # the whole file as one string
f.close()                                    # close it when done
```
**Where does `f` come from?** *(your question)* `f` is **not** a special word: it's an ordinary variable name **we** chose, like `x`. `open(...)` is a function that comes with Python. It opens the file and **returns** a "file object", a handle connected to the file. `f = …` just stores that handle in a variable called `f`. `banana = open(...)` would work the same. `f.read()` means "ask that handle for the text", the same way `s.lower()` asks a string `s` for its lowercase version. `f` is only the usual short name for "file".

- `"r"` = read; `"w"` = write (it **erases** the file first if it exists).
- `f.write("hello\n")` writes text into a file opened with `"w"`; `"\n"` is the line break.
- **Encoding**: a file is stored as numbers (bytes). The encoding is the table that turns those numbers into letters. Normal English letters are the same in every table, but accents and curly quotes (`é`, `’`) are not. **UTF-8** and **Windows-1252** are two such tables. 36 articles are UTF-8; 4 (news_01, 10, 18, 26) are Windows-1252. Reading a Windows-1252 file as UTF-8 gives an error, so we try UTF-8 first and switch if it fails.

#### B.3 Handling errors: `try`, `except`, `raise`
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

#### B.4 Sets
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

#### B.5 Dictionaries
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

#### B.6 A dictionary inside a dictionary
The value of a key can be another dictionary:
```python
d_frequencies = {"space": {"nasa": 2, "orbit": 1}, "football": {"club": 1}}
print(d_frequencies["space"]["nasa"])   # 2
```
Read `d_frequencies["space"]["nasa"]` left to right: "in the space part, the count of nasa". Same idea as a list of lists, `L[i][j]`, but with names instead of numbers.

#### B.7 The `os` module: folders
`import os` at the top gives tools to work with folders:
| Code | What it gives |
|---|---|
| `os.listdir("docsNews2026")` | a list of the names of everything in that folder |
| `os.path.isdir(x)` | True if `x` is an existing folder |
| `os.path.isfile(x)` | True if `x` is an existing file |
| `os.path.join("docsNews2026", "news_01.txt")` | `"docsNews2026/news_01.txt"` on Mac (with `\` on Windows): the full path to the file |

#### B.8 Small things you'll see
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

### 1.C One tiny example, followed through the whole program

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

# 2. Your code, line by line

For each piece: what it's for → the code → line by line in plain words → the words in it. Every output was produced by running the real code.

### 2.1 `Read_Text_File(filename)` — open a file in either encoding
**What it's for:** both the keywords file and the articles need "open this file and give me all its text". Because some articles are in a different encoding, this is a little tricky, so it's written once and used twice.

```python
 1 │ def Read_Text_File(filename):
 2 │     try:
 3 │         f = open(filename, "r", encoding="utf-8")
 4 │     except:
 5 │         raise FileNotFoundError
 6 │     try:
 7 │         text = f.read()
 8 │     except UnicodeDecodeError:
 9 │         f.close()
10 │         f = open(filename, "r", encoding="windows-1252")
11 │         text = f.read()
12 │     f.close()
13 │     return text
```
**Line by line:**
- **Line 1** — Define a function called `Read_Text_File` that receives the name of a file. *Why this way:* written once and called by both Ex. 2 and Ex. 3, instead of repeating the same code twice (the statement allows extra functions).
- **Lines 2–3** — Try to open the file for reading, as UTF-8. *Why this way:* the encoding is always given because the statement's hints say so (otherwise Python uses the computer's default, which differs between Windows and Mac). UTF-8 goes first because 36 of the 40 files use it, and because Windows-1252 accepts almost any bytes, so trying it first would never fail and would produce wrong letters.
- **Lines 4–5** — If it couldn't even be opened (it doesn't exist), raise the "file not found" error so the main program knows. *Why this way:* this is the statement's own model (p. 7). The bare `except` turns any opening problem (missing file, a folder, no permission) into the one error the main catches.
- **Lines 6–7** — Try to read all its text. *Why this way:* a separate `try`, because the encoding error happens when reading, not when opening.
- **Line 8** — If reading fails because the letters aren't UTF-8…
- **Lines 9–11** — …close it, open it again as Windows-1252, and read it again. *Why this way:* the first attempt is closed before reopening, so no file is left open.
- **Line 12** — Close the file. *Why this way:* files are always closed: the course rule, and it frees the file for the system.
- **Line 13** — Give the text back.

**Words:** `def` (define a function) · `filename` (parameter: the name received) · `try`/`except` (try, and what to do if it fails) · `open(…, "r", encoding=…)` (open for reading with that letter table) · `raise` (create an error on purpose) · `FileNotFoundError` (the "no such file" error) · `f.read()` (all the text) · `UnicodeDecodeError` (the "these bytes aren't valid in this encoding" error) · `f.close()` · `return`.


**Your questions about these lines, answered:**
- **Where does `f` come from?** `f` is a normal variable name we chose (short for "file"), like `x`. `open(...)` is a function that comes with Python, like `print` or `len`; it opens the file and gives back an **opened file** (a file object). `f = ...` keeps it so the next lines can use it: `f.read()` (give me all your text), `f.close()` (close yourself). `banana = open(...)` would work the same.
- **Why no `def` for `open`?** `def` is for **making** a new function. `open` was already made by Python, so we only **use** it, like `len`. `variable = function(...)` means "use it and keep what it gives back": `n = len([3, 7, 1])`, `name = input("Name: ")`, `f = open("kw.txt", "r", encoding="utf-8")`. In the project, `def Read_Text_File` is ours (so it has `def`); inside it we use Python's `open`.
- **Is `encoding=` a variable inside `f`?** No. Everything inside `open( ... )` is information given to `open`: which file, `"r"` for reading, and `encoding="utf-8"`, the name of an option with its value, exactly like `print("a", end="!")`.
- **What is an encoding?** A file stores only **numbers**, not letters. An encoding is the **code book** that says which number is which letter. Normal letters have the same number in every code book (`cat` = 99 97 116 in both); special ones don't (`é` = 195 169 in UTF-8, 233 in Windows-1252). The file doesn't say which code book was used when it was saved, so Python must be told. Wrong code book → an error or garbage (`cafÃ©`). 36 articles are UTF-8, 4 are Windows-1252, so we try UTF-8 and, if it fails, read again as Windows-1252.
- **What is `raise FileNotFoundError` for?** `Read_Text_File` only reads files; talking to the user is the main's job. So when a file can't be opened, it doesn't decide anything: it **raises** the error, which travels back up to the main, which catches it (`except FileNotFoundError:`), prints "Error: the file does not exist." and asks again. It also turns every opening problem (e.g. typing a folder name, which Python calls `IsADirectoryError`) into the one error the main listens for, so the program never crashes on a bad name.


**Technical notes (if they dig):**
- **`open(...)` returns a *file object*** (Python prints it as `<_io.TextIOWrapper name='kw.txt' mode='r' encoding='utf-8'>`). `f` is just the variable holding it; `.read()` and `.close()` are **methods** of that object (functions called with a dot).
- **`encoding="utf-8"` is a *keyword argument***: an option passed by name, like `end=""` in `print`. Without it, Python uses the operating system's default encoding, which differs between Windows and Mac.
- **`UnicodeDecodeError` appears at `read()`, not at `open()`**: opening only connects to the file; the bytes are turned into letters (decoded) when they are read. That's why there are two separate `try` blocks.
- **A bare `except:` catches every kind of error** (missing file, a folder instead of a file, no permission). `raise FileNotFoundError` then replaces it with the one error class the main program catches. This is the statement's own model (p. 7).
- **Why close the file:** an open file keeps a resource of the operating system busy; closing releases it. (`with open(...) as f:` closes automatically: beyond the course.)

### 2.2 Ex. 1 `DocClass_Welcome()` — the welcome message
**What it's for:** print the introduction the statement gives, word for word (the corrector compares the text).
```python
1 │ def DocClass_Welcome():
2 │     print("Document Classification is typically used in Document Processing for")
3 │     ...
```
**Plain words:** a procedure (no `return`, no parameters) that only prints lines. Empty `()` = it receives nothing.

### 2.3 Ex. 2 `Read_Categories_Keywords(filename)` — read the topics and their words
**What it's for:** turn the keywords file into two lists the program can use: the topic names, and each topic's words.

```python
 1 │ def Read_Categories_Keywords(filename):
 2 │     l_categories = []
 3 │     l_keywords = []
 4 │     text = Read_Text_File(filename)
 5 │     for line in text.split("\n"):
 6 │         if ":" in line:
 7 │             parts = line.split(":")
 8 │             l_name = parts[0].split()
 9 │             if len(l_name) > 0:
10 │                 l_categories.append(l_name[0].lower())
11 │                 l_keywords.append(set(parts[1].lower().split()))
12 │     return l_categories, l_keywords
```
**Line by line** (with the line `space: nasa orbit planet`):
- **Line 1** — Define the function; it receives the file's name.
- **Lines 2–3** — Two empty lists: one for the topic names, one for their word groups.
- **Line 4** — Get the whole file as text (with our helper from D.1). *Why this way:* through our helper, so the keywords file gets the same two-encoding protection as the articles.
- **Line 5** — Cut the text into lines and go through them one by one. *Why this way:* `split("\n")` is a course tool; we avoided tools not in the slides (like `strip`).
- **Line 6** — Only lines with a colon are topic lines (an empty line is skipped). *Why this way:* empty or broken lines are skipped instead of crashing the program.
- **Line 7** — Cut the line at the colon: `['space', ' nasa orbit planet']`. *Why this way:* `split(":")` is enough because keywords never contain a colon.
- **Line 8** — The part before the colon, without spaces: `['space']`. *Why this way:* `split()` also removes any spaces around the name, without needing `strip` (not in the slides).
- **Line 9** — Only if there really is a name there…
- **Line 10** — …add the name, in lowercase, to the topics list. *Why this way:* lowercase, so the keywords match the article words, which are lowercased too (the statement makes the program case-insensitive).
- **Line 11** — …and add the words after the colon, lowercase, cut at the spaces, **as a set**: `{'nasa', 'orbit', 'planet'}`. *Why this way:* a set, because the statement asks for a "list of sets", because checking a word in a set is fast, and because it removes repeated keywords. `split()` with no argument handles the statement's "one or more blank spaces" and spaces at the end of a line.
- **Line 12** — Give back both lists. *Why this way:* the statement's two outputs, in the statement's order.

**Why the two lists match:** the name and its set are added at the same moment, so position 0 of both lists is space, position 1 is football, and so on. Two lists that match position by position are called **parallel lists**.

**Words:** `l_categories` (l_ = it's a list; the topic names) · `l_keywords` (list of sets of keywords) · `text.split("\n")` (cut at every line break) · `":" in line` (does the line contain a colon?) · `parts` (the two pieces) · `parts[0]` / `parts[1]` (before / after the colon) · `.split()` with nothing inside (cut at one or more spaces, ignore spaces at the ends) · `len(l_name) > 0` (the list isn't empty) · `.append` · `.lower()` · `set(...)` · `return a, b` (two results at once).


**Technical notes (if they dig):**
- **`str.split(":")`** cuts at every colon and returns a **list** of strings; **`str.split()` with no argument** cuts at any run of spaces, tabs or line breaks and drops empty pieces, so double spaces and spaces at the end of a line never create empty keywords.
- **Strings are immutable**: `.lower()` doesn't change the string, it **returns a new one**; that's why its result is used directly (`l_name[0].lower()`).
- **`set(list)`** builds a set from any iterable, removing duplicates. Set elements must be **hashable** (immutable: strings, numbers, tuples), which keywords are.
- **`return l_categories, l_keywords`** returns **one tuple** of two items; the caller **unpacks** it: `l_categories, l_keywords = Read_Categories_Keywords(...)`.
- **Parallel lists** = two lists where position i of both refers to the same thing; kept aligned because both `append`s happen in the same iteration.

### 2.4 Ex. 3 `Document_Reader(filename)` — cut an article into words
**What it's for:** turn an article into a clean list of words, so we can compare them with the keywords.

```python
 1 │ def Document_Reader(filename):
 2 │     text = Read_Text_File(filename)
 3 │     clean = ""
 4 │     for c in text:
 5 │         if c.isalnum():
 6 │             clean = clean + c.lower()
 7 │         else:
 8 │             clean = clean + " "
 9 │     l_words = clean.split()
10 │     return l_words
```
**Line by line:**
- **Line 1** — Define the function; it receives the article's file name.
- **Line 2** — Get all its text. *Why this way:* the same helper, so the four Windows-1252 articles are read correctly.
- **Line 3** — Start an empty string we'll build letter by letter.
- **Line 4** — Go through the text one character at a time. *Why this way:* character by character, because the statement defines a word by its characters (letters and digits).
- **Lines 5–6** — If it's a letter or a digit, add it in lowercase. *Why this way:* `isalnum()` is the statement's own hint; deciding what a word **is** is safer than listing separators, since the statement's list of separators ends with "etc.". `.lower()` because the statement says NASA = nasa.
- **Lines 7–8** — Anything else (space, comma, hyphen, apostrophe…) becomes a space. *Why this way:* a space, not nothing, so `NASA-team` becomes two words (`nasa`, `team`) as in the statement's example.
- **Line 9** — Cut the clean text at the spaces into a list of words. *Why this way:* `split()` with no argument, so several separators in a row don't create empty words.
- **Line 10** — Give the list back.

**Example:** `NASA-team couldn't` → `nasa team couldn t` → `['nasa', 'team', 'couldn', 't']` (exactly the statement's own example).

**Why like this:** the statement says a word is "letters and/or digits", and **everything else separates words**. Instead of listing every possible symbol, we keep what *is* a word and turn the rest into spaces.

**Words:** `c` (one character) · `.isalnum()` (is it a letter or digit?) · `clean` (the text we build) · `l_words` (the list of words).


**Technical notes (if they dig):**
- **`for c in text`** iterates over a string character by character (a string is a sequence, like a list).
- **`str.isalnum()`** is True for letters and digits in any alphabet (`'é'` and `'²'` count too, since Python strings are Unicode); False for spaces, punctuation, `'_'` and curly quotes `’`.
- **`clean = clean + c`** builds a **new string** each time (strings are immutable). Fine for articles of a few hundred words; for very long texts, collecting pieces in a list and using `"".join(...)` is faster (beyond the course).
- **`split()` with no argument** collapses the many spaces we created into single separators, so no empty words appear.

### 2.5 Ex. 4 `Count_Frequencies(l_words, l_categories, l_keywords)` — count the tally marks
**What it's for:** for every topic and every one of its keywords, how many times it appears in the article.

```python
 1 │ def Count_Frequencies(l_words, l_categories, l_keywords):
 2 │     d_frequencies = {}
 3 │     for i in range(len(l_categories)):
 4 │         d_frequencies[l_categories[i]] = {}
 5 │         for keyword in l_keywords[i]:
 6 │             d_frequencies[l_categories[i]][keyword] = 0
 7 │     for word in l_words:
 8 │         for i in range(len(l_categories)):
 9 │             if word in l_keywords[i]:
10 │                 d_frequencies[l_categories[i]][word] += 1
11 │     return d_frequencies
```
**Line by line:**
- **Line 1** — Define the function; it receives the article's words, the topic names and their keyword sets.
- **Line 2** — An empty dictionary for the results.
- **Line 3** — For each topic position i (0, 1, 2…)… *Why this way:* by position (`range(len(...))`), because the two lists are parallel: topic i goes with keyword set i.
- **Line 4** — …create an empty inner dictionary for that topic…
- **Lines 5–6** — …and put every keyword of that topic in it with the count 0. *Why this way:* every counter at 0 first: the statement wants 0 for keywords that don't appear, and `+= 1` on a missing key would raise `KeyError`.
- **Line 7** — Then go through every word of the article. *Why this way:* one pass over the words; counting each keyword separately with `.count` would scan the article 60 times.
- **Line 8** — For each topic position i…
- **Line 9** — …if the word is one of that topic's keywords… *Why this way:* `in` on a set, which is fast, and only whole words match ("teams" is not "team").
- **Line 10** — …add 1 to that keyword's count in that topic.
- **Line 11** — Give the dictionary back.

**Why first set everything to 0:** the statement wants 0 for keywords that never appear, and adding 1 to a key that doesn't exist would crash (`KeyError`).

**Why `for i in range(len(...))`:** we need the **position**, because topic i in one list goes with keyword set i in the other list (parallel lists).

**Words:** `d_frequencies` (d_ = dictionary; the counts) · `range(len(l_categories))` (positions 0 … number of topics − 1) · `l_categories[i]` (the name at position i) · `l_keywords[i]` (that topic's set) · `word in l_keywords[i]` (is the word in the set? whole words only: "teams" is not "team") · `+= 1` (add one).


**Why the boxes must exist first (your question):** A dictionary is a set of labelled boxes. `d["moon"]` when there's no "moon" box → `KeyError`. Counting is `d["moon"] += 1`, which first **reads** the box, so the box must exist. `d["moon"] = 0` creates it (writing is allowed), then `+= 1` works. Also, the statement wants 0 for keywords that never appear.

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


**Technical notes (if they dig):**
- **`range(len(l_categories))`** produces the positions 0 … n−1; we loop by **index** because two parallel lists must be read at the same position.
- **`d[key] = {}`** creates the key with an empty dictionary as its value; **`d[a][b] = 0`** writes into the inner dictionary (first `[a]` selects the inner one, then `[b]` the counter).
- **`word in a_set`** is a **hash lookup**: on average it takes the same time whatever the size of the set (*constant time*), unlike `in` on a list, which compares one element at a time (*linear time*).
- **`d[a][b] += 1`** is *read, add 1, write back*: reading a missing key raises **`KeyError`**, which is why every counter is created at 0 first.
- **Cost of the whole function:** about (number of words) × (number of categories) set lookups.

### 2.6 Ex. 5 `Classify_Doc(d_frequencies)` — decide the topic
**What it's for:** add up each topic's tally marks, turn them into percentages, and decide.

```python
 1 │ def Classify_Doc(d_frequencies):
 2 │     d_totals = {}
 3 │     total_all = 0
 4 │     for category in d_frequencies:
 5 │         total_occurrences = 0
 6 │         for keyword in d_frequencies[category]:
 7 │             total_occurrences += d_frequencies[category][keyword]
 8 │         d_totals[category] = total_occurrences
 9 │         total_all += total_occurrences
10 │     d_votes = {}
11 │     doc_category = "UNKNOWN"
12 │     for category in d_totals:
13 │         if total_all > 0:
14 │             exact_percentage = d_totals[category] * 100 / total_all
15 │         else:
16 │             exact_percentage = 0
17 │         d_votes[category] = (d_totals[category], round(exact_percentage))
18 │         if exact_percentage > 50:
19 │             doc_category = category
20 │     return d_votes, doc_category
```
**Line by line:**
- **Line 1** — Define the function; it receives the counts from Ex. 4.
- **Lines 2–3** — A dictionary for each topic's total, and a counter for all the hits together. *Why this way:* two accumulators, the course's counting pattern.
- **Line 4** — For each topic…
- **Lines 5–7** — …add up the counts of all its keywords…
- **Line 8** — …store that topic's total…
- **Line 9** — …and add it to the grand total.
- **Line 10** — A dictionary for the results ("votes").
- **Line 11** — Start by assuming the answer is UNKNOWN. *Why this way:* UNKNOWN is the default, so it only changes if a topic really wins.
- **Line 12** — For each topic again…
- **Lines 13–14** — …if there was at least one hit, its percentage = its total × 100 / grand total… *Why this way:* only divide when there was at least one hit: the statement asks us to avoid division by zero.
- **Lines 15–16** — …otherwise 0 (we can't divide by zero). *Why this way:* no hits means every share is 0, as the statement says.
- **Line 17** — Store the pair (total, rounded percentage). *Why this way:* the tuple stores the rounded share, because the statement asks for two integers.
- **Lines 18–19** — If the **exact** percentage is more than 50, that topic is the answer. *Why this way:* the decision uses the exact share with a strict `>`, because the statement says to compare before rounding (50.4 % rounds to 50 but must win, and exactly 50 % must not).
- **Line 20** — Give back the votes and the topic.

**Two details worth explaining:**
- **Rounded vs exact:** we store the rounded number, but decide with the exact one. 50.4 % is shown as 50 %, yet it's more than half, so it must win.
- **Only one topic can pass 50 %:** all percentages add up to 100, so if one has more than half, the others together have less. No need to look for the biggest.

**Words:** `d_totals` (total per topic) · `total_all` (grand total) · `for category in d_frequencies` (goes through the dictionary's keys: the topic names) · `exact_percentage` · `round(...)` · `(a, b)` (a tuple) · `"UNKNOWN"` · `> 50` (strictly more: exactly 50 isn't enough).


**Technical notes (if they dig):**
- **`/` is true division**: it always gives a float (`3 * 100 / 4` → `75.0`); `//` would cut decimals and is wrong here.
- **`round(x)`** rounds to the nearest whole number, and **halves go to the even number** (`round(12.5)` → 12, `round(13.5)` → 14: "banker's rounding"). Rounded shares can add up to 99 or 101.
- **`(count, round(...))` is a tuple**: an immutable pair; `d_votes[c][0]` is the count, `d_votes[c][1]` the rounded percentage.
- **`for category in d_frequencies`** iterates over the dictionary's **keys**; since Python 3.7 dictionaries keep **insertion order**, so the categories come out in the keywords file's order.
- **`> 50` is strict**: exactly 50 % is not a majority. Only one category can exceed 50 % because the shares sum to 100.

### 2.7 `Is_Txt(file_name)` — is it a text file?
```python
1 │ def Is_Txt(file_name):
2 │     return file_name[-4:].lower() == ".txt"
```
**Plain words:** take the last 4 characters of the name (`"news_01.txt"[-4:]` is `".txt"`), lowercase them, and answer True if they are `.txt`. You know `[-4:]` from slicing.


**Why this way:** a slice `[-4:]` instead of `endswith`, to use only course tools; `.lower()` so `NEWS.TXT` also counts.

**Technical notes (if they dig):**
- **`file_name[-4:]`** is a slice with a negative start: the last 4 characters. If the name is shorter than 4 characters, it simply returns the whole name (no error).
- **`==` returns a boolean** (True/False), so the function can `return` the comparison directly, without an `if`.

### 2.8 `Folder_Has_Txt(folder_name)` — does the folder exist and have a text file?
```python
 1 │ def Folder_Has_Txt(folder_name):
 2 │     found = False
 3 │     if os.path.isdir(folder_name):
 4 │         l_files = os.listdir(folder_name)
 5 │         i = 0
 6 │         while i < len(l_files) and not found:
 7 │             if Is_Txt(l_files[i]) and os.path.isfile(os.path.join(folder_name, l_files[i])):
 8 │                 found = True
 9 │             else:
10 │                 i += 1
11 │     return found
```
**Plain words:** if the folder exists, get its list of names and look through them one by one, **stopping as soon as one is a real `.txt` file**. That's the search pattern you learned with lists (`while i < len(L) and not found`). Answer True or False.


**Why this way:** a `while … and not found` search, the course pattern, which stops at the first text file instead of checking every name (the professor penalises unnecessary operations).

**Technical notes (if they dig):**
- **`os.path.isdir(x)` / `os.path.isfile(x)`** return booleans: does `x` exist *and* is it a folder / a file.
- **`os.listdir(folder)`** returns the **names** only (not full paths, and in no guaranteed order); **`os.path.join(folder, name)`** builds the path with the right separator for the operating system (`/` on Mac/Linux, `\` on Windows).
- **`and` short-circuits**: `os.path.isfile(...)` is only evaluated if `Is_Txt(...)` is already True.
- **Search pattern:** `while i < len(L) and not found` stops at the first match (no wasted iterations, no `break`).

### 2.9 `Line_Of_Document(...)` — build one line of the report
```python
 1 │ def Line_Of_Document(file_name, d_votes, doc_category, d_frequencies):
 2 │     l_parts = []
 3 │     for category in d_votes:
 4 │         l_parts.append(category + ":" + str(d_votes[category][1]) + "%")
 5 │     line = file_name + ": " + doc_category + "(" + ", ".join(l_parts) + ")"
 6 │     if doc_category != "UNKNOWN":
 7 │         l_counts = []
 8 │         l_names = []
 9 │         for keyword in d_frequencies[doc_category]:
10 │             l_names.append(keyword)
11 │         l_names.sort()
12 │         for keyword in l_names:
13 │             l_counts.append(keyword + ":" + str(d_frequencies[doc_category][keyword]))
14 │         line = line + ": " + ", ".join(l_counts)
15 │     return line
```
**Plain words:**
1. Make pieces like `"space:75%"` for every topic (`d_votes[category][1]` is the second item of the tuple: the rounded percentage).
2. Glue them: `a1.txt: space(space:75%, football:25%)`.
3. If the article has a topic, also add its keywords in alphabetical order with their counts: `: nasa:2, orbit:1, planet:0`.
4. Give the finished line back.


**Why this way:** a separate helper keeps the main short; the keywords are sorted because sets have no order and the output must be the same on every run (the statement's example is alphabetical); UNKNOWN lines get no keyword counts because the statement says "unless the category is UNKNOWN".

**Technical notes (if they dig):**
- **`str(number)`** converts a number to text so it can be concatenated with `+` (`"a" + 5` raises `TypeError`).
- **`", ".join(list_of_strings)`** glues the strings with `", "` between them; every element must already be a string.
- **`l_names.sort()`** sorts the list **in place** and returns `None`; used here because sets have no order and the output must be the same on every run.
- **`d_votes[category][1]`**: first `[category]` picks the tuple from the dictionary, then `[1]` picks its second element (indexing a tuple, like a list).

### 2.10 Ex. 6 the main program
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

**What `else:` is for (your question):** In the main's article loop: `try` read + count + decide; `except` print a message if the file couldn't be read; `else` (only if nothing went wrong) write its line and count it in the statistics. Without it, a failed file would be written or counted without ever being classified.

**Why this way:** validation `while` loops, because the statement says to ask again until the input is valid · `sorted(os.listdir(...))`, so the output order is the same on every computer · `os.path.join`, because the statement makes it mandatory (right separator on every system) · `try`/`except`/`else`, so only articles that were read are written and counted · `"w"` mode, because the reports must be rewritten on each run · `"{0:.2f}".format`, because the statement asks for always two decimals · the top 10 with the running maximum, so it uses only course tools and ties come out alphabetically.

**Technical notes (if they dig):**
- **`if __name__ == "__main__":`** — Python sets the hidden variable `__name__` to `"__main__"` when the file is run directly, and to the module's name when it is **imported**; the main only runs in the first case.
- **`input(...)` always returns a string**, even if the user types a number.
- **Validation loop:** `while len(l_categories) == 0:` keeps asking until the function returns at least one category; inside, `try` / `except FileNotFoundError` turns the raised error into a message instead of a crash.
- **`open(name, "w", encoding="utf-8")`** creates the file or **erases** it if it exists (mode `"w"` truncates); `out.write(text)` writes text only, so numbers need `str()` and each line needs `"\n"`.
- **`sorted(os.listdir(folder_name))`** returns a new sorted list, so the output order is the same on every computer.
- **`try` / `except` / `else`:** the `else` block runs only if the `try` block raised nothing, so only successfully read articles are written and counted.
- **`"{0:.2f}".format(x)`**: `{0}` = the first argument of `format`, `:.2f` = fixed-point with 2 decimals (`12.5` → `"12.50"`).
- **Top 10:** `del l_names[pos]` removes the element at position `pos`; `while k < 10 and len(l_names) > 0` also stops if there are fewer than 10 keywords. Strict `>` keeps the first maximum, so ties come out alphabetically.

# 3. The script, slide by slide

## 3.A THE SCRIPT — following the main, branching into each function (use this one)

*The talk follows the program the way it runs: we walk down the **main**, and every time the main calls a function, we step into that function, explain it, and come back. Timing: Sebastián ≈ 5 min 40 s (slides 2, 3, 6, 7), Júlia ≈ 3 min 30 s (slides 4, 5, 8, 9). Sentences in [square brackets] can be dropped if you run long. Under each of Sebastián's slides: **what it means**, in plain words.*

### Slide 1 — cover (together, ≈ 30 s)

> **Júlia:** "Good morning. We're Júlia and Sebastián, and this is our Project 1, Document Classification."
> **Sebastián:** "It's a program that reads news articles and decides each one's topic by counting the keywords of every topic. We'll explain it the way it runs: we follow the main program from top to bottom, and each time it calls a function, we stop and explain that function. I'll start with the input files and reading the articles, Júlia will explain counting and deciding, I'll finish the main and show the results, and Júlia will close with alternative data structures."

### Slide 2 — main steps 1–4 → `Read_Categories_Keywords` (Sebastián, ≈ 1 min 30 s)

> "The main starts by calling `DocClass_Welcome`, which just prints the introduction the statement gives us.
> Its second step is to ask for the keywords file. It keeps asking until the file exists and has topics in it. To read it, the main calls our first function: `Read_Categories_Keywords`.
> **Inside this function:** every line of the keywords file has a topic, a colon, and its keywords — like `space: nasa orbit planet`. We cut each line at the colon. The name before it goes, in lowercase, into a list called `l_categories`. The words after it go into a second list, `l_keywords`, as a **set**: a set removes repeated words, and checking if a word is in it is instant, which matters because later we check every word of every article. We add the name and its set at the same moment, so position 0 of both lists is the same topic. These are **parallel lists**. [If the file doesn't exist, the function raises `FileNotFoundError`, and the main catches it, prints an error and asks again.]
> **Back in the main**, the next step asks for the folder of articles, and again keeps asking until the folder exists and has at least one text file. That check is a small helper, `Folder_Has_Txt`: it searches the folder with a `while` loop and stops at the first `.txt` file it finds."

**What it means:**
- *"keeps asking until…"* = a validation `while`: ask → check → if wrong, print the error and ask again.
- *"calls our first function"* = the main runs `l_categories, l_keywords = Read_Categories_Keywords(keywords_file)` and receives the two lists back.
- *"cut each line at the colon"* = `line.split(":")`: `"space: nasa orbit"` → `["space", " nasa orbit"]`.
- *"set"* = a collection without repeats; `"nasa" in the_set` is answered instantly.
- *"parallel lists"* = `l_categories[0]` = `'football'` and `l_keywords[0]` = football's set; the same position belongs together.
- *"raises … the main catches it"* = the error travels up to the main's `try` / `except FileNotFoundError`, which prints the message instead of crashing.
- *"stops at the first `.txt`"* = `while i < len(l_files) and not found:` — the course's search pattern with a flag.

### Slide 3 — the main's loop → `Document_Reader` (+ `Read_Text_File`) (Sebastián, ≈ 1 min 30 s)

> "Now the main does the real work. It goes through **every file of the folder in alphabetical order** — we sort the names so the report comes out in the same order on every computer. For each one, it builds the full path with `os.path.join`, which the statement makes mandatory.
> If the file is a text file, the main sends it through three functions, one after another. The first one is `Document_Reader`, which turns the article into a list of words.
> **Inside `Document_Reader`:** first it needs the text, and that's where our helper `Read_Text_File` comes in. Four of the forty articles are not saved as UTF-8 but in an older format, Windows-1252, and reading them as UTF-8 crashes. So the helper tries UTF-8 first, and if that fails with a `UnicodeDecodeError`, it opens the file again as Windows-1252. [We try UTF-8 first because Windows-1252 accepts almost any bytes, so it would never fail and we'd never notice a wrong reading.]
> With the text, `Document_Reader` goes **character by character**: letters and digits are kept, in lowercase, and anything else — a comma, an apostrophe, a dash — becomes a space. Then `split()` cuts at the spaces and gives the words in their original order. For example, 'NASA-team couldn't' becomes nasa, team, couldn, t, just like the statement's example.
> **Back in the main**, those words go to the second function, and Júlia will explain it."

**What it means:**
- *"every file in alphabetical order"* = `for file_name in sorted(os.listdir(folder_name)):` — `listdir` gives the names in no fixed order, `sorted` puts them A→Z, and the `for` takes them one at a time.
- *"builds the full path"* = `os.path.join("docsNews2026", "news_01.txt")` → `"docsNews2026/news_01.txt"` (`\` on Windows).
- *"three functions, one after another"* = the pipeline: words (Ex. 3) → counts (Ex. 4) → topic (Ex. 5).
- *"UTF-8 / Windows-1252"* = two code books for turning the bytes on the disk into letters; UTF-8 refuses bytes that are invalid in its book, and that's the error we catch.
- *"character by character"* = `for c in text:`; `c.isalnum()` is True for a letter or a digit.
- *"split()"* = cuts at any amount of spaces, so double spaces don't create empty words.

### Slide 4 — → `Count_Frequencies` (Júlia, ≈ 1 min)

> "Thanks. The second function the main calls is `Count_Frequencies`. It receives the article's words and the two lists of topics and keywords, and counts how many times each keyword appears.
> First it builds a box for every topic, and inside it a counter for every keyword of that topic, all starting at zero — so a keyword that never appears still shows zero, and adding one later never fails.
> Then it goes through the words of the article once: if a word is in a topic's keyword set, it adds one to that keyword's counter. Only whole words count, so 'teams' is not 'team'.
> The result is a dictionary of dictionaries: first the topic, then the keyword, then the count — for news_01, music → song → 2. Back in the main, this goes to the third function."

### Slide 5 — → `Classify_Doc` (Júlia, ≈ 1 min)

> "The third function is `Classify_Doc`, which decides the topic. First it adds up each topic's hits and the total of all hits. Then it works out each topic's share: its hits times 100 divided by the total. If there are no hits at all, every share is zero, so we never divide by zero.
> For each topic it stores the hits and the **rounded** share in a tuple, in `d_votes`. But it decides with the **exact** share: a topic wins only if it has strictly more than 50 % of the hits. Since the shares add up to 100, only one topic can pass 50 %. If none does, the article is UNKNOWN.
> It returns `d_votes` and the topic to the main. Sebastián will show what the main does with them."

### Slide 6 — back in the main → `Line_Of_Document`, counters, statistics (Sebastián, ≈ 1 min 40 s)

> "Thanks, Júlia. **Back in the main**, we now have the results of one article: its topic, the shares in `d_votes`, and the keyword counts.
> The main passes them to one more helper, `Line_Of_Document`. **Inside it:** it doesn't decide anything — it only builds the line of text the statement asks for: the file name, the topic, every topic's share in brackets, and, unless the article is UNKNOWN, the winning topic's keywords in alphabetical order with their counts. It collects the pieces in lists, so it can sort the keywords and join the pieces with commas.
> **Back in the main**, that line is written into the classification file. [The reading, counting and deciding are inside a `try`, and the line is written in its `else`, so an article that couldn't be read is never written or counted.] Files that are not text files get the 'Attention' line instead.
> After each article, the main also updates its counters: one more article for that topic, and each keyword's hits added to the folder's total.
> When every file is done, the main writes the statistics file: each topic's percentage of the articles, with two decimals, and the ten most frequent keywords. For the top ten, it takes the biggest count, writes it, removes it, and repeats ten times; on a tie, the alphabetical one goes first."

**What it means:**
- *"passes them to `Line_Of_Document`"* = `out.write(Line_Of_Document(file_name, d_votes, doc_category, d_frequencies) + "\n")`.
- *"only builds the line"* = from `{'music': (3, 100), …}` it builds `news_01.txt: music(football:0%, …, music:100%, …): album:0, …, singer:1, song:2, songs:0`.
- *"collects the pieces in lists"* = a list can grow (`append`), be sorted (`.sort()` — a set or dictionary can't), and be joined (`", ".join(...)` puts commas only between the pieces).
- *"`try` … `else`"* = the `else` runs only if nothing went wrong in the `try`.
- *"updates its counters"* = `d_category_docs[doc_category] += 1` and `d_keyword_totals[keyword] += …` — dictionaries, because we find each counter by its name.
- *"two decimals"* = `"{0:.2f}".format(percentage)` → `15.00`.
- *"biggest, write, remove, ten times"* = two parallel lists (names A→Z and their totals); find the position of the maximum with a strict `>`, write it, `del` it from both lists.

### Slide 7 — results (Sebastián, ≈ 1 min)

> "This is a real line from our output, for news_01. It gives the label — music — then every topic's share in the order of the keywords file, and the counts of the music keywords. 'Song' appears twice and 'singer' once, and no other topic's keywords appear, so music has 3 of the 3 hits: 100 %, more than half.
> Over the whole folder, 40 text files were classified. Two, news_06 and news_30, are UNKNOWN because they contain none of the keywords at all; the Word document and the picture got the Attention line. The most frequent keyword is 'space', with 73 hits.
> We also tested the special cases: a file that doesn't exist, which asks again, and an exact 50/50 tie, which stays UNKNOWN. Júlia will finish with the alternatives."

**What it means:**
- *"3 of the 3 hits"* = of all keyword matches in the article, 3 are music → 3 × 100 / 3 = 100 %.
- *"UNKNOWN because none of the keywords"* = 0 hits → every share is 0 → nobody passes 50 %.
- *"50/50 tie stays UNKNOWN"* = the rule is strictly **more than** 50, and 50 is not more than 50.

### Slide 8 — a list of lists instead (Júlia, ≈ 50 s)

> "The statement asks us to propose other data structures. Instead of a dictionary of dictionaries, we could store the counts in a list of lists: one row per topic, one position per keyword, so `freq[i][j]` is keyword j of topic i. Getting a number by position is direct, but the numbers carry no names, so the topic and keyword lists must stay in exactly the same order as the counts. The dictionary keeps the names next to the numbers."

### Slide 9 — other options (Júlia, ≈ 1 min)

> "Five more. Keyword lists instead of sets keep the file's order, but checking a word means scanning, and words can repeat. One dictionary from each topic to its set would replace our two parallel lists, so they could never get out of step — that's the change we'd try first. A list of (topic, keyword, count) tuples is easy to sort but slow to search. Two lists for counts and shares would need to stay aligned. And a dictionary of word counts would count fast but lose the word order. Thank you — we're happy to take questions."

---

**The route in one line (both of you should know it):** main → `DocClass_Welcome` → `Read_Categories_Keywords` (uses `Read_Text_File`) → `Folder_Has_Txt` (uses `Is_Txt`) → for each file A→Z: `Document_Reader` (uses `Read_Text_File`) → `Count_Frequencies` → `Classify_Doc` → `Line_Of_Document` → write the line + update counters → statistics + top 10.

---

## 3.B The main, block by block (what each part achieves and how)

| Block | What it achieves | How |
|---|---|---|
| 1. `DocClass_Welcome()` | Prints the introduction | Calls the procedure |
| 2. Keywords loop | Gets valid topics | `l_categories = []` so the `while len(...) == 0` runs once; `try` the reader; `except FileNotFoundError` → message; loops until topics come back |
| 3. Folder loop | Gets a valid folder | Ask once; `while not Folder_Has_Txt(...)`: error + ask again |
| 4. `base_name` | Output files get the right name | Removes a final `/` or `\` (`[-1]` = last char, `[:-1]` = all but last); otherwise `docsNews2026/` + `_DCStatistics.txt` would put the file **inside** the folder |
| 5. Counters at 0 | Scoreboards for the statistics | `total_txt = 0`; `d_category_docs` = every topic + `"UNKNOWN"` at 0; `d_keyword_totals` = every keyword at 0 (two loops: a list of sets). At 0 first, because `+=` on a missing key is a `KeyError`. Dictionaries, because we look counters up **by name** |
| 6. Classify every file | Writes `…_DocClassification.txt` | `open(…, "w")`; `for file_name in sorted(os.listdir(folder_name))`; `os.path.join`; `isfile` skips folders; txt → `try` Ex. 3 → 4 → 5, `except` message, `else` (only if no error) write `Line_Of_Document(...) + "\n"` and update counters; not txt → Attention line; `close()` |
| 7. `d_doc_keywords` | Adds this article's keyword counts to the folder totals, each keyword once | Flattens `{topic: {kw: n}}` into `{kw: n}` (a repeated key is overwritten, not added twice), then `d_keyword_totals[kw] += n` |
| 8. Statistics | `% of articles` per topic | `l_categories + ["UNKNOWN"]` (one new list); `count * 100 / total_txt` (0 if no files); `"{0:.2f}".format(x)` → two decimals. Real: football 15.00 %, space 12.50 %, … UNKNOWN 5.00 % |
| 9. Top 10 | Ten biggest keywords, ties alphabetical | Names sorted A→Z + parallel list of totals; 10×: find position of max (strict `>`), write, `del` from both lists; stops early if fewer than 10. Real: space 73, club 27, flight 23, nasa 20, … |
| 10. `Done` print | Tells the user it finished | Not required; feedback only |

**`Line_Of_Document`, where its data comes from:** the main calls `Line_Of_Document(file_name, d_votes, doc_category, d_frequencies)`. `file_name` comes from the main's loop, `d_votes` and `doc_category` from `Classify_Doc`, `d_frequencies` from `Count_Frequencies`. Example `d_votes = {'space': (3, 75), 'football': (1, 25)}`: the loop `for category in d_votes` gives `'space'`, then `'football'`; `d_votes[category]` is its tuple; `[1]` is the rounded % (75); the piece `'space:75%'` is appended to `l_parts`; `", ".join(l_parts)` → `'space:75%, football:25%'`; glued → `'a1.txt: space(space:75%, football:25%)'`.

**Why lists in `Line_Of_Document`:** a varying number of pieces must be collected (`append`), the keyword names must be **sorted** (a set or a dictionary has no `.sort()`), and `join` puts commas only **between** pieces (gluing with `+ ", "` leaves a trailing comma).

**Rule for "why this structure?":** set = "is it a keyword?" instantly, no duplicates · dictionary = look up **by name** · list = order, sorting, positions, joining.



## 3.0 Every slide in simple words (yours highlighted, Júlia's faint)

<div style="color:#7a8190;background:#f4f5f7;border-left:4px solid #c9ced8;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 1 (cover) — together</b><br><b>Júlia:</b> “Good morning, we're Júlia and Sebastián, and this is our Project 1.” <b>You:</b> “It's a program that reads news articles and decides their topic by counting topic keywords. I'll explain how it reads the files, Júlia how it counts and decides, then I'll show the main program and the results, and Júlia will finish with other data structures we could have used.”</div>
<div style="background:#fff3b0;border-left:4px solid #e0b400;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 2 (reading the keywords) — you</b><br>“The keywords file has one topic per line: the name, a colon, and its words. We cut each line at the colon. The name goes into one list; its words go into another list, as a set, which removes repeated words and makes checking a word very fast. We add both at the same time, so position 0 of both lists is the same topic.”</div>
<div style="background:#fff3b0;border-left:4px solid #e0b400;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 3 (reading the articles) — you</b><br>“Both files are opened by one helper. Some articles are saved in a different text format, Windows-1252, so if reading as UTF-8 fails, we open them again in that format. Then we go through the article character by character: letters and numbers are kept in lowercase, and anything else becomes a space. Cutting at the spaces gives the list of words in order. Now Júlia will explain how we count.”</div>
<div style="color:#7a8190;background:#f4f5f7;border-left:4px solid #c9ced8;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 4 (counting) — Júlia</b><br>“First we make a box for every topic, and inside it a counter for each of its keywords, all starting at zero, so a keyword that never appears still shows zero. Then we go through the words of the article: if a word is one of a topic's keywords, we add one to its counter. Only whole words count, so ‘teams’ is not ‘team’. The result is a dictionary of dictionaries: first the topic, then the keyword.”</div>
<div style="color:#7a8190;background:#f4f5f7;border-left:4px solid #c9ced8;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 5 (deciding) — Júlia</b><br>“We add up each topic's counts and the total of all of them. Each topic's share is its count divided by the total; if there are no hits at all, every share is zero, so we never divide by zero. We store the rounded share, but we decide with the exact one: a topic wins only if it has more than half of all the hits. If none does, the article is UNKNOWN. Sebastián will show the main program.”</div>
<div style="background:#fff3b0;border-left:4px solid #e0b400;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 6 (main) — you</b><br>“The main program asks for the keywords file and the folder until both are valid. Then it goes through every file in the folder in alphabetical order. For a text file, it reads the words, counts the keywords, decides the topic and writes one line. Other files get a warning line. At the end, it writes the statistics: the share of articles per topic and the ten most frequent keywords.”</div>
<div style="background:#fff3b0;border-left:4px solid #e0b400;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 7 (results) — you</b><br>“Here is the real line for news_01: song appears twice and singer once, so music has 3 of the 3 hits, 100 %. Over the 40 articles, 2 are UNKNOWN because they contain no keyword at all, and the most frequent keyword is space, 73 times. Júlia will finish with the alternatives.”</div>
<div style="color:#7a8190;background:#f4f5f7;border-left:4px solid #c9ced8;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 8 (a list of lists instead) — Júlia</b><br>“The statement asks us to propose other data structures. Instead of a dictionary of dictionaries, we could store the counts in a list of lists: one row per topic, one position per keyword. Getting a number by its position is direct, but the numbers have no names, so we'd have to keep the topics and keywords in exactly the same order as the counts.”</div>
<div style="color:#7a8190;background:#f4f5f7;border-left:4px solid #c9ced8;padding:6px 10px;margin:6px 0;border-radius:4px"><b>Slide 9 (other options) — Júlia</b><br>“Five more: keyword lists instead of sets keep the file's order but are slower to search and can repeat words; one dictionary from topic to its set would replace the two parallel lists, so they can't get out of step — that's the change we'd try first; a list of (topic, keyword, count) is easy to sort but slow to search; two lists for counts and shares need to stay aligned; and a dictionary of word counts loses the order of the words. Thank you — questions?”</div>


### The full script (short 1-minute versions; for your slides use 3.A above)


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

# 4. Questions and answers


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

# 5. If they dig deeper


### 5.1 Why a set for the keywords
- The only question asked of a keyword collection is **"is this word a keyword?"**.
- A **set** stores each element by its **hash** (a number computed from the value), so `word in s` jumps straight to where the word would be: about the same time for 9 keywords or 9,000. A **list** compares one by one.
- A set also **can't hold duplicates**: a keyword repeated in the file is stored once.
- Cost: no order (the output sorts the keywords alphabetically for that reason) and no positions.

### 5.2 Why a dictionary of dictionaries for the counts
- `d_frequencies["space"]["nasa"]` reads as "the count of nasa in space": **each number carries its own labels**.
- A dictionary finds a value by its **key**, not its position. Keys must be **immutable / hashable** (strings here); values can be anything (here another dictionary).
- Since Python 3.7 dictionaries keep **insertion order**, so the categories come out in the keywords file's order.
- It's exactly the statement's required return type.

### 5.3 Parallel lists
- `l_categories[i]` and `l_keywords[i]` describe the same category. That's why `Count_Frequencies` loops by index `for i in range(len(l_categories))`: the position links the two lists.
- Risk: if one list were changed without the other, they'd go out of step. (Alternative: one dictionary `{category: set}` — slide 9.)

### 5.4 Encodings
- A file is bytes; an **encoding** is the table that turns bytes into characters. English letters are the same in UTF-8 and Windows-1252; accents and curly quotes (`é`, `’`) are not.
- **36 articles are UTF-8** (or plain ASCII); **news_01, 10, 18 and 26 are Windows-1252**. Read as UTF-8, they raise `UnicodeDecodeError`.
- Why try UTF-8 first: a Windows-1252 file is almost never valid UTF-8, but most bytes are valid Windows-1252, so reading UTF-8 first and falling back is the safe order.
- Detail: Windows-1252 leaves 5 bytes undefined (`81 8D 8F 90 9D`), so even the fallback can fail on a strange file. None of the 40 does.
- Without `encoding=`, Python uses the computer's default, which differs between Windows and Mac: always give it.

### 5.5 Exceptions
- **`try`/`except`**: run risky code; if a given error happens, jump to the `except`.
- Ours: `except:` → `raise FileNotFoundError` (the statement's own model). The bare `except` also catches "it's a folder" or "no permission", and turns them into the one error the main expects.
- **`raise`** creates an error on purpose; the **main** catches it and asks again.
- `except UnicodeDecodeError:` catches only the encoding problem.
- In the main's file loop: `try` → `except FileNotFoundError: print(...)` → **`else:`** runs only if there was no error.

### 5.6 Percentages, rounding and the 50 % rule
- The tuple stores `round(exact)`, but the decision uses `exact > 50`. Example: 50.4 % → stored 50, but **classified** (50.4 > 50). Comparing the rounded value would wrongly say UNKNOWN.
- **Strictly** greater: 50 % exactly (a 2–2 tie) is UNKNOWN.
- Percentages add up to 100, so **at most one** category can pass 50 %: no need to search for the maximum.
- **Rounded percentages may not add to 100**: three categories with 1 hit each → 33, 33, 33 (= 99). That's normal rounding.
- Python's `round` rounds halves to the **even** number: `round(12.5)` = 12, `round(13.5)` = 14 ("banker's rounding"). None of the 40 articles hits an exact half.

### 5.7 The `os` module
| Function | Gives |
|---|---|
| `os.listdir(folder)` | the **names** inside the folder, no order guaranteed (we `sorted` them) |
| `os.path.isdir(x)` / `os.path.isfile(x)` | True if x exists and is a folder / a file |
| `os.path.join(folder, name)` | `docsNews2026/news_01.txt` on Mac, `docsNews2026\news_01.txt` on Windows |

Why `join` is mandatory: `listdir` gives only the name; to open it you need the folder in front, with the right separator for the system.

### 5.8 Statistics and the top 10
- A keyword is counted **once per document** in the folder totals, even if it belonged to two categories (it's one word in the text). In this keywords file no keyword is in two categories (60 keywords, all distinct), so it never happens here.
- The top 10 uses the course's **running maximum** 10 times, deleting the winner each time. Ties: strict `>` keeps the first found, and the list is alphabetical → ties come out alphabetically (`covid` beats `disease` and `singer`, all at 11).

### 5.9 Program structure
- **Functions before `if __name__ == "__main__":`, main under it** (the statement's template). The guard means: run the main only when this file is run directly, not when another file imports it.
- **Procedure vs function**: `DocClass_Welcome` is a procedure (prints, no `return`); the others return values.
- Names follow the statement exactly; variables follow **PEP 8** (lowercase with `_`).

### 5.10 How fast it is
- The work is roughly **words × categories** set lookups: 14,750 words in the 40 articles × 7 categories. The whole folder is classified in about **0.01 s** on a laptop.

### 5.11 Results on the professor's data
- 40 txt files: football 15.00 %, space 12.50 %, health 15.00 %, weather 15.00 %, elections 15.00 %, music 12.50 %, aviation 10.00 %, UNKNOWN 5.00 % (news_06 and news_30: **not a single keyword** in 366 and 398 words).
- Top keyword: `space`, 73 hits; then club 27, flight 23, nasa 20.
- The `.docx` and `.png` get the "Attention" line.

# 6. Alternatives for every part of the code

*Professors ask: "open the code — what is an alternative to this, and how does it work?" For each part: **your code** (yellow), **a replacement** (blue), how the replacement works, what it gains and costs, and one sentence to say. **Every alternative was run on the professor's 40 articles and gives exactly the same results as your code.** Ones marked "beyond the course" are fine to mention, but say your version uses the course's tools.*

### 6.1 Opening a file: `with` instead of `open` + `close`

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
f = open(filename, "r", encoding="utf-8")
text = f.read()
f.close()
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div> *(beyond the course)*

```python
with open(filename, "r", encoding="utf-8") as f:
    text = f.read()
```

**How the alternative works:** `with … as f:` opens the file and keeps it open only for the indented block; when the block ends, Python **closes it automatically**, even if an error happens inside.

| Gain | Cost |
|---|---|
| no forgotten `close()`; safer when errors happen | one more syntax to explain; not in the slides |

**Say:** *"An alternative is `with open(...) as f:`, which closes the file automatically at the end of the block; we used open/read/close because that's what the course shows."*

### 6.2 The two encodings: a loop over a list of encodings

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
try:
    text = f.read()
except UnicodeDecodeError:
    f.close()
    f = open(filename, "r", encoding="windows-1252")
    text = f.read()
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div> *(beyond the course)*

```python
for enc in ["utf-8", "windows-1252"]:
    try:
        with open(filename, "r", encoding=enc) as f:
            return f.read()
    except UnicodeDecodeError:
        pass                     # try the next encoding
    except OSError:
        raise FileNotFoundError
```

**How the alternative works:** Tries each encoding in the list in order; the first one that reads without error returns the text. `pass` means "do nothing, go on with the loop".

| Gain | Cost |
|---|---|
| adding a third encoding = adding one word to the list | `return` inside a loop (this professor prefers one `return` at the end); harder to read |

**Say:** *"We could loop over a list of encodings and return the first that works; with only two, writing them out is clearer."*

### 6.3 Reading the keywords line by line instead of the whole text

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
text = Read_Text_File(filename)
for line in text.split("\n"):
    if ":" in line:
        parts = line.split(":")
        l_name = parts[0].split()
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
f = open(filename, "r", encoding="utf-8")
for line in f:                       # a file can be looped line by line
    line = line.strip()              # remove spaces and the "\n" at both ends
    if ":" in line:
        name, words = line.split(":", 1)
        ...
f.close()
```

**How the alternative works:** `for line in f` gives one line at a time (each ending in `"\n"`); `strip()` removes it. `split(":", 1)` cuts only at the **first** colon, and `name, words = …` unpacks the two pieces into two variables.

| Gain | Cost |
|---|---|
| reads huge files without loading everything; unpacking names the two pieces | loses our two-encoding helper (it would need its own retry); `strip` and `split(":", 1)` aren't in the slides |

**Say:** *"We could read the file line by line with `for line in f`; we read it whole through our helper so the keywords file gets the same encoding protection as the articles."*

### 6.4 Building the clean text: a list of characters and `join`

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
clean = ""
for c in text:
    if c.isalnum():
        clean = clean + c.lower()
    else:
        clean = clean + " "
l_words = clean.split()
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
chars = []
for c in text:
    if c.isalnum():
        chars.append(c.lower())
    else:
        chars.append(" ")
l_words = "".join(chars).split()
```

**How the alternative works:** Collects every character in a list, then glues them once with `"".join(...)` (empty glue). Same result. Even shorter with a list comprehension (Lesson 14): `"".join([c if c.isalnum() else " " for c in text.lower()]).split()`.

| Gain | Cost |
|---|---|
| faster on very long texts: strings are immutable, so `clean + c` builds a new string every time | two steps instead of one; for 40 short articles the speed difference is invisible |

**Say:** *"Because strings can't be changed, `clean = clean + c` makes a new string each time; collecting characters in a list and joining once is faster on long texts."*

### 6.5 Looping over the categories: `zip` instead of positions

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
for i in range(len(l_categories)):
    d_frequencies[l_categories[i]] = {}
    for keyword in l_keywords[i]:
        d_frequencies[l_categories[i]][keyword] = 0
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
for category, keywords in zip(l_categories, l_keywords):
    d_frequencies[category] = {}
    for keyword in keywords:
        d_frequencies[category][keyword] = 0
```

**How the alternative works:** `zip(A, B)` walks two lists together and gives a pair `(A[i], B[i])` each turn, which is unpacked into `category, keywords`. No positions needed.

| Gain | Cost |
|---|---|
| shorter, no `[i]` everywhere, can't mix up positions | `zip` comes in Lesson 15 (Partial 2); the index version is what Partial 1 teaches |

**Say:** *"With `zip`, we walk the two parallel lists together without positions; we used `range(len(...))` because the two lists must be read at the same position."*

### 6.6 Counting: `list.count` instead of one pass over the words

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
for word in l_words:
    for i in range(len(l_categories)):
        if word in l_keywords[i]:
            d_frequencies[l_categories[i]][word] += 1
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
for i in range(len(l_categories)):
    d_frequencies[l_categories[i]] = {}
    for keyword in l_keywords[i]:
        d_frequencies[l_categories[i]][keyword] = l_words.count(keyword)
```

**How the alternative works:** `l_words.count(keyword)` returns how many times that keyword is in the list of words. No separate "set to 0" step is needed: a keyword that never appears simply gets 0.

| Gain | Cost |
|---|---|
| simpler: one loop instead of two; no `KeyError` risk | slower: it scans the whole word list once **per keyword** (60 keywords × all the words), while ours reads the words once |

**Say:** *"We could count each keyword with `l_words.count(keyword)`; it's simpler but scans the article once per keyword, while ours goes through the words only once."*

### 6.7 Totals: `sum` instead of adding by hand

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
total_occurrences = 0
for keyword in d_frequencies[category]:
    total_occurrences += d_frequencies[category][keyword]
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
total_occurrences = sum(d_frequencies[category].values())
```

**How the alternative works:** `.values()` gives all the counts of the inner dictionary; `sum(...)` adds them.

| Gain | Cost |
|---|---|
| one line, no accumulator to initialise | hides the accumulator pattern the course teaches |

**Say:** *"`sum(d.values())` adds all the counts of a dictionary in one line; our loop does the same with an accumulator."*

### 6.8 Is it a .txt? `endswith` instead of slicing

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
return file_name[-4:].lower() == ".txt"
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
return file_name.lower().endswith(".txt")
```

**How the alternative works:** `endswith(x)` returns True if the string finishes with `x`.

| Gain | Cost |
|---|---|
| reads like English; works for endings of any length | not in the slides (we chose course tools only) |

**Say:** *"`file_name.lower().endswith(".txt")` does the same; we used the slice `[-4:]` because slicing is course material."*

### 6.9 Searching the folder: `for` + flag instead of `while`

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
i = 0
while i < len(l_files) and not found:
    if Is_Txt(l_files[i]) and os.path.isfile(os.path.join(folder_name, l_files[i])):
        found = True
    else:
        i += 1
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
for name in os.listdir(folder_name):
    if Is_Txt(name) and os.path.isfile(os.path.join(folder_name, name)):
        found = True
```

**How the alternative works:** Goes through every name and sets the flag if one is a text file.

| Gain | Cost |
|---|---|
| shorter | it keeps checking after the first `.txt` is found (unnecessary work); this professor asks for searches that stop as soon as the answer is known |

**Say:** *"A `for` loop would also work, but it keeps going after finding the first text file; the `while … and not found` search stops at the first one."*

### 6.10 Building the line: f-strings and `sorted`

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
l_parts.append(category + ":" + str(d_votes[category][1]) + "%")
...
l_names.sort()
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
l_parts.append(f"{category}:{d_votes[category][1]}%")
...
for keyword in sorted(d_frequencies[doc_category]):
```

**How the alternative works:** An **f-string** (`f"..."`) puts variables straight into the text inside `{ }`, converting numbers automatically. `sorted(...)` gives the keywords in order without making the list first.

| Gain | Cost |
|---|---|
| shorter, no `str()` needed | f-strings aren't in the slides; the course uses `+` with `str()` or `.format` |

**Say:** *"With an f-string, `f"{category}:{share}%"` builds the same text without `str()`; we used `+` and `str()` because that's the course's way."*

### 6.11 Asking again: `while True` + `break` instead of a condition

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
l_categories = []
while len(l_categories) == 0:
    keywords_file = input("Enter the name of the keywords file: ")
    try:
        ...
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
while True:
    keywords_file = input("Enter the name of the keywords file: ")
    try:
        l_categories, l_keywords = Read_Categories_Keywords(keywords_file)
    except FileNotFoundError:
        print("Error: the file does not exist.")
    else:
        if len(l_categories) > 0:
            break                    # leave the loop
        print("Error: the file contains no data.")
```

**How the alternative works:** Loops forever until `break` jumps out, which happens only when the file has categories.

| Gain | Cost |
|---|---|
| the exit point is explicit | this professor's model answers avoid `break`; our condition-controlled loop is the course style |

**Say:** *"An alternative is `while True` with `break` when the file is valid; we used a condition (`while no categories`) because the course avoids `break`."*

### 6.12 The top 10: sort pairs instead of finding the maximum 10 times

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
k = 0
while k < 10 and len(l_names) > 0:
    pos = 0
    for i in range(1, len(l_counts)):
        if l_counts[i] > l_counts[pos]:
            pos = i
    ...
    del l_names[pos]
    del l_counts[pos]
    k += 1
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div> *(beyond the course)*

```python
ranking = sorted(d_keyword_totals.items(), key=lambda kv: (-kv[1], kv[0]))
for keyword, count in ranking[:10]:
    stats.write(keyword + ": " + str(count) + "\n")
```

**How the alternative works:** `.items()` gives `(keyword, total)` pairs. `sorted(..., key=...)` orders them by a rule: `lambda kv: (-kv[1], kv[0])` = biggest total first (the minus sign reverses it), then alphabetical for ties. `[:10]` keeps the first ten. Result on the real data: space 73, club 27, flight 23 … covid 11, identical.

| Gain | Cost |
|---|---|
| two lines; sorts everything once | `lambda` and `key=` are Lesson 15 material; ours uses only Partial 1 tools (running maximum) |

**Say:** *"We could sort the (keyword, total) pairs by total and take the first ten; we used the running-maximum pattern ten times because it uses only the course's basic tools, and it breaks ties alphabetically the same way."*

### 6.13 Two decimals: f-string, and why not `round`

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
"{0:.2f}".format(percentage)
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
f"{percentage:.2f}"
```

**How the alternative works:** Same formatting rule (`:.2f` = 2 decimals) inside an f-string. **Not** a valid alternative: `round(percentage, 2)` — `round(15, 2)` gives `15` and `round(12.5, 2)` gives `12.5`: rounding doesn't force two decimals when printed (run).

| Gain | Cost |
|---|---|
| shorter | f-strings aren't in the slides |

**Say:** *"`f"{percentage:.2f}"` is equivalent; `round(x, 2)` would not work, because it doesn't force two decimals when the number is printed."*

### 6.14 Building the path: `os.path.join` vs gluing with `/`

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
file_path = os.path.join(folder_name, file_name)
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
file_path = folder_name + "/" + file_name
```

**How the alternative works:** Glues the folder, a slash and the name. On Mac it gives the same path (`docsNews2026/news_01.txt`, run).

| Gain | Cost |
|---|---|
| no `os` needed | hard-codes `/`: wrong separator on Windows (`\`), and the statement makes `os.path.join` **mandatory** |

**Say:** *"Gluing with `/` works on Mac but not reliably on Windows; `os.path.join` uses the right separator on every system, which is why the statement requires it."*

### 6.15 Data structures (slides 8–9, Júlia's part)

<div style="display:inline-block;background:#fff3b0;border:1px solid #e0b400;color:#5c4700;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">IN YOUR CODE</div>

```python
l_categories = ["space", "football"]
l_keywords = [{"nasa", "orbit"}, {"club", "goals"}]      # two parallel lists
```

<div style="display:inline-block;background:#dfe9ff;border:1px solid #2f55a4;color:#1d3a78;font-weight:700;font-size:0.8em;letter-spacing:.05em;padding:1px 8px;border-radius:4px;margin-top:8px">ALTERNATIVE</div>

```python
d_keywords = {"space": {"nasa", "orbit"}, "football": {"club", "goals"}}   # one dictionary
```

**How the alternative works:** One dictionary maps each category name directly to its set of keywords, so name and words can never get out of step.

| Gain | Cost |
|---|---|
| no parallel lists; look up a category by name: `d_keywords["space"]` | the statement **requires** two lists as the return value of Ex. 2, so the function must keep them |

**Say:** *"Instead of two parallel lists we could use one dictionary from category to keyword set; the statement fixes the return types, so we kept the lists."*

