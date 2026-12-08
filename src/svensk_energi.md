# Energiforbruk i Sverige

Innenlandsforbruk av energi etter energikilde i årene 1970-2024. Kilde: Energimyndigheten (lenke: https://pxexternal.energimyndigheten.se/pxweb/en/Energimyndighetens_statistikdatabas/Energimyndighetens_statistikdatabas__Officiell_energistatistik__Arlig_energibalans__Total_tillforsel_och_total_anvandning_av_energi/EN0202_1.px/table/tableViewLayout2/)

```js
{
  const table = await FileAttachment("data/sverige_data/innenlands_energiforbruk.parquet").parquet();
  const data = table.toArray();

  const energikilder = [...new Set(data.map((d) => d.energikilde))];

  const colorRange = [
    "#959595",
    "#c10af3",
    "#4a8043",
    "#3904f8",
    "#91b7ff",
    "#ef880b",
    "#7d2c2c",
    "#ece406",
    "#ff0202",
    "#7feaa8"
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