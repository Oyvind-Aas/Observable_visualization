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
```

# Jernbanestatistikk

## Passasjerstatistikk hovedstrekninger

Antall passasjerkilometer per hovedstrekning per år i årene 2012-2025. Hentet fra ssb tabell 10484 (lenke: https://www.ssb.no/statbank/table/10484). Denne tabellen brukes i alle grafer under om passasjerstatistikk på jernbanen. 

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/passasjerkilometer_hovedtogstrekning.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const togstrekning = [...new Set(data.map((d) => d.togstrekning))];

const colorRange = [
    "#6d2222",
    "#3A6B2C",
    "#3c00ff",
    "#ef880b"
];

// 3. Tegn stackplot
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
      label: "Mrd. passasjer km",
      grid: true
    },
    color: {
      domain: togstrekning,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "passasjerkilometer",
        fill: "togstrekning",
        order: togstrekning,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```

## Lokaltog

Passasjerstatistikk om lokaltog etter by/rute per år i årene 2012-2025. 

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/passasjerkilometer_lokaltog.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const togstrekning = [...new Set(data.map((d) => d.togstrekning))];

const colorRange = [
    "#6d2222",
    "#848484",
    "#a5932d",
    "#3A6B2C",
    "#3c00ff",
    "#ef880b"
];

