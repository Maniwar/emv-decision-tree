# EMV Decision Tree

A decision tree tool for project managers and anyone else who has to justify a path forward. List your options, add what could happen and how likely it is, and the app works out the expected monetary value (EMV) of each option, highlights the recommended path, and exports the answer for your work.

**Use it:** https://maniwar.github.io/emv-decision-tree/

![The editor, with the live answer and the decision tree](screenshots/editor.png)

## What it does

- **Plain-language editor.** Name the decision, choose "lowest cost wins" or "highest value wins", then add options, outcomes, likelihoods and amounts. Amounts can be typed as 1.2M, 250k, 50% or 1.25M*10.
- **Live answer.** The recommendation, expected value, best case, worst case and chance of the worst case update as you type.
- **PMI-style diagram.** Squares for decisions, circles for uncertainties, triangles for results. The recommended path is highlighted and rejected options are struck through. Click anything on the diagram to edit it.
- **Backup for the decision.** A step-by-step calculation, a table of every path, and a what-if chart that shows the break-even likelihood where the recommendation changes.
- **Exports.** One-slide PowerPoint (with the math in the speaker notes), slide image, diagram as PNG or SVG, a printable report (save as PDF), CSV for Excel or Google Sheets, summary text, share links and model files.
- **Many decisions.** A home screen keeps every decision you make, with search, duplicate, delete, backup and import.

![A one-slide export](screenshots/exported-slide.png)

## Privacy

Everything runs in your browser. Decisions are saved in your browser's local storage and never sent anywhere. Use "Back up all decisions" on the home screen to keep a copy or move them to another computer.

## Running it yourself

It's a single `index.html` file with no build step. Open it in a browser, or serve the folder with any static host.
