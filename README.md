# Stock Sensitivity Analysis

**Live demo:** https://moretoexplore1234.github.io/stock-sensitivity-analysis/

Type in a stock, drag simple slider bars, and watch earnings move — in real time.

What happens to Bank of America's earnings if the Fed raises rates 0.25%? What happens to Nvidia if a competitor takes 15% share and chip prices fall? This free, single-file web app flows macro and business scenarios through a company's filed financials to revenue, net earnings, EPS, an estimated fair value, and a Graham-style "good purchase price" (fair value minus a margin of safety).

## Features

- **Any ticker** — pulls filed financials from the free SEC EDGAR API and quotes from Stooq (no API key needed), with a clearly labelled embedded baseline if a live fetch fails. Optional free API keys (Financial Modeling Prep / Alpha Vantage / FRED) can be entered in the app; they stay in your browser tab.
- **Sector templates** — banks (Fed rate, net interest margin, credit losses, loan growth, markets revenue), AI chips/semiconductors (demand, chip prices, competition/share loss, data-center capex, export controls), and a general template for everything else. Auto-picked by industry, with manual override.
- **Simple controls** — big drag bars and multiple-choice steps. Earnings and EPS update live as you drag.
- **Every bar explains itself** — why dragging up or down raises or lowers earnings, the real-world scenario that moves it, and the follow-through effects that can flip the sign.
- **Describe your own scenario** — type it or speak it ("Fed cuts twice, recession hits, unemployment jumps") and the app translates your words into driver settings, shows you how it read the scenario, and flows it through to EPS and buy price. Save named scenarios and compare them.
- **Current fed funds rate anchor** — fetched live from FRED / the New York Fed, so rate scenarios read as a change from where rates actually are today.
- **Moat & quality scorecard** — an eight-pillar checklist in the spirit of Benjamin Graham, Warren Buffett, and Philip Fisher: moat, pricing power, ROIC, balance-sheet strength, earnings quality, capital allocation, growth runway, and margin of safety.
- **Bear / base / bull weighting** — probability-weight your scenarios into an expected value.

Bank of America and Nvidia are built in as worked examples, anchored to their latest 10-Q filings (including Bank of America's own disclosed rate sensitivity).

## Run it

It's one self-contained HTML file. Open `index.html` in any browser, or visit the live demo above. No build step, no server, no sign-up.

## Support

If this is useful to you, you can support it here: https://buymeacoffee.com/carlmeiselman

## Disclaimer

For education and research only — not financial advice. Scenario outputs are estimates built on simplified models and public filings; always check the underlying filings before making investment decisions.
