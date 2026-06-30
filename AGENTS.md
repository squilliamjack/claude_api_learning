# AGENTS.md

## Cursor Cloud specific instructions

This repo is a collection of standalone Python scripts exploring the Anthropic Claude API
(plus Voyage AI for the RAG example). There is no web server or long-running service — each
script is run directly with `python3 <script>.py` (see `README.md` for per-script descriptions).

### Running the scripts
- Dependencies are installed by the update script (`pip install -r requirements.txt`).
- Every script that calls Claude requires `ANTHROPIC_API_KEY`. `rag_pipeline.py` additionally
  requires `VOYAGE_API_KEY`. Scripts call `load_dotenv()`, so keys can be provided either as
  environment variables or in a `.env` file at the repo root (`.env` is gitignored).
- Without `ANTHROPIC_API_KEY`, scripts import and run up to the API call, then raise
  `Could not resolve authentication method` — this is expected and indicates only a missing key,
  not a broken environment.

### Non-obvious gotchas
- `problem_chain.py` is **interactive**: it calls `input()` for a file name and student name.
  Pipe input or run it in a terminal; it is not suitable for non-interactive automation.
- SQLite logic works without any API key: `students.db` ships with `students` and `sessions`
  tables, so DB-only paths (e.g. the query helpers in `sql_claude.py`, `tool_use_test.py`) can be
  exercised offline.
- Several scripts write output files into the repo root (e.g. `call_log.json`,
  `student_feedback.json`, `practice_problem_eval.json`, `<student>_<date>.md`). Some of these are
  gitignored; check `.gitignore` before committing generated artifacts.
- `rag_pipeline.py` reads `embeddings.json`, which is gitignored and not present by default. The
  PDF-chunking/embedding code that regenerates it is commented out and needs the source PDF plus a
  Voyage API key.
