---
title: "FBAR Exchange Rate 2026: Which Treasury Rate to Use"
description: "FBAR exchange rate for 2026: use the Treasury rate for 31 December, not a yearly average. See how to convert balances, with a worked euro example and dates."
question: "What exchange rate do you use for the FBAR for 2026?"
answer: "For a 2026 FBAR, convert each foreign account's maximum 2026 value into U.S. dollars using the U.S. Treasury rate for 31 December 2026, under FinCEN's instructions. A yearly average is not the stated rate. As of 30 December 2026, the latest quarterly Treasury rates are dated 30 September 2026, so wait for the year-end figure."
shelf: "Method"
datePublished: 2026-12-30
updated: 2026-12-30
data_asof: "US Treasury reporting rates to 30 September 2026; ECB euro reference rates to 29 December 2026; IRS and FinCEN pages opened 2026-12-30"
sources:
  - name: "FinCEN — Reporting maximum account value"
    url: "https://www.fincen.gov/reporting-maximum-account-value"
  - name: "IRS — Report of Foreign Bank and Financial Accounts (FBAR)"
    url: "https://www.irs.gov/businesses/small-businesses-self-employed/report-of-foreign-bank-and-financial-accounts-fbar"
  - name: "IRS — Comparison of Form 8938 and FBAR requirements"
    url: "https://www.irs.gov/businesses/comparison-of-form-8938-and-fbar-requirements"
  - name: "IRS — Yearly average currency exchange rates"
    url: "https://www.irs.gov/individuals/international-taxpayers/yearly-average-currency-exchange-rates"
  - name: "U.S. Treasury Fiscal Data — Treasury Reporting Rates of Exchange"
    url: "https://fiscaldata.treasury.gov/datasets/treasury-reporting-rates-exchange/treasury-reporting-rates-of-exchange"
  - name: "U.S. Treasury Fiscal Data — Rates of exchange records, December 2025 to September 2026"
    url: "https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/od/rates_of_exchange?filter=country_currency_desc:in:(Euro%20Zone-Euro,Japan-Yen,United%20Kingdom-Pound,Canada-Dollar,Korea-Won,Switzerland-Franc),record_date:gte:2025-12-31&sort=country_currency_desc,record_date&page%5Bsize%5D=100"
  - name: "European Central Bank — Euro reference rates, last 90 days"
    url: "https://www.ecb.europa.eu/stats/eurofxref/eurofxref-hist-90d.xml"
  - name: "FX & Commodity Almanac — EUR/USD"
    url: "https://forexcommoditynews.online/fx/eur-usd/"
  - name: "FX & Commodity Almanac — Historical converter"
    url: "https://forexcommoditynews.online/tools/historical-converter/"
faq:
  - q: "When is the FBAR for calendar year 2026 due?"
    a: "The IRS says the FBAR is due April 15 following the year reported, which means April 15, 2027, with an automatic extension to October 15, 2027."
  - q: "What if the Treasury has no rate for my currency?"
    a: "FinCEN says to use another verifiable exchange rate and to state the source of that rate."
  - q: "Do you round FBAR account values?"
    a: "Yes. FinCEN says to round each U.S. dollar maximum value up to the next whole dollar, so $15,265.25 is recorded as $15,266."
  - q: "What do you enter if an account's value is negative?"
    a: "FinCEN says to enter zero as the maximum account value if the calculation gives a negative result."
related: ["which-exchange-rate-to-use-for-past-transactions", "average-euro-dollar-exchange-rate", "ecb-reference-rates-explained", "how-to-read-a-currency-quote"]
pages: []
status: "published"
---

## Key numbers at a glance

The euro bought fewer dollars on 29 December 2026 than at the end of 2025, so the same euro balance now converts to less. You can compare dates in the [historical converter](/tools/historical-converter/), which uses European Central Bank (ECB) rates rather than Treasury rates.

