# PDF Homework Grader

> 🌐 Language / 语言：[中文](README.md) · [**English**](README_EN.md)
>
> Current version **v1.1.0** · see [CHANGELOG.md](CHANGELOG.md) for changes

A **desktop app for teachers**: grade students' PDF / image homework in bulk — click to add checkmarks, crosses, comments and scores directly on each page, then export everything with one click:

- A ZIP of annotated PDFs (upload it back to Canvas / Moodle so students can see your feedback)
- An updated Canvas gradebook CSV (scores filled into the right assignment column)

It runs entirely **on your own computer** — no server, no internet, student data never leaves your machine. Built with PyQt6 + PyMuPDF.

---

## What it can do

| Situation | How it helps |
|-----------|--------------|
| Students submit PDFs or phone photos | Auto-sorted, opened one by one; images are converted to clean PDFs first |
| You need to check/cross, comment and score each one | One click = one mark; total score updates live |
| You can't finish a batch today | Progress and marks are saved automatically — pick up where you left off |
| Many assignments, worried about mixing them up | Work is separated by "batch"; each assignment stays independent |
| Done grading, need to return files + record scores | One click exports the ZIP and writes scores into the Canvas gradebook |

---

## 1. Installation

Requires Python 3.9 or newer. Open a terminal in the project folder and run:

```bash
pip install -r requirements.txt
```

This installs two dependencies:

- `PyMuPDF` — reading and exporting PDFs
- `PyQt6` — the graphical interface

---

## 2. Prepare the homework folder (unzip first!)

Student submissions downloaded from Canvas / Moodle are usually **a single ZIP — it cannot be graded directly**. Prepare it like this:

**Step 1: Download and unzip.** Download the submissions archive (e.g. `submissions.zip`) and **extract it** (right-click → Extract). A good habit is to work inside the bundled `work/downloads/` folder and make a subfolder for each assignment:

```
project folder/
└── work/
    └── downloads/
        └── homework4/          ← extract into this folder
            ├── 20230001_StudentA_hw4.pdf
            ├── 20230002_StudentB_hw4.pdf
            └── 20230003_StudentC_hw4.jpg   ← images work too
```

**Step 2: Check the folder depth.** The tool **only reads the first level** of the folder you select — it does not look into subfolders. When you open the chosen folder, you should see the student PDFs **directly**. If extraction added an extra layer (e.g. `homework4/submissions/student.pdf`), move the PDFs up one level into `homework4/`, or select the folder that actually contains the PDFs when setting the path.

**Step 3: Select it in the app.** After launching, click **Set Path** and choose the folder containing the student work — **not** the ZIP file itself.

Three key rules:

1. **It must be an extracted folder** — a ZIP archive cannot be graded.
2. **Filenames must start with a student identifier** (student number / SIS Login ID / ID all work). The app uses the leading number to match scores to students. Use underscores, e.g. `20230001_StudentA_hw4.pdf`.
3. PDFs are supported, as well as JPG / PNG / BMP / WEBP / GIF images (auto-converted to single-page PDFs).

> Submissions exported from Canvas / Moodle already carry student identifiers in the filenames, so no renaming is usually needed.

---

## 3. Launch and use

In the project folder, run:

```bash
python src/main.py
```

The app **starts full-screen** by default. `F11` toggles full-screen / windowed, `Esc` leaves full-screen.

The toolbar wraps onto as many rows as needed for the current screen width (verified from 700 px to 1920 px — no button is pushed off-screen); an over-long batch name is elided with the full name available on hover. The toolbar always shows **"item N of M · page P of Q"** — the former is which submission you are on (not how many are finished), the latter is the current page of that student's work.

> The slow start-up has been diagnosed and fixed: PyMuPDF 2.0 used to pull in
> `pymupdf4llm`, `tabulate` and other modules this tool never uses, costing about
> 2.1 s per import. On 2.1 it takes about 0.43 s, so **total start-up dropped from
> about 5.9 s to about 0.53 s**. If you still see a slow start on another machine,
> check that `pip show pymupdf` reports 2.1 or newer.

### 3.1 Choose the homework folder

Click **Set Path** on the toolbar and select the folder you prepared. The app lists all PDFs / images inside, sorted by filename.

### 3.2 Grade one by one

Click on the page to place marks. The toolbar offers:

| Button | Shortcut | Action |
|--------|----------|--------|
| Check | `T` | Checkmark (correct) |
| Cross | `C` | Cross (wrong) |
| Half | `B` | Half-right (check with a slash) |
| Score | `S` | Drop a score at the chosen value (e.g. +5) |
| Erase | `E` | Remove the last mark or comment (right-click also works) |
| Comment | — | Write a comment where you click; pick a preset or type your own |

- **Next student:** `Ctrl+N`; previous `Ctrl+P`; first `Ctrl+F`; last `Ctrl+L`
- **Jump to next ungraded student:** `Ctrl+G`
- **Grade a late submission:** `Ctrl+Shift+L` (see 3.3 below)
- **Full-screen toggle:** `F11`; leave full-screen `Esc`
- **Turn page:** `Ctrl+,` previous, `Ctrl+.` next
- **Zoom:** `Ctrl+-` / `Ctrl++`
- **Undo / Redo:** `Ctrl+Z` / `Ctrl+R`

Switching students **auto-saves** the current one, so nothing is lost.

Mark and comment sizes scale with the page — whether a student submits A4 or a large scan, on-screen and exported results look consistent.

### 3.3 Grade a late submission

When a student hands work in late, click **Late** on the toolbar (`Ctrl+Shift+L`) and pick their file:

