# Fossile energikilder

Produksjon av fossile produkter per år i årene 1990-2025. Energimengde i PWh, der 1PWh = 1000 TWh. Hentet fra ssb tabell 11561 (lenke: https://www.ssb.no/statbank/table/11561)

```js
{
  const table = await FileAttachment("data/fossilproduksjon.parquet").parquet();
  const data = table.toArray();

  const energikilder = [...new Set(data.map((d) => d.fossilprodukt))];

  const colorRange = [
    "#959595",
    "#7d2c2c",
    "#ef880b"
  ];


  display(
    Plot.plot({
      width: 850,
      height: 450,
      marginLeft: 60,
      marginRight: 60,
      x: {
        label: "År",
        tickFormat: "d"
      },
      y: {
        label: "PWh",
        grid: true
      },
      color: {
        domain: energikilder,
        range: colorRange,
        legend: true
      },
      marks: [
        Plot.axisY({
          anchor: "left",
          label: "PWh"
        }),
        Plot.areaY(data, {
          x: (d) => Number(d.År), // Sikrer at int64 BigInt konverteres til vanlig tall
          y: "PWh",
          fill: "fossilprodukt",
          order: energikilder,
          tip: true
        }),
        Plot.ruleY([0])
      ]
    })
  );
}
```

## Energiforbruk til olje og gassproduksjon

Energi brukt til å produsere olje og gass etter energikilde per år i årene 1990-2025.

```js
{
  const table = await FileAttachment("data/energi_til_energiproduksjon.parquet").parquet();
  const data = table.toArray();

  const energikilder = [...new Set(data.map((d) => d.energikilde))];

  const colorRange = [
    "#ef880b",
    "#959595",
    "#0D00FF"
  ];


  display(
    Plot.plot({
      width: 850,
      height: 450,
      marginLeft: 60,
      marginRight: 60,
      x: {
        label: "År",
        tickFormat: "d"
      },
      y: {
        label: "TWh",
        grid: true
      },
      color: {
        domain: energikilder,
        range: colorRange,
        legend: true
      },
      marks: [
        Plot.axisY({
          anchor: "left",
          label: "TWh"
        }),
        Plot.areaY(data, {
          x: (d) => Number(d.År), // Sikrer at int64 BigInt konverteres til vanlig tall
          y: "TWh",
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