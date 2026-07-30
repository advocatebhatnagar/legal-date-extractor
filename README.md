# 📅 Legal Date Extractor

**Extract every date from a legal document — deadlines, hearing dates, contract dates — in seconds.**

When a junior lawyer hands you a 50-page contract and says "find all the deadlines," this tool does it in 0.2 seconds. It reads PDFs, Word docs, or plain text and outputs a clean categorized report.

```
⏰ Deadlines: 3  |  ⚖️ Hearings: 2  |  📝 Contracts: 5  |  📌 Other: 1
```

---

## 🧑‍🍳 The Recipe

This is a **recipe, not a product**. Clone it, run it, understand it, extend it. You learn by modifying.

### 📋 Ingredients

| Ingredient | Purpose |
|-----------|---------|
| Python 3.8+ | The cooking vessel |
| Your document (PDF/DOCX/TXT) | The raw material |
| 2 optional libraries | See below |

### 🔧 Prep Time: 2 minutes

```bash
# 1. Clone the recipe
git clone https://github.com/abhi1116/legal-date-extractor.git
cd legal-date-extractor

# 2. Install base — works with just plain text files
#    (PDF/DOCX support is optional — add them only if needed)

# Core only (text files work immediately):
# Nothing to install! Python's built-in re module is all we need.

# For PDF support (optional):
pip install pymupdf

# For DOCX support (optional):
pip install python-docx

# Or install everything:
pip install -r requirements.txt
```

### 🍳 Cook Time: 1 second

```bash
# Run on a PDF contract
python extractor.py contract.pdf

# Run on a plain text judgment
python extractor.py judgment.txt

# Run on a Word document
python extractor.py agreement.docx

# Get JSON output (for further processing)
python extractor.py --json contract.pdf

# Export dates as a calendar file
python extractor.py --ical contract.pdf
```

---

## 🧪 Try It Now

Run it on the sample contract below — no PDF reader needed:

```bash
# Create a sample contract
cat > sample_contract.txt << 'EOF'
                            EMPLOYMENT AGREEMENT

This Agreement is made on 15th January 2024 between ABC Corp and John Doe.

1. TERM: The employment shall commence on 1st February 2024 and continue
   until 31st January 2027, unless terminated earlier as per clause 5.

2. PROBATION: The Employee shall be on probation for 6 months from the
   start date, ending on 31st July 2024.

3. NOTICE PERIOD: Either party may terminate this agreement by giving
   30 days' written notice.

4. HEARING: Any dispute shall be listed for hearing on or before
   15th March 2024 at the Delhi High Court.

5. ANNUAL LEAVE: The Employee is entitled to 21 working days per year.
   Leave applications must be submitted at least 7 days in advance.

6. DEADLINES: The annual performance review must be completed by
   30th November 2024. All bonus payments shall be made before
   31st March 2025.

IN WITNESS WHEREOF, the parties have executed this Agreement on the
date first above written.

SIGNED on 15th January 2024 at Mumbai.
EOF

# Run the extractor
python extractor.py sample_contract.txt
```

### Expected output:

```
=================================================================
📅  LEGAL DATE EXTRACTOR — REPORT
📄  File: sample_contract.txt
📊  Total dates found: 8
     ⏰ Deadlines: 3  |  ⚖️ Hearings: 1  |  📝 Contracts: 4  |  📌 Other: 0
=================================================================

📝  CONTRACT

  1. 📅 15th January 2024
     📋 ...This Agreement is made on 【15th January 2024】 between ABC Corp...
     🔤 Format: Ordinal + Month + Year

  2. 📅 1st February 2024
     📋 ...employment shall commence on 【1st February 2024】 and continue...
     🔤 Format: Ordinal + Month + Year

...

⏰  DEADLINE

  1. 📅 30th November 2024
     📋 ...review must be completed by 【30th November 2024】. All bonus...
     🔤 Format: Ordinal + Month + Year
```

---

## 🧠 How It Works (The Teachy Part)

This project is a **tutorial in disguise**. Read the code top-to-bottom:

### Step 1: Read the document (`read_document`)
We detect the file format by extension (`.pdf`, `.docx`, `.txt`) and extract raw text. PDF uses PyMuPDF (fast C-based parser), DOCX uses python-docx (reads XML internally), and TXT is just a file read.

**Why this matters:** Most legal documents exist as PDFs. Being able to programmatically extract text from them is the first skill for any legal-tech project.

### Step 2: Find dates with regex (`find_dates`)
We use **regular expressions** — pattern matching on steroids. Each pattern targets a different date format:

| Pattern | Example | Why It Works |
|---------|---------|-------------|
| `\d{1,2}(st\|nd\|rd\|th)` | 15th January 2024 | English ordinal suffix |
| `\d{2}/\d{2}/\d{4}` | 01/02/2024 | Most common in Indian docs |
| `\d{4}-\d{2}-\d{2}` | 2024-01-01 | ISO standard format |

**Regex tip for legal-tech:** Always order patterns from most specific to most general. This prevents "2024" from matching inside "20240" or "12024."

### Step 3: Extract context (`find_dates`)
For each date found, we grab ~100 characters before and after. Why? A date in isolation is useless. "15th March" is just a date — but "appear before the court on 15th March" tells you it's a hearing.

### Step 4: Classify by keywords (`categorize_date`)
We scan the surrounding context for trigger words:

- **Deadline** → "deadline", "due date", "must file", "not later than", "within"
- **Hearing** → "hearing", "listed", "adjourned to", "appear before", "next date"
- **Contract** → "effective date", "commencement", "termination", "executed on"

**Why keywords instead of AI?** For an MVP, simple word matching gets ~80% accuracy instantly — no API costs, no latency, no dependencies. Lawyers use specific language; we exploit that. You can upgrade to an LLM later.

### Step 5: Format and output (`format_output`)
We group dates by category, count them, and present a clean report. The `--json` flag outputs structured data for further processing (e.g., feed into a calendar app).

---

## 🎯 Extensions (Your Turn)

Once you understand the recipe, try adding:

1. **Hindi/Saka calendar support** — Add regex patterns for Hindi month names
2. **Relative dates** — "within 30 days of signing" (these don't have fixed dates)
3. **LLM classification** — Replace keyword matching with a small model (GPT-4o-mini costs pennies)
4. **Web UI** — Wrap it in Streamlit: `pip install streamlit && streamlit run app.py`
5. **Batch processing** — Point it at a folder of documents
6. **Calendar export** — We have basic ICS support; extend it with proper time assignments
7. **Docker** — Package it so non-Python-users can run it with `docker run`

---

## 🏗️ Project Structure

```
legal-date-extractor/
├── extractor.py          # The tool (heavily commented ~400 lines)
├── requirements.txt      # Dependencies (both optional)
├── README.md             # This recipe
├── sample_contract.txt   # Sample file to test with
└── examples/
    └── output_example.txt  # Sample output
```

---

## 📜 License

MIT — Use it, modify it, share it. If you build something cool, tell me.

---

## 🤝 Contributing

Found a date pattern I missed? Have a better classification approach? Open an issue or send a PR. This is meant to grow.

---

*Built by Abhinav Bhatnagar — Legal-tech enthusiast, one commit at a time.*
