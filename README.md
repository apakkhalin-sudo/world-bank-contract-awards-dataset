# World Bank contract awards dataset: winners, prices and losing bidders

Who won World Bank-financed contracts, at what price, and which bidders were rejected and why. Two CSV files, parsed from 1,497 public award notices published between 25 November and 16 December 2026.

| File | Rows | One row per |
|---|---|---|
| [`data/awards.csv`](data/awards.csv) | 1,497 | contract award notice |
| [`data/bidders.csv`](data/bidders.csv) | 5,843 | bidder, including losers |

Join the files on `noticeId`.

## Three things in this sample

- **28% of competitive awards list only one bidder** (373 of 1,325 notices, leaving out direct selection). Notices may not list every bidder.
- **"Non Responsive" is the most common rejection reason**: 909 of the 1,668 rejected bids that give one. Only 83 were rejected for a price far above budget.
- **Half of the awards are small-purchase quotations**: 750 of 1,497 used Request for Quotations.

This is a sample of about three weeks, not a full history, so do not read long-term trends into it.

## Main columns

**awards.csv:** `noticeId`, `publishedDate`, `awardDate`, `country`, `projectName`, `contractDescription`, `procurementGroup` (GO goods, CW civil works, NC non-consulting services), `procurementMethod`, `winnerName`, `winnerCountry`, `contractPrice`, `contractCurrency`, `contractPriceUsd`, `contractDuration`, `bidderCount`, `sourceUrl`

**bidders.csv:** `noticeId`, `bidderName`, `bidderCountry`, `status` (awarded, evaluated, rejected), `bidPrice`, `evaluatedPrice`, their currencies, `rejectionReason`

## Limits

- Consulting contracts are left out, because many go to individuals.
- 99.9% of rows have a price, but only 15.7% have one in USD. Other currencies are not converted.
- Some notices give a region or no country instead of a project country.
- The source drops some accented letters from company names. Bidder country names are converted to English.

## Newer data, or one country only

This file is a snapshot. To pull current awards by country, keyword, date or winner's country, use the [World Bank Contract Awards tool on Apify](https://apify.com/assertive_amanita/worldbank-contract-awards?utm_source=github&utm_medium=dataset). I maintain it. The tool has no fee of its own; you pay only Apify platform usage.

## Source and licence

Data: The World Bank: Procurement Notice, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([dataset page](https://datacatalog.worldbank.org/search/dataset/0037776/procurement-notice)). Changes made: notice text split into columns, consulting contracts removed, bidder country names standardised. These CSV files are shared under the same licence; keep the attribution if you reuse them.

Not affiliated with or endorsed by the World Bank. To have an entry corrected or removed, open an issue.
