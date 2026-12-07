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
