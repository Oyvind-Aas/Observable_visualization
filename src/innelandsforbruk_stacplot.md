---
title: Energiforbruk etter energikilde
---

# Energiforbruk etter energikilde (1990–2025)

```js
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/innenlands_energiforbruk.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energikilde))];

const colorRange = [
  "#0D00FF",
  "#787878",
  "#b13232",
  "#3A6B2C",
  "#e131db"
];
```

```js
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
        x: "år",
        y: "twh",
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
display(Inputs.table(data));
```
