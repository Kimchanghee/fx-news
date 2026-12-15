---
title: "ECB Euro Reference Rate Currencies: 29 Listed at 2026-12-14"
description: "ECB euro reference rate currencies: the feed lists 29 as of 2026-12-14. This site's dataset covers 24, and five codes are missing. Check each one in the feed."
question: "Which currencies does the ECB publish euro reference rates for?"
answer: "The European Central Bank (ECB) publishes euro reference rates for 29 currencies, as its 90-day XML feed showed on 2026-12-14. They are quoted as units of each currency per one euro, such as 99.145 Indian rupees and 1.0754 US dollars on that date. The Russian rouble is absent: the ECB suspended its rate until further notice."
shelf: "Currencies"
datePublished: 2026-12-15
updated: 2026-12-15
data_asof: "ECB euro reference rates 90-day XML feed (newest entry 2026-12-14) and ECB euro reference rates index page; checked 2026-12-15"
sources:
  - name: "European Central Bank — euro reference rates 90-day XML feed (eurofxref-hist-90d.xml)"
    url: "https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml"
  - name: "European Central Bank — euro foreign exchange reference rates (index page)"
    url: "https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html"
faq:
  - q: "Does the ECB publish a euro reference rate for every currency?"
    a: "No. The ECB page and its 90-day feed both list 29 currencies, and the Russian rouble is not among them because its rate was suspended."
  - q: "Is the ECB reference rate the price a bank gives for a currency?"
    a: "No. The ECB says its rates are published for information purposes only, and it strongly discourages using them for transactions."
  - q: "Which date is the newest entry in the ECB 90-day feed?"
    a: "The newest entry in the feed is dated 2026-12-14, the latest date checked on 2026-12-15."
related: ["ecb-reference-rates-explained", "which-exchange-rate-to-use-for-past-transactions", "how-to-read-a-currency-quote"]
pages: []
status: "published"
---

## Key numbers

Check any figure with the [historical converter](/tools/historical-converter/) by entering an ECB date and an amount. The full currency list is also on the [ECB euro reference rates page](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html).

- **29 currency codes in the ECB feed**: the 90-day XML feed carries the same 29 codes in each date block, with the newest entry on 2026-12-14. Source: European Central Bank, 90-day XML feed, checked 2026-12-15.
- **24 codes in the site's euro-rate dataset**: the dataset is dated 2026-12-14 and holds 24 of the ECB codes. Source: site euro-rate dataset, as of 2026-12-14.
- **5 ECB codes missing from the dataset**: RON, ISK, ILS, MYR and PHP. Source: comparison of the ECB feed with the site dataset, 2026-12-14.
- **Rouble rate suspended**: the ECB suspended its euro reference rate for the Russian rouble \"until further notice\", and its last EUR/RUB rate was published on 1 March 2022. Source: ECB euro reference rates page, checked 2026-12-15.

<figure class="nw-chart"><img src="/images/guides/ecb-euro-reference-rate-currencies.svg" width="720" height="420" alt="Currency codes in ECB feed vs site dataset" loading="lazy" decoding="async" style="width:100%;max-width:720px;height:auto"><figcaption>Source: European Central Bank — euro reference rates 90-day XML feed (eurofxref-hist-90d.xml); site euro-rate dataset, 2026-12-14</figcaption></figure>

## Which currencies does the ECB publish euro reference rates for?

The European Central Bank (ECB) publishes euro reference rates for 29 currencies, and the same 29 codes appear in every date block of its 90-day feed. Each rate is units of the foreign currency per one euro, so a higher figure means the euro buys more of that currency.

| Item | Count (codes) | As of |
|---|---|---|
| ECB 90-day feed | 29 | 2026-12-14 |
| Site euro-rate dataset | 24 | 2026-12-14 |
| In ECB feed, not in dataset | 5 | 2026-12-14 |

The 29 codes, in feed order, are USD, JPY, CZK, DKK, GBP, HUF, PLN, RON, SEK, CHF, ISK, NOK, TRY, AUD, BRL, CAD, CNY, HKD, IDR, ILS, INR, KRW, MXN, MYR, NZD, PHP, SGD, THB and ZAR. The ECB page names the same set of codes, so the feed and the page agree on the count.

## Which ECB currencies are not in the site's dataset?

The site's euro-rate dataset holds 24 codes: USD, JPY, GBP, CHF, AUD, CAD, NZD, SEK, NOK, DKK, PLN, CZK, HUF, CNY, HKD, SGD, KRW, INR, IDR, THB, MXN, BRL, ZAR and TRY. All 24 appear in the 29-code ECB feed, so the site list is a subset of the ECB list.

The five ECB codes outside the site's set are RON, ISK, ILS, MYR and PHP. The table gives their rates from the feed for 2026-12-14.

| Code | ECB rate, 2026-12-14 | Unit |
|---|---|---|
| RON | 5.3487 | units per EUR |
| ISK | 136.8 | units per EUR |
| ILS | 3.5726 | units per EUR |
| MYR | 4.4887 | units per EUR |
| PHP | 68.947 | units per EUR |

A reader who needs one of these five rates has to read it from the ECB feed, because the site's dataset does not carry it. The feed gives one rate per currency per date, so each figure above is the single value the ECB published for that code on 2026-12-14.

<figure class="nw-chart"><img src="/images/guides/ecb-euro-reference-rate-currencies-2.svg" width="720" height="420" alt="ECB rates for five codes missing from the site dataset" loading="lazy" decoding="async" style="width:100%;max-width:720px;height:auto"><figcaption>Source: European Central Bank — euro reference rates 90-day XML feed (eurofxref-hist-90d.xml), 2026-12-14</figcaption></figure>

## Why is the Russian rouble not on the list?

The ECB decided to suspend its euro reference rate for the Russian rouble \"until further notice\". Its page says the last EUR/RUB rate was published on 1 March 2022, and it does not state the date the suspension took effect. For background on how the rates are defined, see [ECB euro reference rates explained](/guides/ecb-reference-rates-explained/).

## How are the ECB rates quoted and when are they set?

Each ECB euro reference rate is units of a currency per one euro, and the rate is set around 14:10 CET on TARGET business days. The ECB usually updates the rates at around 16:00 CET on working days, and it does not update them on TARGET closing days. The ECB says the rates are \"published for information purposes only\", and it strongly discourages using them for transactions.

## Which payments use a currency outside the site's dataset?

The ECB feed names no companies or sectors, so this section names none. A payment, invoice or loan in RON, ISK, ILS, MYR or PHP has no rate in the site's dataset, so the ECB feed is the reference to check for that code. Which rate a contract uses depends on the contract and the bank's own terms, not on the ECB reference rate alone.

## How many days does the 90-day feed cover?

The newest entry in the feed is dated 2026-12-14 and the oldest is dated 2026-09-16, a span of about three months. Each date block repeats the same 29 codes, so a code that appears in the newest block also appears in the older ones. The ECB does not update rates on TARGET closing days, so those dates have no new entry.

## How to check this yourself

1. Open the [ECB 90-day XML feed](https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml) and count the currency codes in one date block. Expect 29.
2. Compare that list with the 24 codes above and confirm the five extra codes are RON, ISK, ILS, MYR and PHP.
3. Read the PHP figure for 2026-12-14 (68.947 per euro) and multiply your euro amount by it. For 1,000 euro, the result is 68,947 PHP.
4. Repeat the multiplication with your own amount and an ECB date in the [historical converter](/tools/historical-converter/).

The official list is on the [ECB euro reference rates page](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html), which you can compare with the feed.
