# Manufacturing Yield Calculator

Built by [Hassan Iftikhar](https://hassaniftikhar1.github.io/).

Compare two manufacturing routes for the same finished-part requirement. See how process yield and scrap handling change purchased stock, internal reuse, and off-site recycling.

## Run locally

Download [`index.html`](index.html) and open it in a browser. The app has no dependencies and calculates everything locally. Edit either route to update the batch mass balance, then use **Export comparison** to save both scenarios as CSV.

## Worked example

For 1,000 parts at 1.2 kg each, the sample compares CNC machining at 52% yield with near-net forging at 84% yield. With the sample scrap assumptions, forging requires 947.7 kg less purchased stock per batch, a 41.1% reduction.

## Calculation basis

Gross input equals finished batch mass divided by yield. Gross input minus finished mass produces scrap. The reuse and off-site recycling rates are shares of generated scrap. Purchased stock equals gross input minus internally reused scrap, assuming steady-state production and kilogram-for-kilogram displacement. Compare routes that meet the same part requirements.

Related tool: [BOM Check](https://github.com/hassaniftikhar1/bom-check).
