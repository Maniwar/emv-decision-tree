# EMV Decision Tree

A decision tree tool for project managers and anyone else who has to justify a path forward. List your options, add what could happen and how likely it is, and the app works out the expected monetary value (EMV) of each option, highlights the recommended path, and exports the answer for your work.

**Use it:** https://maniwar.github.io/emv-decision-tree/

**New here? Watch the 2-minute tutorial.** It builds a small decision from scratch, then shows the answer, the what-if check and the exports.

[![Watch the 2-minute tutorial](media/tutorial-poster.png)](https://maniwar.github.io/emv-decision-tree/media/emv-decision-tree-tutorial.mp4)

![The editor, with the live answer and the decision tree](screenshots/editor.png)

## What it does

- **Plain-language editor.** Name the decision, choose "lowest cost wins" or "highest value wins", then add options, outcomes, likelihoods and amounts. Amounts can be typed as 1.2M, 250k, 50% or 1.25M*10.
- **Live answer.** The recommendation, expected value, best case, worst case and chance of the worst case update as you type.
- **PMI-style diagram.** Squares for decisions, circles for uncertainties, triangles for results. The recommended path is highlighted and rejected options are struck through. Click anything on the diagram to edit it.
- **Explain any number.** Add a plain-language note to any amount or likelihood, for example "5 people × $10K a week × 2 weeks". Each explained number gets a numbered marker on the tree, and the notes appear on the slide, in the PowerPoint (on their own slide), in the report, in the CSV and in the summary text. The app flags amounts typed as calculations that still need a note.
- **Backup for the decision.** A step-by-step calculation, a table of every path, and a what-if chart that shows the break-even likelihood where the recommendation changes.
- **Exports.** One-slide PowerPoint (with the math in the speaker notes), slide image, diagram as PNG or SVG, a printable report (save as PDF), CSV for Excel or Google Sheets, summary text, share links and model files.
- **Adjustable layout.** Drag the divider to make the form wider or narrower; the app remembers your choice.
- **Many decisions.** A home screen keeps every decision you make, with search, duplicate, delete, backup and import.

![A one-slide export](screenshots/exported-slide.png)

## Privacy

Everything runs in your browser. Decisions are saved in your browser's local storage and never sent anywhere. Use "Back up all decisions" on the home screen to keep a copy or move them to another computer.

## Running it yourself

It's a single `index.html` file with no build step. Open it in a browser, or serve the folder with any static host.
