# Aheadly

**Plan your future better.** A free money planner for India that shows what your savings could grow to, and whether they will last.

**Live site:** https://aheadly-rsjn.netlify.app

![Aheadly on a laptop, showing the Life tool](docs/laptop.png)

## The tools

| Tool | What it answers |
|---|---|
| **SIP** | What will a regular investment grow to? |
| **Goal** | How much do I need to invest to afford something later? |
| **Life** | Will my money last through retirement? |
| **SWP** | How long can I draw an income from my savings? |
| **Compound** | What does a one-time investment become? |

## Features

- Monthly, quarterly, half-yearly or yearly compounding
- Inflation adjustment and yearly step-ups
- Stress test: see the result if returns come in higher or lower
- Big expenses, such as a home or college, that you can drag along the Life curve
- Excel download with live formulas: change an input and the whole plan recalculates
- Designed for phones first, with light and dark mode

<img src="docs/phone.png" alt="Aheadly on a phone" width="280">

## How the maths works

- Interest compounded `m` times a year at rate `r` grows each month by `(1 + r/m)^(m/12) - 1`.
- SIP instalments are counted at the start of each period, and withdrawals at the end.
- Life runs month by month: invest, pay for big expenses, grow, then withdraw after retirement. Spending rises with inflation once a year.
- The SIP that Life suggests is found by searching for the smallest amount that lasts until the final age.

## How it is built

- One page of plain HTML, CSS and JavaScript. No framework and no build step.
- The chart is hand-drawn SVG.
- The Excel file is created in the browser, without a spreadsheet library.
- Hosted on Netlify. Sign-ups use Netlify Forms and are never stored in this repository.
- Calculator inputs stay in the visitor's browser.

Built with the help of Claude, an AI assistant.

## Run it

Open `site/index.html` in a browser. The sign-up form works only on Netlify.

## Please note

Results are estimates at a steady return. Real returns go up and down and are not guaranteed. Tax, exit load and fund charges are not included. This is not financial advice.
