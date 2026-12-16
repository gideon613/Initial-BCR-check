# Initial BCR check

A quick screening tool that gives an indicative benefit-cost ratio (BCR) for a transport scheme from a few simple inputs, and shows what HM Treasury's 2026 cut in the discount rate, from 3.5% to 3.0%, does to it.

It is a concept prototype for a client-facing web tool. It is a screening check, not a TAG appraisal.

## Using it

Open `index.html` in a browser. It is one self-contained file with no build step and no server. To host it, turn on GitHub Pages for this repository and serve from the root of `main`.

Pick one of the three illustrative examples, or enter your own scheme:

- **Costs:** capital cost (2023 prices, before optimism bias), years to opening, and annual operating and maintenance cost.
- **Benefits from journeys:** person journeys a day, minutes saved per journey, the journey purpose split (business, commuting, other), and other benefits (reliability, safety and emissions) as a percentage of time savings.
- **Benefits in £m:** an alternative for users who already have an annual benefit figure.

Results:

- the BCR at 3.0% and at 3.5%, and the change between them;
- how far benefits could fall, or capital cost rise, before the BCR drops below 1;
- the year discounted net benefits turn positive;
- a tornado chart of the inputs that move the answer;
- a table of present values.

Inputs are remembered in the browser. A Copy summary button gives a one-paragraph result to paste into an email.

## Method

- **Price base:** all money is in 2023 prices, the TAG Data Book base year, and discounted to 2023, as TAG reports.
- **Costs:** capital cost plus the optimism bias uplift, spread evenly over the construction years from 2026. Operating costs run for the appraisal period, which defaults to 60 years from opening (TAG unit A1.1).
- **Benefits:** person journeys a day × days a year × minutes saved × blended value of time, plus other benefits as a percentage of time savings.
- **Value of time:** a blend of TAG Data Book v2.03 (May 2026) values from table A1.3.1, in 2023 prices and values: £25.23 an hour for business travel (all-mode average), £13.04 for commuting and £5.95 for other purposes, at factor cost. These are converted to market prices at 1.19, the ratio between market price and resource cost in TAG's own tables. The default split of 10% business, 30% commuting and 60% other is illustrative. It gives £11.91 an hour. Use the split for your mode from TAG Data Book table A1.3.4, or from your model.
- **Value of time growth:** grows from 2023 at 1.5% a year by default. TAG ties this growth to real GDP per head.
- **Traffic growth:** applies for a set number of years (20 by default), then traffic stays flat.
- **Discounting:** flat rates of 3.0% (Green Book, October 2026) and 3.5% (previous rate). The Green Book's lower long-term rates are not applied.
- **Value for money band:** follows DfT's BCR categories, shown for reference only. DfT announced in November 2026 that it is moving away from them.
- **Not included:** residual value, revenues, the indirect tax correction to costs, and wider economic impacts.

## Sources

- HM Treasury, *The Green Book* (February 2026).
- HM Treasury, *Green Book Discount Rate Review 2026: HM Treasury response* (October 2026).
- DfT, *TAG forthcoming changes*: value for money framework and discount rate (November 2026).
- DfT, *Value for Money Framework*.
- DfT, TAG units A1.1 (cost-benefit analysis), A1.2 (scheme costs) and A1.3 (user and provider impacts, May 2026).
- DfT, TAG Data Book v2.03 (May 2026), tables A1.3.1 and A1.3.4.

## Status

Concept prototype by Gideon Morrison-Wood. The examples are illustrative, not real schemes. It is not an Arcadis product.
