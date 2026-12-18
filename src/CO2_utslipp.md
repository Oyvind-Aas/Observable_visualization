---
title: Klimagassutslipp Norge
---

# Klimagassutslipp etter energikilde (1990–2025)

Totalt innenlands energiforbruk i Norge etter energikilde. Målt i tonn CO2 ekvivalenter (CO2 eq.). Tall fra ssb tabell 13931 (lenke: https://www.ssb.no/statbank/table/13931). Denne tabellen brukes på alle figurer på denne siden.

```js

// 1. Last inn Parquet-filen
const table = await FileAttachment("data/totalutslipp_energikilde.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energikilde))];

const colorRange = [
  "#6E2525" ,
  "#787878",
  '#0D00FF',
  "#A6A1FF",
  "#378D1F",
  "#FEFE22",
  "#FF0000",
  "#FFAE00"
];

// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: null,
      tickFormat: "d" // Viser 1990, 2000 osv. uten komma
    },
    y: {
      label: "Tonn CO2 eq.",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "tonn",
        fill: "energikilde",
        order: energikilder,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);

```

## Datatabell

```js
// Gjør om fra langt format tilbake til bredt format (én rad per år)
const wideData = d3.rollups(
  data,
  (rader) => Object.fromEntries(rader.map((r) => [r.energikilde, r.tonn])),
  (d) => d.År
).map(([År, rad]) => ({ År, ...rad }));

// Vis tabellen med pen formatering av tall og årstall
display(
  Inputs.table(wideData, {
    format: {
      år: (d) => String(d),
      ...Object.fromEntries(
        energikilder.map((kilde) => [kilde, (v) => v?.toFixed(1)])
      )
    }
  })
);

```

## Klimagassutslipp etter klimagass

Totale norske utslipp av klimagasser etter klimagass, målt i CO2 ekvivalenter (CO2 eq.). 

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/totalutslipp_klimagass.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energikilde))];

const colorRange = [
  "#6E2525" ,
  "#FF0000",
  "#787878",
  '#0D00FF',
  "#A6A1FF",
  "#378D1F"
];
// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: null,
      tickFormat: "d" // Viser 1990, 2000 osv. uten komma
    },
    y: {
      label: "Tonn CO2 eq.",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "tonn",
        fill: "energikilde",
        order: energikilder,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```

# Industri 

Klimagassutslipp fra industrisektoren etter klimagass i årene 1990-2025.

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/industri_klimagass.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energikilde))];

const colorRange = [
  "#6E2525" ,
  "#FF0000",
  "#787878",
  '#0D00FF',
  "#A6A1FF",
  "#378D1F"
];
// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: null,
      tickFormat: "d" // Viser 1990, 2000 osv. uten komma
    },
    y: {
      label: "Tonn CO2 eq.",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "tonn",
        fill: "energikilde",
        order: energikilder,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```