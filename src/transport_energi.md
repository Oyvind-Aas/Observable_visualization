---
title: Transport
---

# Transport

Energiforbruk til innenlands transport etter energikilde i årene (1990–2025). Tall fra ssb tabell 11561 (lenke: https://www.ssb.no/statbank/table/11561)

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

Antall registrerte personbiler 31. desember samme år etter motortype.

```js
{
const table = await FileAttachment("data/registrerte_personbiler.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.drivstofftype))];

const colorRange2 = [
  "#787878",
  "#7b2727",
  "#ef880b",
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

Andel biler etter motortype registrert 31. des. 2025.

```js
{
  const table = await FileAttachment("data/registrerte_personbiler.parquet").parquet();
  const data = table.toArray();

  const energikilder = [...new Set(data.map((d) => d.drivstofftype))];

  const lastYear = d3.max(data, (d) => d.År);
  const lastYearData = data.filter((d) => d.År === lastYear);
  const totalCars = d3.sum(lastYearData, (d) => d.antall);

  const colorRange2 = [
    "#787878",
    "#7b2727",
    "#ef880b",
    "#3904f8",
    "#ff0000"
  ];

  const color = d3.scaleOrdinal()
    .domain(energikilder)
    .range(colorRange2);

  const pieSize = Math.min(width - 40, 650);
  const titleHeight = 40;
  const radius = pieSize / 2;

  const pie = d3.pie()
    .sort(null)
    .value((d) => d.antall);

  const arc = d3.arc()
    .innerRadius(0)
    .outerRadius(radius - 10);

  const labelArc = d3.arc()
    .innerRadius(radius * 0.65)
    .outerRadius(radius * 0.65);

  const pieSvg = d3.create("svg")
    .attr("width", pieSize)
    .attr("height", pieSize + titleHeight)
    .attr("viewBox", [-pieSize / 2, -pieSize / 2 - titleHeight, pieSize, pieSize + titleHeight])
    .attr("style", "display: block; margin: 0 auto; max-width: 100%; height: auto; font: 14px sans-serif;");

  // Tittel
  pieSvg.append("text")
    .attr("x", 0)
    .attr("y", -pieSize / 2 - 14)
    .attr("text-anchor", "middle")
    .attr("font-size", "18px")
    .attr("font-weight", "bold")
    .attr("fill", "currentColor")
    .text(`Fordeling av personbiler i ${lastYear}`);

  // Sektorene
  pieSvg.append("g")
    .attr("stroke", "white")
    .attr("stroke-width", 2)
    .selectAll("path")
    .data(pie(lastYearData))
    .join("path")
      .attr("fill", (d) => color(d.data.drivstofftype))
      .attr("d", arc)
    .append("title")
      .text((d) => {
        const pct = ((d.data.antall / totalCars) * 100).toFixed(1).replace(".", ",");
        return `${d.data.drivstofftype} (${lastYear}): ${d.data.antall.toLocaleString("nb-NO")} (${pct} %)`;
      });

  // Tekst og prosent inni sektorene
  const labels = pieSvg.append("g")
    .attr("text-anchor", "middle")
    .selectAll("text")
    .data(pie(lastYearData))
    .join("text")
      .attr("transform", (d) => `translate(${labelArc.centroid(d)})`)
      .attr("fill", "white");

  // Linje 1: Drivstofftype
  labels.append("tspan")
    .attr("x", 0)
    .attr("dy", "-0.2em")
    .attr("font-weight", "bold")
    .text((d) => {
      const pct = (d.data.antall / totalCars) * 100;
      return pct >= 3 ? d.data.drivstofftype : "";
    });

  // Linje 2: Prosentandel
  labels.append("tspan")
    .attr("x", 0)
    .attr("dy", "1.2em")
    .attr("font-size", "13px")
    .text((d) => {
      const pct = (d.data.antall / totalCars) * 100;
      return pct >= 3 ? `${pct.toFixed(1).replace(".", ",")} %` : "";
    });

  display(pieSvg.node());
}
```

## Nye registrerte personbiler

Nye biler etter motortype/energikilde. Fra ssb sin tabell 14020: Førstegangsregistrerte kjøretøy, etter måned, type registrering og drivstofftype (lenke: https://www.ssb.no/statbank/table/14020)


```js
{
const table = await FileAttachment("data/registrerte_nye_personbiler.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.drivstofftype))];

const colorRange2 = [
  "#454545",
  "#ef880b",
  "#3904f8"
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
      label: "Antall nye per måned (tusen.)",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange2, 
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "Måned",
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

**Nye registrerte biler etter drivstofftype prosentvis av alle nye registrerte biler.**

```js
{
const table = await FileAttachment("data/prosentvis_nye_personbiler.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const energikilder = [...new Set(data.map((d) => d.drivstofftype))];

const colorRange2 = [
  "#454545",
  "#ef880b",
  "#3904f8"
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
      label: "Prosent",
      grid: true
    },
    color: {
      domain: energikilder,
      range: colorRange2, 
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "Måned",
        y: "prosent",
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