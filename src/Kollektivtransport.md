# Kollektivtransport

Antall passasjerer per kollektivform per kvartal. Data er hentet fra ssb tabell 11347 (lenke: https://www.ssb.no/statbank/table/11347)

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/kollektivpassasjerer_per_reisemåte.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const transportmåte = [...new Set(data.map((d) => d.transportmåte))];

const colorRange = [
    "#6d2222",
    "#3A6B2C",
    "#ef880b",
    "#3c00ff"
];

// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: "År",
      type: "utc",
      tickFormat: "%Y"
    },
    y: {
      label: "Passasjerer (mill.)",
      grid: true
    },
    color: {
      domain: transportmåte,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "Kvartal",
        y: "passasjerer",
        fill: "transportmåte",
        order: transportmåte,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}