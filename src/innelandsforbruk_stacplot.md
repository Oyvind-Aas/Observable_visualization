---
title: Energiforbruk etter energikilde
---

# Energiforbruk etter energikilde (1990–2025)

Totalt innenlands energiforbruk i Norge etter energikilde.

```js
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/innenlands_energiforbruk.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energikilde))];

const colorRange = [
  "#0D00FF",
  "#787878",
  "#7d2c2c",
  "#ef880b",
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
// Gjør om fra langt format tilbake til bredt format (én rad per år)
const wideData = d3.rollups(
  data,
  (rader) => Object.fromEntries(rader.map((r) => [r.energikilde, r.twh])),
  (d) => d.år
).map(([år, rad]) => ({ år, ...rad }));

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

# Elektrisk energiforbruk og netto eksport

Total produksjon, forbruk og netto import/eksport av elektrisk energi i Norge per år i årene 1990-2025.

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/elektrisitet_forbruk_netto_eksport.parquet").parquet();
const data = table.toArray().map((d) => ({
  År: Number(d.År),
  energipost: String(d.energipost),
  twh: Number(d.twh)
}));

// Eksakt rekkefølge slik som i Matplotlib stackplot:
// 1. Grå base -> 2. Rød (negativ, trekkes fra toppen av grå) -> 3. Grønn (positiv, legges på toppen)
const energikilder = ["Innenlandsforbruk", "Netto import", "Netto eksport"];

const colorRange = [
  "#9b9b9d", // Innenlandsforbruk (grå)
  "#b13232", // Netto import (rød - negativ)
  "#3A6B2C"  // Netto eksport (grønn - positiv)
];

// Sorter etter år og beregn kumulative y1 og y2
const years = [...new Set(data.map((d) => d.År))].sort((a, b) => a - b);

const stackedData = [];
for (const år of years) {
  let cumulative = 0;
  for (const post of energikilder) {
    const row = data.find((r) => r.År === år && r.energipost === post);
    const val = row ? row.twh : 0;
    const y1 = cumulative;
    const y2 = cumulative + val;
    cumulative = y2;
    stackedData.push({ År: år, energipost: post, twh: val, y1, y2 });
  }
}

display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: "År",
      tickFormat: "d"
    },
    y: {
      label: "Energiforbruk (TWh)",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange,
      legend: true
    },
    marks: [
      Plot.areaY(stackedData, {
        x: "År",
        y1: "y1",
        y2: "y2",
        z: "energipost",
        fill: "energipost",
        fillOpacity: 0.7,
        tip: {
          channels: { TWh: "twh" },
          format: { y1: false, y2: false }
        }
      }),
      Plot.ruleY([0])
    ]
  })
);


}
```

## Hovedforbrukere elektrisitet

Hovedforbrukere av elektrisk energi i årene 1990-2025 i Norge. Oljeproduksjon innebærer Oljeproduksjon er elektrisitet til bruk for å utvinne olje og gass. Husholdninger og tjenester inkluderer energibruk i jordbruk, skogbruk, fiske, privat og offentlig tjenesteyting (inkludert forsvar) samt energibruk i private husholdninger unntatt til transport. Svinn innebærer svinn av energi ved energikilde, transformasjon og statistiske avvik i dataene.

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/elektrisitet_hovedforbrukere.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.forbruker))];

const colorRange = [
  "#3A6B2C",
  "#787878",
  "#2706bb",
  "#a5932d",
  "#b13232"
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
        fill: "forbruker",
        order: energikilder,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```

# Oljeforbruk

Innenlands forbruk av olje og oljeprodukter per år i årene 1990-2025.

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/olje_hovedforbrukere.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.forbruker))];

const colorRange = [
  "#3c00ff",
  "#9d9797",
  "#6d2222",
  "#a5932d",
  "#3A6B2C",
  "#b13232"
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
        fill: "forbruker",
        order: energikilder,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```

# Naturgassforbruk

Innelands forbruk av naturgass i årene 1990-2025.

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/naturgass_hovedforbrukere.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.forbruker))];

const colorRange = [
  "#a5932d",
  "#6d2222",
  "#9a6033",
  "#9d9797",
  "#3c00ff",
  "#3A6B2C",
  "#b13232"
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
        fill: "forbruker",
        order: energikilder,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```