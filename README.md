# BAI702 · Machine Learning II — free VTU exam-prep site

Static, dependency-free course site for **BAI702 Machine Learning II** — the
exam-preparation hub: **one exam preparation notes PDF per module (5 PDFs)**, a
**notes video for every module**, the **syllabus**, and the **Dec 25 – Jan 26 question
paper with its written answers** — **8 free downloads** in total, all on Google Drive.

Branding and design are identical to the BCG701 / BCS701 / BIS701 sites: *VTU Lecturer
Notes by Dr. Lokesh M R*.

## What is on the page

| Section | Contents |
| --- | --- |
| Hero | Course title, facts (5 notes videos · 5 module PDFs · 8 PDFs · ₹0), lazy Module-1 player, jump chips M1–M5 |
| `#downloads` | Syllabus · Exam Preparation Module 1–5 Notes · Dec 25–Jan 26 question paper · its answers |
| `#notes` | 5 lazy YouTube player cards — each with its own **Notes PDF** link beside the video, plus a module strip for quick jumps |
| `#paper` | Dec 25 – Jan 26 paper + written answers (PDF buttons). No answer videos were supplied, so none are shown |
| `#prepare` | 4-step routine (ends with attempting the paper), usage tips, final-week revision table, disclaimer |
| `#about` | About the course (fact grid) + about the lecturer + social pills |
| `#instructor` | Dr. Lokesh M R profile + social pills |
| `#resources` | YouTube · Telegram · WhatsApp · Instagram · GitHub |
| `#faq` | 6 questions |

> No text book is linked for this course, so the page makes no text-book claims —
> descriptions, JSON-LD, revision table and FAQ all refer to the notes and the paper.

## Files

```
bai702-exam-repo/
├── index.html                  the whole site (HTML + CSS + vanilla JS, one file)
├── dr_lokesh_professor_new.png portrait used by the instructor card / og:image
├── logo.svg / logo.png         VTU Lecturer Notes logo (header, footer, favicon)
├── render.yaml                 Render static-site blueprint
├── robots.txt                  allow all
├── README.md
├── .gitignore
└── .nojekyll                   harmless here; needed if you ever use GitHub Pages
```

Zip for download: `bai702-exam-repo.zip`.

## Link table (verbatim — verified against the source table)

| Resource | Link |
| --- | --- |
| Syllabus | `drive.google.com/file/d/1b5TxkGXwIbi1Wnjg3DED1ptfnIXG_fAs/view` |
| Exam Prep Module 1 Notes | `1a_w9UPLhsd4NeoJOBrMlVUHM4-GiSN64` |
| Exam Prep Module 2 Notes | `1e03jdi-D85K2ZVDuYaYAwvMhVWU-Otf-` |
| Exam Prep Module 3 Notes | `12cBd06yd9LZKcqHfTyY-76vJw6z4MBTa` |
| Exam Prep Module 4 Notes | `12KUldNjdvccnXcpIfnyXpFswnAgFnC52` |
| Exam Prep Module 5 Notes | `1xADxGdIFpjChuMEi6eLiVxcdEoBjWEr7` |
| Dec 25–Jan 26 Question Paper | `16BZaJ7OCUkRm7YitxvOj-00fJZyAL5XC` |
| Dec 25–Jan 26 Answers | `1oHZyNWgjyWUDD3rlM5mj8I81SgQZ5Bgm` |
| Notes video M1–M5 | `NaJB9eXXqac` · `mUrCoXwW3a8` · `0FMtghAFUXE` · `w-jdcG28d64` · `3BvwZPLqfc8` |

## Rebuild

The page is generated — do not hand-edit `index.html`.

```bash
python3 build_bai702_exam.py      # writes bai702-exam-site/index.html
```

The builder reads the design system from `bcs703-site/index.html` and keeps all
link data in one block at the top of `build_bai702_exam.py`.

## Deploy

1. Push this folder as a new GitHub repository named `bai702-machine-learning-ii`.
2. On Render: **New → Blueprint**, pick the repo — `render.yaml` creates the static site
   (publish path `.`, no build command).
3. The expected URL is `https://bai702-machine-learning-ii.onrender.com/` — it is already
   set as `canonical` and `og:url` in `index.html`. If Render assigns a different
   subdomain (the name was taken), change `SITE_URL` in `build_bai702_exam.py`, rebuild,
   and commit.

Full walkthrough with a pre-share checklist and troubleshooting table: see
`DEPLOY-GITHUB-RENDER.md`.

## Placeholders still open

- [ ] `[Add institution]` — instructor role line and footer (2 occurrences).
- [ ] Optional: a 1200×630 `og-image.jpg` for richer link previews.