- the file is copied into the current homework folder and graded **inside the current batch**;
- the batch fingerprint is refreshed immediately, so the next launch will not treat it as a new assignment and existing grading records are not lost;
- once graded, click "Done" — the late student's score is written into the CSV together with everyone else.

If a file with the same name already exists you are asked before it is overwritten.

### 3.4 Set the full score

The "Full score" field on the right defaults to 100; change it per assignment. An over-score total is highlighted in red.

---

## 4. Export results (important)

When done, click **Export Canvas** on the toolbar. A series of dialogs appears:

### Step 1: Choose the gradebook CSV (first time only)

Export the gradebook CSV from Canvas Grades and select it here.

The app **remembers the CSV per assignment batch**: further exports in the same batch update the same file without asking again. To switch to a different CSV (for example after re-downloading from Canvas), click **Change CSV** on the toolbar to clear the memory. Each batch remembers its own file.

### Step 2: Choose the assignment column

The app detects assignment columns from the CSV header (e.g. `Homework 1 (135353)`, with the assignment ID in parentheses). Pick the right one from the dropdown — no manual ID typing.

### Step 3: Missing submissions are left blank

Students without a score are split into two groups:

- **No submission** (no file in the folder) → the cell is left **blank**; a zero is no longer written;
- **Submitted but not graded yet** (file present, not graded in this batch) → the **existing value is preserved**, never cleared by accident.

There is nothing to choose here; the completion dialog reports how many cells were blanked and how many were preserved.

> If the gradebook CSV is open in Excel / WPS / Notepad, `os.replace` fails on
> Windows with "access denied". The app detects the lock first and tells you to
> close that program instead of surfacing a raw error code; the original file is
> never damaged and no `.tmp` file is left behind. Close it and click **Export
> Canvas** again.

### Step 4: Choose where to save the ZIP

Finally, choose where to save the annotated PDF archive. The app pre-fills a sensible name and location (next to the gradebook) — usually just confirm. Default naming:

- **First export:** same as the homework folder, e.g. `submissions_5.zip`;
- **Second export:** automatically suffixed with `_done`, e.g. `submissions_5_done.zip`;
- **Third and later:** `submissions_5_done2.zip`, `submissions_5_done3.zip`, …

The suffix is decided by which files actually exist on disk, so a lost counter can never overwrite an existing archive. After grading late submissions, export again to get a `_done` archive distinct from the first one.

When finished:

- You get a **ZIP**: all annotated PDFs from the current batch, filenames unchanged → upload it to Canvas / Moodle's "bulk upload submissions" so students see your comments.
- **The gradebook CSV is updated in place**: scores are filled into the column you chose; re-import that CSV into Grades if you want to sync them to Canvas.

> The export uses a Moodle / Canvas-compatible ZIP layout (UTF-8 flags on Chinese filenames), avoiding the "problem with the submission file" upload error.

---

## 5. Where results are stored

The app creates a `done/` folder inside your homework directory, separated by batch:

```
homework folder/
├── StudentA.pdf
├── StudentB.pdf
└── done/
    ├── _batches.json              # batch list
    └── batch_xxx/                 # one assignment
        ├── StudentA.pdf           # annotated result
        ├── StudentA.marks.json    # mark coordinates + comments (for restore)
        └── scores.csv             # score summary for this assignment
```

`done/` holds your real grading data and is excluded by `.gitignore` — it will never enter the code repo. To move your progress to another computer, copy this folder along.

---

## 6. Multiple assignments stay separate

The app detects "is this the same assignment":

- Folder contents unchanged → treated as a continuation of the same batch
- New submissions (filenames/sizes changed) → a new batch is created automatically

You can also use the **Batch** button on the toolbar to switch or create batches manually.

Each `marks.json` also records the source file's size and modification time, so even if the batch name is the same, replacing the source PDF won't wrongly restore old marks.

---

## 7. FAQ

**Q: `ModuleNotFoundError` (can't find canvas_export, etc.)?**
Run `python src/main.py` from the **project root folder** (not from inside `src/` or elsewhere).

**Q: The app opens empty / finds no students?**
Make sure you used **Set Path** to select the **extracted folder** (not the ZIP), that the PDFs sit directly in that folder's first level, and that filenames start with a student number or ID.

**Q: Scores don't match students on export?**
The leading number in each filename must match the SIS Login ID / ID in the Canvas gradebook. Name matching is also supported. The post-export dialog lists unmatched students — adjust filenames accordingly.

**Q: Chinese comments show as garbled text or boxes?**
The app uses a built-in CJK font, so this shouldn't happen. Unsupported symbols (e.g. emoji) are silently skipped.

**Q: I changed the source code — do already-exported PDFs update?**
No. Mark shapes are rendering logic; code changes only affect future exports. To refresh an existing result, click "Done" again for that student.

**Q: Moodle says "problem re-uploading submission"?**
Use the ZIP exported by this app (encoding handled). Don't re-zip it with Windows "Compress as ZIP" — that mishandles Chinese filenames.

---

## 8. Privacy

- The app runs entirely on your machine and **never uploads student data**.
- This repository contains no real homework, gradebooks, student info or personal paths.
- `src/config.json` is excluded via `.gitignore`: the app writes local paths, the last opened student filename and the batch ID into it at runtime, so it is **not source code**. The repo ships `src/config.example.json` as a defaults template; deleting `config.json` simply starts the app with defaults.

---

## License

MIT License — see [LICENSE](LICENSE). Free to use, modify and distribute; keep the copyright notice.
