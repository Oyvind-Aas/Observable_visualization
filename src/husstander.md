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