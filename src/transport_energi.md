---
title: Energiforbruk til innelands transport etter energikilde
---

# Energiforbruk til transport etter energikilde (1990–2025)

```js
// 1. Last inn Parquet-filen
{
const table = await FileAttachment("data/transport_energiforbruk.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energikilde))];

const colorRange = [
  "#787878",
  "#3A6B2C",
  "#0D00FF",
  "#b13232"
];

// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: 'År',
      tickFormat: "d" // Viser 1990, 2000 osv. uten komma
    },
    y: {
      label: "TWh",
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
        y: "twh",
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

## Datatabell

```js
{
const table = await FileAttachment("data/transport_energiforbruk.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energikilde))];

// Gjør om fra langt format tilbake til bredt format (én rad per år)
const wideData = d3.rollups(
  data,
  (rader) => Object.fromEntries(rader.map((r) => [r.energikilde, r.twh])),
  (d) => d.År
).map(([År, rad]) => ({ År, ...rad }));

// Vis tabellen med pen formatering av tall og årstall
display(
  Inputs.table(wideData, {
    format: {
      År: (d) => String(d),
      ...Object.fromEntries(
        energikilder.map((kilde) => [kilde, (v) => v?.toFixed(1)])
      )
    }
  })
);
}
```

## Total energiforbruk etter transporttype per år (1990-2025)

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/transporttyper_energiforbruk.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energikilde))];

const colorRange2 = [
  "#787878",
  "#0D00FF",
  "#91b7ff",
  "#4a8043"
];

// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: 'År',
      tickFormat: "d" // Viser 1990, 2000 osv. uten komma
    },
    y: {
      label: "TWh",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange2, 
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "twh",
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

# Personbiler

Energiforbruk til personbiler og fritidsbåter etter drivstofftype i årene 1990-2025

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/energiforbruk_personbiler.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energipost))];

const colorRange2 = [
  "#787878",
  "#7b2727",
  "#000000",
  "#4a8043",
  "#3904f8"
];

// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: 'År',
      tickFormat: "d" // Viser 1990, 2000 osv. uten komma
    },
    y: {
      label: "TWh",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange2, 
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "twh",
        fill: "energipost",
        order: energikilder,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```

Antall registrerte personbiler etter motortype.

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/registrerte_personbiler.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.drivstofftype))];

const colorRange2 = [
  "#787878",
  "#7b2727",
  "#f4c20d",
  "#3904f8",
  "#ff0000"
];

// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: 'År',
      tickFormat: "d" // Viser 1990, 2000 osv. uten komma
    },
    y: {
      label: "Antall (mill.)",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange2, 
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "antall",
        fill: "drivstofftype",
        order: energikilder,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```