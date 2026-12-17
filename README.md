# GA6 chart report

Exact daily revenue values (whole US dollars) read from the interactive
"Daily revenue" chart of TDS GA6.

- `report.json` – the assignment ID shown on the chart and one integer per date code.
- `extract.txt` – how the values are extracted, with the script used.

The chart draws only approximate points. The exact value for each date is
shown as a small image of digits when a point is selected, so the values are
decoded from those images and cross-checked against the chart's own scale
(see `extract.txt`).
