# PDI GRAPH 📉

Browser-based Excel analytics for KNEST quality data.

## Scope
The application reads only these worksheets:
- `REJECTION`
- `REWORK`
- `GROOVE`

All other worksheets are ignored. Each worksheet has its own isolated dataset, filters and graphs. Graph values are calculated using the sum of `QTY`.

## Features
- Upload one or multiple monthly Excel workbooks.
- Detect header row using DATE, QTY and UNIT (within first 20 rows).
- Separate date-wise, unit-wise, reason-wise, operation-wise, part-wise and location-wise charts for each module.
- Month, unit and location filters.
- Browser-only processing; workbook data is not sent to a server.

## Run
Open `index.html` in a modern browser. Internet access is needed for SheetJS and Chart.js CDN libraries.

For local testing:
```bash
python -m http.server 5500
```
Open http://localhost:5500