- FBAR filing threshold: foreign accounts totaling more than $10,000 at any time in the calendar year (IRS page reviewed 30 July 2026).
- Treasury euro rate for 31 December 2025: 0.851 euros per dollar (Treasury Fiscal Data).
- Latest quarterly Treasury euro rate, 30 September 2026: 0.881 (Treasury Fiscal Data).
- ECB rate on 29 December 2026: 1.0662 dollars per euro, against a 2025 close of 1.1750 (ECB data).
- IRS yearly average for the euro in 2025: 0.886 euros per dollar (IRS page dated 15 December 2026).

<figure class="nw-chart"><img src="/images/guides/fbar-exchange-rate-which-to-use.svg" width="720" height="420" alt="Treasury euro rate at recent quarter ends" loading="lazy" decoding="async" style="width:100%;max-width:720px;height:auto"><figcaption>Source: U.S. Treasury Fiscal Data, Treasury Reporting Rates of Exchange, 30 September 2026</figcaption></figure>

## Which exchange rate does the FBAR require?

The FBAR requires the Treasury rate for the last day of the calendar year. For 2026 accounts, that day is 31 December 2026.

The FBAR is the Report of Foreign Bank and Financial Accounts, filed as FinCEN Form 114. FinCEN is the Financial Crimes Enforcement Network, a bureau of the U.S. Treasury.

