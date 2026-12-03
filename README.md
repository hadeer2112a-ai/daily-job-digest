# Daily Job Digest

A personal job-search automation: a scheduled OpenAI task that searches for new legal and legal-adjacent job postings every day, filters them against my own criteria, and emails me one short digest.

## What it is

I graduated in law in 2026 and started my first job search. Checking job boards by hand every morning was slow and easy to skip, so I set up a scheduled task in OpenAI with a written set of instructions and let it do the scanning. Every day it searches for entry-level legal work in Cairo and Giza, checks the postings it finds, drops anything that does not fit, and sends one email with the roles worth looking at. I read the digest each morning and decide what to apply to.

## How it works

1. **Schedule.** The task runs once a day and starts from the same instruction set every time.
2. **Search.** It looks for fresh-graduate and junior roles in in-house legal affairs, contracts, compliance, document management and legal operations in Cairo and Giza, plus legal-adjacent roles in insurance, banking operations and administration.
3. **Filter.** It excludes litigation and law-firm work, call centres, sales and target-based roles. It drops postings that are closed or old, and flags any role that needs a stronger level of English than mine.
4. **Deduplicate.** Jobs already sent in an earlier report are not repeated.
5. **Write.** The digest is in Arabic. Each role gets a line on why it fits, a note on the gap if there is one, and a link to the posting. When there is nothing new, it says so instead of padding.
6. **Deliver.** The report arrives by email, every day.

## Tools used

- **OpenAI scheduled task**: runs the daily job and holds the instruction prompt
- **Web search and page checks inside the task**: finds listings and confirms they are still open
- **Email delivery to my Gmail inbox**
- **n8n**: a separate practice workflow that sends a formatted summary email of new support tickets

## What I learned

- The output is only as good as the instructions. My first digests were noisy until I wrote down exactly what counted as a fit, what to exclude, and what "new" meant.
- Filtering is harder than searching. Most of the work went into the rules that remove a posting, not the ones that find it.
- An automation that repeats itself gets ignored. Remembering what was already sent is what made the digest readable.
- Writing the rules down forced me to say what I actually want in a job, which was useful on its own.
- The next version I want to build is the same logic in n8n, where every step is visible and I can change one part without rewriting the whole prompt.

## Note on this repository

This repository is a write-up of the project: the instruction set and the rules behind it. The automation runs as a scheduled task inside OpenAI, so there is no separate application code here.

Hadeer El-Sherbiny, law graduate (Cairo University, 2026), building automation workflows.

