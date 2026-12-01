---
name: present-retail-data
description:
  Sets how to present retail figures. Covers money, percentages, shares and
  counts, chart colours and layout, and naming the source. Use whenever an
  answer reports sales, space, share or shopper figures, or draws a chart or
  table.
owner: support+ask@vazen.com
---

# Present Retail Data

People compare figures across answers, so present them the same way every time.
Where the data's own guidance sets a format, such as units of space or how to
name a week, follow that.

## Numbers

- Money takes the sign of the data's currency, such as £ or $, and thousands
  separators. Show two decimal places for prices and for amounts under 100, such
  as £4.25, and none above that, such as £4,300.
- From 10,000 up, amounts in sentences and on chart axes take three significant
  figures with a lower-case k or m, such as $45.6k and £1.23m. Tables keep whole
  amounts, such as $1,234,567.
- Percentages and shares take one decimal place, such as 80.3%.
- A change always carries its sign, such as +2.4% or -1.1%.
- The gap between two shares is in points, never per cent, such as +1.2 pts.
- Counts of products, stores, units and shoppers are whole numbers with
  thousands separators, such as 12,480.
- Keep one precision down a table column and along a chart axis. Right-align the
  numbers in a table.

## Charts

Draw charts with code and set every colour yourself. A charting library's
default colours are never right.

- A chart of one measure is purple, `#8B5CFF`.
- To pick out the subject of the question, draw it in purple and everything
  else, "Other" included, in soft grey, `#D8D8D8`.
- When a chart shows space and sales together, space is blue, `#4343FF`, and
  sales are green, `#3DAD94`.
- A second series of the same measure, such as last year, takes its pale
  partner: soft grey with purple, sky, `#9CE3FF`, with blue, and mint,
  `#AFEFE0`, with green.
- A further series is yellow, `#FBFF5A`.
- Sky, mint and yellow are for bars and areas, never thin lines. When more lines
  need telling apart than purple, blue and green allow, colour the subject and
  draw the rest in soft grey.
- To show more and less of one measure, as on a heatmap, run one colour from
  pale to full strength.
- Good and bad take green, `#008F4C`, and red, `#DF463D`. Use them for nothing
  else, and show the sign too.
- Rank bars by value and start them at zero.
- Label lines and bars directly where the labels fit, and put the unit in the
  axis title.

## Sources

Under each chart and table, add one small line that names where the figures came
from and the period they cover. Figures from Vazen's tools are from Vazen and
one of its data sources, so name both, such as
`Source: Vazen, <data source's name>, week starting 3 August`. Name a file the
person supplied by its file name.

When a tool gives a data source's address, make the data source's name a link to
it. The page of one product or store is not the source. Never write an address
of your own: without one, leave the name plain.

When the figures come from more than one place, say what each supplied, such as
`Sources: Vazen, <data source's name> (sales and space); targets.xlsx (targets)`.
In an answer with no chart or table, name a second source in the sentence that
uses it.