[FinCEN's instructions](https://www.fincen.gov/reporting-maximum-account-value) work in two steps. First, find each account's maximum value during the year in its own currency. Second, convert that figure at the year-end rate, even if the peak came months earlier.

FinCEN's text calls it the Treasury's Financial Management Service rate. The current Treasury dataset is named the [Treasury Reporting Rates of Exchange](https://fiscaldata.treasury.gov/datasets/treasury-reporting-rates-exchange/treasury-reporting-rates-of-exchange), a quarterly list of rates that U.S. government agencies use to report foreign currency in dollars.

## What are the latest Treasury rates?

The latest quarterly rates are dated 30 September 2026. They are not the rates for a 2026 FBAR, which needs the 31 December 2026 figures.

| Per 1 U.S. dollar | 31 Dec 2025 | 30 Sep 2026 |
|---|---|---|
| Euro | 0.851 | 0.881 |
| British pound | 0.743 | 0.752 |
| Japanese yen | 156.61 | 157.09 |
| Swiss franc | 0.792 | 0.835 |
| Canadian dollar | 1.369 | 1.418 |
| Korean won | 1,443.75 | 1,355.01 |

The figures come from [Treasury Fiscal Data records](https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/od/rates_of_exchange?filter=country_currency_desc:in:(Euro%20Zone-Euro,Japan-Yen,United%20Kingdom-Pound,Canada-Dollar,Korea-Won,Switzerland-Franc),record_date:gte:2025-12-31&sort=country_currency_desc,record_date&page%5Bsize%5D=100). A higher number means each unit of foreign currency converts to fewer dollars.

The euro rate moved at each quarter end:

| Treasury rate date | Euros per dollar |
|---|---|
| 31 Dec 2025 | 0.851 |
| 31 Mar 2026 | 0.87 |
| 30 Jun 2026 | 0.877 |
| 30 Sep 2026 | 0.881 |

The dataset page showed a last update of 15 December 2026 and listed the next one as expected on 11 January 2027. Treasury also issues amendments when a rate moves 10% or more from the published figure.

The won shows this: an amendment effective 31 August 2026 set 1,367.46, compared with 1,550.88 for 30 June. Check the effective date of any row before using it.

<figure class="nw-chart"><img src="/images/guides/fbar-exchange-rate-which-to-use-2.svg" width="720" height="420" alt="Dollar value of 50,000 euros under four rates" loading="lazy" decoding="async" style="width:100%;max-width:720px;height:auto"><figcaption>Source: U.S. Treasury, IRS and ECB rates; conversions computed from them, 29 December 2026</figcaption></figure>

## How do you convert an account balance?

Divide the foreign-currency maximum by the Treasury rate, then round up to the next whole dollar. Treasury's euro figure of 0.851 is in euros per dollar, which matches the ECB's 2025 close of 1.1750 dollars per euro turned upside down.

Take an account whose highest balance was €50,000. The table shows how the result changes with the rate, but only a 31 December 2026 Treasury rate fits a 2026 filing.

| Rate applied to €50,000 | U.S. dollars |
|---|---|
| Treasury, 31 Dec 2025 | 58,755 |
| Treasury, 30 Sep 2026 | 56,754 |
| IRS 2025 yearly average | 56,433 |
| ECB, 29 Dec 2026 | 53,310 |

The two Treasury results are rounded up as FinCEN describes. The average and ECB results are comparisons only.

The threshold moves with the rate too. At the 31 December 2025 Treasury rate, $10,000 equaled €8,510. At the ECB rate of 29 December 2026, it equals about €9,379, which is not the official 2026 test figure.

## Can you use a yearly average or a bank rate instead?

Not while a Treasury year-end rate is available, under FinCEN's instructions. Yearly averages and spot rates belong to the IRS guidance on income tax amounts.

The [IRS yearly average page](https://www.irs.gov/individuals/international-taxpayers/yearly-average-currency-exchange-rates) says to generally use the spot rate when you receive, pay or accrue an item. It also says the IRS has no official rate and accepts a posted rate used consistently.

That flexibility concerns income and expenses, not the FBAR balance conversion. Our guides cover [rates for past transactions](/guides/which-exchange-rate-to-use-for-past-transactions/) and the [average euro to dollar rate](/guides/average-euro-dollar-exchange-rate/).

<figure class="nw-chart"><img src="/images/guides/fbar-exchange-rate-which-to-use-3.svg" width="720" height="420" alt="Year-end filing thresholds: FBAR and Form 8938" loading="lazy" decoding="async" style="width:100%;max-width:720px;height:auto"><figcaption>Source: IRS, FBAR page and Form 8938 comparison, 30 December 2026</figcaption></figure>

## Which account holders does this affect?

It affects U.S. persons with foreign accounts whose combined value passed $10,000 at any time in the year. The [IRS](https://www.irs.gov/businesses/small-businesses-self-employed/report-of-foreign-bank-and-financial-accounts-fbar) includes citizens, residents and various entities.

- A financial interest in a foreign account can create the duty to report.
- Signature or other authority over a foreign account can also create it.
- The $10,000 test applies to the accounts in aggregate, not to each one.
- Each account's maximum value is then determined separately.

FinCEN says periodic account statements may be used to find the maximum if they fairly reflect it. For an account already in U.S. dollars, the maximum is simply its largest dollar value in the year.

## Does Form 8938 use the same rate?

Form 8938 also converts at a year-end rate, but its filing thresholds are much higher. Form 8938 is the IRS statement of foreign financial assets that is attached to a tax return.

The [IRS comparison page](https://www.irs.gov/businesses/comparison-of-form-8938-and-fbar-requirements) says to use the end of the taxable year rate for Form 8938 and the end of the calendar year rate for the FBAR. For individuals, Form 8938 applies when assets exceed either figure in a row below.

| Filer, U.S. dollars | Year end | Any time |
|---|---|---|
| In U.S., single or separate | 50,000 | 75,000 |
| In U.S., joint | 100,000 | 150,000 |
| Abroad, single or separate | 200,000 | 300,000 |
| Abroad, joint | 400,000 | 600,000 |

The FBAR threshold is $10,000 for comparison. The two forms have separate rules, so check each one.

## How to check this yourself

Gather your statements first, then apply the official year-end rate.

1. Find each account's highest 2026 balance in its own currency.
2. Open the [Treasury rate dataset](https://fiscaldata.treasury.gov/datasets/treasury-reporting-rates-exchange/treasury-reporting-rates-of-exchange) and look for your currency dated 31 December 2026.
3. Divide each balance by that rate and round up to a whole dollar.
4. Add the accounts together and compare the total with $10,000.
5. For a preview, open the [historical converter](/tools/historical-converter/), enter your balance, choose your currency and USD, and pick a date.

The converter covers dates from 4 January 2016 to 29 December 2026 and uses ECB reference rates. Its result is a cross-check, not the Treasury figure to put on the form.

Confirm the filing rate in the Treasury dataset and the current instructions on the FinCEN and IRS pages before you file.
