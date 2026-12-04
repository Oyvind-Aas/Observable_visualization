# Energiforbruk i husstander

Totalt energiforbruk til boliger og fritidsboliger per år i årene 1990-2025. Hentet fra ssb tabell 13929 (lenke: https://www.ssb.no/statbank/table/13929)

```js
{
const table = await FileAttachment("data/energi_husholdninger.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.energipost))];

const colorRange2 = [
    "#9277f3",
    "#4a8043",
    "#959595",
    "#aa4d4d",
    "#ef880b",
    "#3904f8",
    "#b13232"
];

// 3. Tegn stackplot
display(
  Plot.plot({
    width: 850,
    height: 450,
    marginLeft: 60,
    x: {
      label: "År",
      type: "utc", // Sikrer at datoer håndteres uten tidssone-forskyvning
      ticks: d3.utcYear.every(5), // Viser kun hvert 5. år (1995, 2000, 2005, 2010, 2015, 2020, 2025)
      tickFormat: "%Y" // Formaterer datoen som kun 4-sifret årstall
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