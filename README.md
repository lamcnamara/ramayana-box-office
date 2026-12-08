# Ramayana: Part 1 (2026) — Box-office snapshot

[Open the interactive dashboard](https://lamcnamara.github.io/ramayana-box-office/ramayana-box-office-snapshot-v2.html) · [Download the standalone HTML](https://raw.githubusercontent.com/lamcnamara/ramayana-box-office/main/ramayana-box-office-snapshot-v2.html)

The 8 December 2026 edition follows the [three daily series](ramayana-box-office-snapshot-v2.html#trends) through **Monday, 7 December**. Sacnilk estimates ₹1,915.35 crore worldwide, including ₹1,283.35 crore in India. The US and Canada reached $32,057,044, including Monday’s provisional $25,000. The [fifth weekend](ramayana-box-office-snapshot-v2.html#weekend-earnings) earned $376,231 in 225 theaters.

The [5–8 December briefing](ramayana-box-office-snapshot-v2.html#news) covers Tuesday’s ₹1,919.95 crore worldwide estimate, the December 11 Taiwan booking and the possible January opening in mainland China. The [release map](ramayana-box-office-snapshot-v2.html#release-map) runs through December 8 and adds a documented November screening in the Republic of the Congo. The [market directory](ramayana-box-office-snapshot-v2.html#market-directory) includes Egypt’s EGP 200,360 run and fresh local weekend charts. [The First Two Weeks](ramayana-box-office-snapshot-v2.html#reading-title) covers November 5–18.

## Reading the figures

- **North America** covers the US and Canada. The daily series uses whole US dollars from The Numbers, cross-checked against Box Office Mojo. Opening-night previews are allocated once.
- **India and worldwide** use Sacnilk’s gross estimates in rupee crore. Worldwide includes India and overseas revenue. The default conversion is ₹94 per US dollar. Changing the rate updates the charts and tables together.
- **Reception** has its own review date. Ticket-platform votes, opening-weekend exit polling, and published criticism each describe a different group of people. The dashboard links the sources next to the findings.

## Open it offline

Select **Release map** for the 4 November–8 December replay. The US and Canada share one daily bar, including the November 4 preview. India, Australia, Germany, Malaysia, New Zealand, Singapore and the UK also have daily series. Other reporting markets update from dated totals. Where a publisher gives both a period gross and its cumulative closing balance, subtraction establishes the balance immediately before that period. Market details link the evidence and identify estimates or reconstructions.

The map labels the largest available grosses on each date. Select a territory or zoom to inspect a smaller market. **Market grosses** ranks all available reports, shows each reporting date and displays daily receipts when established. The **US$ / ₹ crore** switch uses the dashboard’s exchange rate.

Download `ramayana-box-office-snapshot-v2.html` and open it in a browser. The data, styles, and scripts are embedded. Use the chart controls to select a market or period. With the chart focused, use the arrow keys to inspect dates, or open **Daily data** for the tables.

## Verify or refresh an edition

The [international ledger](ramayana-box-office/international.json) records local figures, issue dates, units, preview notes, watchlists and reception sources. The editable [daily source ledger](ramayana-box-office/snapshot.json) records daily observations, publisher URLs, estimates, and dated revisions. From the repository root, verify the saved edition with Node.js 18 or later:

```sh
node ramayana-box-office/scripts/refresh.mjs --check
```

For a data update, review the evidence first, follow the manual runbook, and commit the ledger, regenerated HTML, and project status together. The publisher works offline. [Manual runbook](ramayana-box-office/docs/RUNBOOK.md) · [Reporting decisions](ramayana-box-office/docs/DECISIONS.md) · [Project status](ramayana-box-office/docs/PROJECT_STATUS.md)

## Attribution and corrections

Lauren McNamara maintains this independent dashboard. The source register identifies the publishers behind the figures, and the reception sections link each review and audience measure. To report a correction, include the market, reporting date, figure or passage, and a link to the original evidence. [Open an issue](https://github.com/lamcnamara/ramayana-box-office/issues)
