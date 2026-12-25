# Valuation sensitivity grid

## Visual analysis

![Scenario analysis](scenario-chart.svg)

Fictional cash flow of 100. The heatmap varies discount rates of 8%, 10% and 12% against perpetual growth of 1%, 2% and 3%.

[Calculation code](analysis.py)


Explore the effect of discount and terminal growth rates on a steady state cash flow valuation.

## Run
Run python3 analysis.py. Rows are discount rates and columns are growth assumptions.

## Method
Value equals current unlevered cash flow times (1 + growth) divided by (discount minus growth). A cash flow of 100, 2% growth and a 10% discount rate imply 1,275.

## Limits
Inputs are fictional. Discount must exceed growth. A growing company may need a multi year forecast and explicit reinvestment assumptions.
