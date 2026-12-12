# Expense Dashboard for Dutch Bank Exports
## Problem: 
Students and expats juggle several Dutch bank accounts whose CSV exports all use different columns and formats. Budgeting apps cost money or ask for bank access. People want a private, local tool that turns the CSVs they already have into a single, categorised budget overview, with their data never leaving their brower..
## What it does 
- **Imports CSV exports from multiple Dutch banks.** Each bank gets a column-mapping profile, so ING, ABN AMRO, Rabobank and others all load without manual cleanup.
- **Normalises every transaction into one model.** Dates, amounts, and descriptions are converted to a single consistent format, so accounts from different banks can be viewed together.
- **Handles messy files.** Malformed rows and broken exports are caught and reported instead of crashing the app or silently corrupting your data.
- **Categorises spending with editable rules.** Rules like "Albert Heijn → Groceries" are applied automatically, and you can add or change them yourself.
- **Visualises where your money goes.** Monthly totals and per-category charts show trends at a glance.
- **Warns you when you go over budget.** Set a threshold per category and see a warning as soon as you exceed it.
- **Keeps your data private.** Everything runs in your browser, with no account, no bank login, no server, and nothing uploaded.
## Architecture (Mermaid C4 container diagram + 1 sequence diagram)
## Tech stack & why (each choice + one-line reason; link ADRs)
## Quality (tests, coverage, eval metrics table, load-test result)
## Run it locally (5 commands or fewer; .env.example provided)
## Key decisions (3 trade-offs you made and what you gave up)
## Limitations & next (honest; shows judgement) A list of blockers and how you tackled them
## What I learned (2-3 sentences)
