# Vietnam banks: bad debt, real-estate lending and the housing outlook

Quarterly loan-quality data for 17 listed Vietnamese banks, Q1/2022 – Q3/2026, read from each bank's own financial statements. It is joined with interest rates and housing-market data to ask whether house prices are likely to rise or fall over the next 6 months.

**Interactive charts:** https://clu3.github.io/banks/

## Reports

| Report | Language |
|---|---|
| [Interest rates, bank loan quality and housing prices: 6-month outlook](reports/macro/analysis-rates-npl-housing-2026-12.md) | English |
| [Bad debt and real-estate lending, consolidated figures](reports/hop-nhat/2026-Q3/phan-tich.md) · [tables](reports/hop-nhat/2026-Q3/tables.md) | Vietnamese |
| [Bad debt and real-estate lending, bank-only figures](reports/rieng-le/2026-Q3/phan-tich.md) · [tables](reports/rieng-le/2026-Q3/tables.md) | Vietnamese |
| [Interest rates and credit, 2022–2026](reports/macro/rates.md) | English |
| [Housing market: prices, supply, transactions, forecasts](reports/macro/re_market.md) | English |

## Charts

- [Consolidated figures](https://clu3.github.io/banks/hop-nhat.html) (hợp nhất): the bank group, including consumer-finance and securities subsidiaries.
- [Bank-only figures](https://clu3.github.io/banks/rieng-le.html) (riêng lẻ): the parent bank only.

Each page lets you pick up to 6 lines, including a "Gộp 17 NH" line that sums all 17 banks before taking ratios.

## Data

- `reports/<hop-nhat|rieng-le>/<quarter>/no-xau-*.xlsx`: loans by group 1–5, provisions and real-estate loans per bank per quarter, with a link to the source report for every period.
- `reports/<hop-nhat|rieng-le>/<quarter>/loans.json`: the same numbers in millions of VND, as used by the charts.
- `reports/macro/bank_aggregate_hop-nhat.csv`: the 17-bank aggregate by quarter.
- `reports/macro/rates.json`, `reports/macro/re_market.json`: rates and housing data, with a source URL for every number.

## Terms

- **Group 1–5:** the State Bank of Vietnam's loan classes. Group 2 is 10–90 days overdue; groups 3–5 are bad debt (NPL).
- **Coverage:** loan-loss provisions divided by bad debt.
- **Real-estate loans:** loans to real-estate businesses (developers), as each bank labels the line in its loans-by-sector note. Home loans to individuals are not included, and banks do not publish bad debt by sector.

## Method and limits

- Source: the PDF financial statements on each bank's own public investor-relations website. For MB (its site blocks automated downloads) and for VietinBank before 2023 (not downloadable from its site), the PDFs are Vietstock's copies of the same files as filed on the HOSE exchange. No pre-compiled figures from exchanges or data vendors are used; every number is read from the notes of the statement itself, and the Excel files link to the source file for each period.
- Most statements are scanned PDFs, read by OCR. Each period is checked so that groups 1–5 add up to total loans.
- Figures are as first reported. Later restatements are not applied.
- The housing outlook is a reasoned reading of one earlier rate cycle (2022–23), not a statistical model.
- This is not investment advice.
