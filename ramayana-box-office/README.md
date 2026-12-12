# Ramayana box-office snapshot

Open [the standalone snapshot](../ramayana-box-office-snapshot-v2.html) to read the report. Its **Refresh record** gives the last review date, the common market cutoff, source links and the next reporting question.

To start another review, ask **“Refresh the Ramayana box-office snapshot.”** Follow [the manual runbook](docs/RUNBOOK.md) for a new date, a correction or a check that finds no change.

| File | Use |
| --- | --- |
| [Project status](docs/PROJECT_STATUS.md) | Resume at the open source check and expansion queue. |
| [Source and data ledger](snapshot.json) | Edit native-unit daily figures, source records, dated reviews and opportunities. |
| [Architecture](docs/ARCHITECTURE.md) | Understand what is editable and how the standalone page is produced. |
| [Decisions](docs/DECISIONS.md) | Find the market definitions, preview treatment and connected-system assessment. |
| [Runbook](docs/RUNBOOK.md) | Research, reconcile, publish and verify a manual refresh. |

From the workspace root, run `node ramayana-box-office/scripts/refresh.mjs --check` to verify the saved edition offline. The reader only needs the HTML file.

## December 12 edition

The [daily charts](../ramayana-box-office-snapshot-v2.html#trends) close on Thursday, December 10, at ₹1,926.62 crore worldwide, ₹1,291.87 crore in India and $32,158,413 in the US and Canada. The [December 9–12 news briefing](../ramayana-box-office-snapshot-v2.html#news) carries Sacnilk’s Saturday worldwide estimate of ₹1,936.50 crore. The [weekend comparison](../ramayana-box-office-snapshot-v2.html#weekend-earnings) uses December 4–6. [The First Two Weeks](../ramayana-box-office-snapshot-v2.html#reading-title) covers November 5–18.

The [release map](../ramayana-box-office-snapshot-v2.html#release-map) runs through December 12. Cameroon joins the November 6 releases. Taiwan’s advertised December 11 date awaits confirmation. Select Colombia or South Africa to see the new weekend balances, or France to compare the dates of the latest gross and admission count.

## Edition 3 · International markets

The [international panel](../ramayana-box-office-snapshot-v2.html#international) compares six weekly local-currency charts. The [directory](../ramayana-box-office-snapshot-v2.html#market-directory) includes 37 markets with figures and three release watchlists for Cameroon, Mexico and the Republic of the Congo. Each market links its reports and the next place to check. The [international reception section](../ramayana-box-office-snapshot-v2.html#international-reception) includes local criticism and audience reporting from the UK, Australia, France, Vietnam, Brazil, Czechia and Argentina.

Edit [international.json](international.json) for the market observations, reporting windows, sources and reception. Publish and check it with the same commands as the daily ledger.
