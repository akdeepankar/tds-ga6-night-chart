# GA6 night chart report

`report.json` holds the daily revenue read from my GA6 "The chart without a CSV" chart,
as whole-dollar integers keyed by the chart's date codes, plus the assignment ID shown on the chart.

It was produced by an unattended agent (`extract.txt`) that watched the GA6 page,
opened the chart when it became available, read the chart's data from its network
responses, its chart-library objects and its tooltips, cross-checked them, and published
this commit.

Extracted at: 2026-12-18T21:16:29+00:00
Sources: read 12 values from embedded digit images
