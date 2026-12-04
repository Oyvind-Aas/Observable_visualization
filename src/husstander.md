# Energiforbruk i husstander

Totalt energiforbruk til boliger og fritidsboliger per år i årene 1990-2025. Hentet fra ssb tabell 13929 (lenke: https://www.ssb.no/statbank/table/13929)

```js
{
  const table = await FileAttachment("data/energi_husholdninger.parquet").parquet();
  const data = table.toArray();

  const num_households = await FileAttachment("data/antall_husholdninger.parquet").parquet();
  const household_data = num_households.toArray();

  const scale_data = await FileAttachment("data/scale_data.parquet").parquet();
  const scale = scale_data.toArray()[0]; // <-- Hent første rad fra Parquet-tabellen!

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

  // Konverter til Number() i tilfelle Parquet lagret tallene som int64 (BigInt)
  const raw_max_households = Number(scale.max_households);
  // Hvis tallet er f.eks. 2500000 i stedet for 2.5, del på 1e6
  const max_households = raw_max_households > 1000 ? raw_max_households / 1e6 : raw_max_households;
  const max_energy = Number(scale.max_energi);
  const scaleFactor = max_energy / max_households;

  const rightScale = d3.scaleLinear()
    .domain([0, max_households])
    .range([0, max_energy]);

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
        range: colorRange2,
        legend: true
      },
      marks: [
        Plot.axisY({
          anchor: "left",
          label: "TWh"
        }),
        Plot.areaY(data, {
          x: (d) => Number(d.År), // Sikrer at int64 BigInt konverteres til vanlig tall
          y: "twh",
          fill: "energipost",
          order: energikilder,
          tip: true
        }),
        Plot.ruleY([0]),

        // Stiplet linje for antall husholdninger
        Plot.lineY(household_data, {
          x: (d) => Number(d.År),
          y: (d) => {
            const val = Number(d.Antall_husholdninger);
            // Konverterer til millioner hvis verdiene er i hele antall (f.eks. 2500000)
            const inMillions = val > 1000 ? val / 1e6 : val;
            return inMillions * scaleFactor;
          },
          stroke: "lightgrey",
          strokeWidth: 2.5,
          strokeDasharray: "6,4"
        }),

        // Høyre Y-akse
        Plot.axisY(rightScale.ticks(), {
          anchor: "right",
          y: (d) => rightScale(d),
          tickFormat: (d) => d.toFixed(1),
          label: "Husholdninger (mill.)"
        })
      ]
    })
  );
}
```

## Elektrisitetsforbruk per bolig

Gjennomsnittlig elektrisk energiforbruk per bolig per år etter boligtype. Hentet fra ssb tabell 10573 (lenke: https://www.ssb.no/statbank/table/10573).

```js
{
  // 1. Last inn Parquet-filen
  const table = await FileAttachment("data/energiforbruk_per_bolig.parquet").parquet();
  const data = table.toArray();

  const boligtype = [...new Set(data.map((d) => d.bygningstype))];

  // 3. Definer farger og rekkefølge slik som i Matplotlib-koden
  const seriesConfig = [
    { label: "Alle bygningstyper", color: "orange", dash: null },
    { label: "Våningshus", color: "lightblue", dash: null },
    { label: "Enebolig", color: "forestgreen", dash: null },
    { label: "Rekkehus og andre kjedehus", color: "red", dash: null },
    { label: "Leilighet", color: "yellow", dash: null }
  ];

  // 4. Tegn linjediagram med sirkelmarkører (marker='o')
  display(
    Plot.plot({
      width: 850,
      height: 500,
      marginLeft: 60,
      title: "Elektrisitetsforbruk i ulike bygningstyper (1996-2022)",
      x: {
        label: "År",
        tickFormat: "d", // Viser årstall uten tusenskilletegn (f.eks. 2000)
        grid: true
      },
      y: {
        label: "MWh",
        grid: true
      },
      color: {
        domain: seriesConfig.map((s) => s.label),
        range: seriesConfig.map((s) => s.color),
        legend: true
      },
      marks: [
        // Linjer med heltrukket stil for total og stiplet ('--') for underkategorier
        Plot.lineY(data, {
          x: "År",
          y: "MWh",
          stroke: "bygningstype",
          strokeWidth: 2,
          strokeDasharray: (d) =>
            d.bygningstype === "Alle bygningstyper" ? null : "6,4"
        }),

        // Sirkelmarkører på hvert datapunkt (marker='o') + interaktiv tooltip
        Plot.dot(data, {
          x: "År",
          y: "MWh",
          fill: "bygningstype",
          r: 3.5,
          tip: true
        }),

        Plot.ruleY([0])
      ]
    })
  );
}
```

Spesifikk energiforbruk (kWh/ m${tex`^2`} ) per bolig etter boligtype.

```js
{
  // 1. Last inn Parquet-filen
  const table = await FileAttachment("data/energiforbruk_per_kvm_bolig.parquet").parquet();
  const data = table.toArray();

  const boligtype = [...new Set(data.map((d) => d.bygningstype))];

  // 3. Definer farger og rekkefølge slik som i Matplotlib-koden
  const seriesConfig = [
    { label: "Alle bygningstyper", color: "orange", dash: null },
    { label: "Våningshus", color: "lightblue", dash: null },
    { label: "Enebolig", color: "forestgreen", dash: null },
    { label: "Rekkehus og andre kjedehus", color: "red", dash: null },
    { label: "Leilighet", color: "yellow", dash: null }
  ];

  // 4. Tegn linjediagram med sirkelmarkører (marker='o')
  display(
    Plot.plot({
      width: 850,
      height: 500,
      marginLeft: 60,
      title: "Elektrisitetsforbruk i ulike bygningstyper (1996-2022)",
      x: {
        label: "År",
        tickFormat: "d", // Viser årstall uten tusenskilletegn (f.eks. 2000)
        grid: true
      },
      y: {
        label: "kWh/m²",
        grid: true
      },
      color: {
        domain: seriesConfig.map((s) => s.label),
        range: seriesConfig.map((s) => s.color),
        legend: true
      },
      marks: [
        // Linjer med heltrukket stil for total og stiplet ('--') for underkategorier
        Plot.lineY(data, {
          x: "År",
          y: "MWh",
          stroke: "bygningstype",
          strokeWidth: 2,
          strokeDasharray: (d) =>
            d.bygningstype === "Alle bygningstyper" ? null : "6,4"
        }),

        // Sirkelmarkører på hvert datapunkt (marker='o') + interaktiv tooltip
        Plot.dot(data, {
          x: "År",
          y: "MWh",
          fill: "bygningstype",
          r: 3.5,
          tip: true
        }),

        Plot.ruleY([0])
      ]
    })
  );
}
```

### Energiforbruk etter energibærer

Gjennomsnittlig energiforbruk per bolig per år etter energibærer. Hentet fra ssb tabell 10572 (lenke: https://www.ssb.no/statbank/table/10572)

```js
{
  const table = await FileAttachment("data/energiforbruk_per_energibærer.parquet").parquet();
  const data = table.toArray();

  const energikilder = [...new Set(data.map((d) => d.energibærer))];

  const colorRange2 = [
    "#3904f8",
    "#4a8043",
    "#959595",
    "#aa4d4d"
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
        label: "MWh",
        grid: true
      },
      color: {
        domain: energikilder,
        range: colorRange2,
        legend: true
      },
      marks: [
        Plot.axisY({
          anchor: "left",
          label: "MWh"
        }),
        Plot.areaY(data, {
          x: (d) => Number(d.År), // Sikrer at int64 BigInt konverteres til vanlig tall
          y: "MWh",
          fill: "energibærer",
          order: energikilder,
          tip: true
        }),
        Plot.ruleY([0])
      ]
    })
  );
}
```