// 3. Tegn stackplot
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
      label: "Mrd. passasjer km",
      grid: true
    },
    color: {
      domain: togstrekning,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "passasjerkilometer",
        fill: "togstrekning",
        order: togstrekning,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```

## Intercity

Passasjerstatistikk om Intercityrutene etter strekning per år i årene 2012-2025. 

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/passasjerkilometer_intercity.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const togstrekning = [...new Set(data.map((d) => d.togstrekning))];

const colorRange = [
    "#3c00ff",
    "#3A6B2C",
    "#6d2222"
];

// 3. Tegn stackplot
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
      label: "Mrd. passasjer km",
      grid: true
    },
    color: {
      domain: togstrekning,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "passasjerkilometer",
        fill: "togstrekning",
        order: togstrekning,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```
Andel passasjerkilometer per Intercitystrekning i 2025

```js
{
  const table = await FileAttachment("data/passasjerkilometer_intercity.parquet").parquet();
  const data = table.toArray();

  const energikilder = [...new Set(data.map((d) => d.togstrekning))];

  const lastYear = d3.max(data, (d) => d.År);
  const lastYearData = data.filter((d) => d.År === lastYear);
  const totalCars = d3.sum(lastYearData, (d) => d.passasjerkilometer);

  const colorRange2 = [
    "#3c00ff",
    "#3A6B2C",
    "#6d2222"
  ];

  const color = d3.scaleOrdinal()
    .domain(energikilder)
    .range(colorRange2);

  const pieSize = Math.min(width - 40, 650);
  const titleHeight = 40;
  const radius = pieSize / 3;

  const pie = d3.pie()
    .sort(null)
    .value((d) => d.passasjerkilometer);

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
    .text(`Fordeling av passasjerkilometer i ${lastYear}`);

  // Sektorene
  pieSvg.append("g")
    .attr("stroke", "white")
    .attr("stroke-width", 2)
    .selectAll("path")
    .data(pie(lastYearData))
    .join("path")
      .attr("fill", (d) => color(d.data.togstrekning))
      .attr("d", arc)
    .append("title")
      .text((d) => {
        const pct = ((d.data.passasjerkilometer / totalCars) * 100).toFixed(1).replace(".", ",");
        return `${d.data.togstrekning} (${lastYear}): ${d.data.passasjerkilometer.toLocaleString("nb-NO")} (${pct} %)`;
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
      const pct = (d.data.passasjerkilometer / totalCars) * 100;
      return pct >= 3 ? d.data.togstrekning : "";
    });

  // Linje 2: Prosentandel
  labels.append("tspan")
    .attr("x", 0)
    .attr("dy", "1.2em")
    .attr("font-size", "13px")
    .text((d) => {
      const pct = (d.data.passasjerkilometer / totalCars) * 100;
      return pct >= 3 ? `${pct.toFixed(1).replace(".", ",")} %` : "";
    });

  display(pieSvg.node());
}
```


## Fjerntog

Passasjerstatistikk om fjerntogrutene etter strekning per år i årene 2012-2025. 

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/passasjerkilometer_fjerntog.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const togstrekning = [...new Set(data.map((d) => d.togstrekning))];

const colorRange = [
    "#3c00ff",
    "#3A6B2C",
    "#ef880b",
    "#6d2222"
];

// 3. Tegn stackplot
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
      label: "Mrd. passasjer km",
      grid: true
    },
    color: {
      domain: togstrekning,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "passasjerkilometer",
        fill: "togstrekning",
        order: togstrekning,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```

Andel passasjerkilometer per fjerntogstrekning i 2025

```js
{
  const table = await FileAttachment("data/passasjerkilometer_fjerntog.parquet").parquet();
  const data = table.toArray();

  const energikilder = [...new Set(data.map((d) => d.togstrekning))];

  const lastYear = d3.max(data, (d) => d.År);
  const lastYearData = data.filter((d) => d.År === lastYear);
  const totalCars = d3.sum(lastYearData, (d) => d.passasjerkilometer);

  const colorRange2 = [
    "#3c00ff",
    "#3A6B2C",
    "#ef880b",
    "#6d2222"
  ];

  const color = d3.scaleOrdinal()
    .domain(energikilder)
    .range(colorRange2);

  const pieSize = Math.min(width - 40, 650);
  const titleHeight = 40;
  const radius = pieSize / 3;

  const pie = d3.pie()
    .sort(null)
    .value((d) => d.passasjerkilometer);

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
    .text(`Fordeling av passasjerkilometer i ${lastYear}`);

  // Sektorene
  pieSvg.append("g")
    .attr("stroke", "white")
    .attr("stroke-width", 2)
    .selectAll("path")
    .data(pie(lastYearData))
    .join("path")
      .attr("fill", (d) => color(d.data.togstrekning))
      .attr("d", arc)
    .append("title")
      .text((d) => {
        const pct = ((d.data.passasjerkilometer / totalCars) * 100).toFixed(1).replace(".", ",");
        return `${d.data.togstrekning} (${lastYear}): ${d.data.passasjerkilometer.toLocaleString("nb-NO")} (${pct} %)`;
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
      const pct = (d.data.passasjerkilometer / totalCars) * 100;
      return pct >= 3 ? d.data.togstrekning : "";
    });

  // Linje 2: Prosentandel
  labels.append("tspan")
    .attr("x", 0)
    .attr("dy", "1.2em")
    .attr("font-size", "13px")
    .text((d) => {
      const pct = (d.data.passasjerkilometer / totalCars) * 100;
      return pct >= 3 ? `${pct.toFixed(1).replace(".", ",")} %` : "";
    });

  display(pieSvg.node());
}
```

## Godstransport

Godstransport målt i tonnkm per år i årene 2003-2025. Hentet fra ssb tabell 04780 (lenke: https://www.ssb.no/statbank/table/04780)

```js
{
// 1. Last inn Parquet-filen
const table = await FileAttachment("data/godstransport_tonnkilometer.parquet").parquet();
const data = table.toArray();

// 2. Hent ut unike energikilder automatisk (i samme rekkefølge som kolonnene i DataFramen)
const togstrekning = [...new Set(data.map((d) => d.transporttype))];

const colorRange = [
    "#3A6B2C",
    "#3c00ff",
    "#6d2222"
];

// 3. Tegn stackplot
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
      label: "Mrd. tonnkilometer",
      grid: true
    },
    color: {
      domain: togstrekning,
      range: colorRange, // Bruker en pen standard fargepalett (kan byttes ut med egne hex-koder)
      legend: true
    },
    marks: [
      Plot.areaY(data, {
        x: "År",
        y: "tonnkilometer",
        fill: "transporttype",
        order: togstrekning,
        tip: true
      }),
      Plot.ruleY([0])
    ]
  })
);
}
```