# Iraq Marriage & Divorce Dynamics (2018–2026)

An interactive **Power BI** dashboard analyzing monthly marriage and divorce records in Iraq and testing how they relate to inflation, poverty, unemployment and geography.

> **Author:** Abbas Hussein · [LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · Built with Power BI Desktop

---

## Overview

Marriage and divorce statistics are published every month, but rarely analyzed together with economic and demographic indicators. This project combines them in one star-schema model and answers four questions:

1. **How many?** The scale of marriages and divorces, and the divorce-to-marriage ratio.
2. **When?** Seasonality, Hijri-month patterns and year-over-year change.
3. **Why?** Do inflation, poverty and unemployment move with marriage and divorce?
4. **Where?** How do governorates differ, and does urbanization matter?

---

## Dashboard Preview

### 1. Executive Summary
![Executive Summary](iraq-marriage-divorce-analysis/images/01_executive_summary.png)

### 2. Marriage & Divorce
![Marriage & Divorce](iraq-marriage-divorce-analysis/images/02_marriage_divorce.png)

### 3. Economy & Poverty
![Economy & Poverty](iraq-marriage-divorce-analysis/images/03_economy_poverty.png)

### 4. Geography
![Geography](iraq-marriage-divorce-analysis/images/04_geography.png)

---

## Key Findings

- **Scale:** more than 2 million registered marriages and about 483,000 registered divorces (2018–2026).
- **Divorce-to-marriage ratio:** about 22.8% nationally. The ratio compares divorces registered to marriage contracts registered in the same period; it is *not* the share of marriages that end in divorce.
- **Crude rates:** about 5.1 marriages and 1.16 divorces per 1,000 people (annual average).
- **Seasonality:** February is the peak month for marriage in the Gregorian calendar.
- **Geography:** Anbar has the highest marriage rate and Kirkuk the lowest. Baghdad has the highest divorce-to-marriage ratio and is also the most urbanized governorate.
- **Economy:** no strong, direct relationship was found between marriage/divorce and inflation, poverty or unemployment. With so few yearly observations, a delayed effect cannot be ruled out.
- **2020:** registered marriages dropped sharply, then rebounded above the 2018 level. Part of the drop may reflect gaps in the published data during the pandemic, so it should be interpreted with caution.

---

## Data Sources

| Data | Source |
|---|---|
| Marriage and divorce (monthly) | Supreme Judicial Council of Iraq (monthly statistics, excluding the Kurdistan Region) |
| Population and urban/rural split | 2024 General Population Census, Ministry of Planning and Central Statistical Organization (COSIT) |
| Inflation and CPI | Central Statistical Organization (COSIT) and the Central Bank of Iraq |
| Poverty | Ministry of Planning, Household Socio-Economic Survey |
| Unemployment | Iraq Labour Force Survey (CSO / ILO) — *add the 2024 source here* |
| Hijri calendar | Converted from Gregorian dates (see limitations) |

---

## Data Model

A star schema with shared dimensions:

- **Facts:** `FactMarriageDivorce`, `FactPopulation`, `FactPoverty`, `FactUnemployment`, `FactEconomie`, `FactUrba_Rural`
- **Dimensions:** `DimYear`, `DimMonth`, `DimGovernorate`, `DimOperationType`, `DimHijri`
- **Bridge:** `BridgeMonthHijri` links each Gregorian month to the Hijri month(s) it overlaps.

---

## Selected DAX Measures

```dax
Total Marriage =
CALCULATE ( SUM ( FactMarriageDivorce[Count] ), DimOperationType[OperationType] = "Marriage" )

Divorce Ratio =
DIVIDE ( [Total Divorce], [Total Marriage] )

Crude Marriage Rate per 1000 =
DIVIDE (
    DIVIDE ( [Total Marriage], DISTINCTCOUNT ( DimYear[Year] ) ),
    SUM ( FactPopulation[Total_population] )
) * 1000

Marriage YoY % =
VAR Prev = CALCULATE ( [Total Marriage], DimYear[Year] = MAX ( DimYear[Year] ) - 1 )
RETURN DIVIDE ( [Total Marriage] - Prev, Prev )
```

> Adjust the `OperationType` value to match the labels in your own data.

---

## Repository Structure

```
├── README.md
├── images/              # Dashboard screenshots
├── theme/               # Power BI theme (colors, fonts)
├── maps/                # TopoJSON map of Iraq's 18 governorates
├── dashboard/           # Power BI file (.pbix) - add yours
└── data/                # Cleaned datasets - add yours
```

To reuse the look: in Power BI Desktop go to **View > Themes > Browse for themes** and select `iraq-marriage-divorce-analysis/theme/Iraq_Marriage_Divorce_Theme.json`. For the map, use a **Shape map** and add `iraq-marriage-divorce-analysis/maps/iraq_governorates.json` as a custom map.

---

## Limitations

- **Kurdistan Region excluded:** Erbil, Duhok and Sulaymaniyah (and Halabja) are not covered by the Council's statistics.
- **2026 is incomplete** and is excluded from yearly comparisons.
- **Missing months:** some months, especially in 2020–2021, appear to be missing from the published series.
- **Approximate Hijri months:** each Gregorian month is mapped to the Hijri month(s) it overlaps, so Hijri comparisons are indicative only.
- **Poverty and unemployment** exist for only a few years, so they are shown as comparisons rather than continuous trends.
- **Population** comes from a single census year, so per-year rates are approximate.
- **Correlation is not causation.** Registered cases reflect court records, not all unions or separations in society.

---

## Tools

Power BI Desktop · DAX · Power Query · Star-schema modeling

---

## Feedback

Suggestions and data recommendations are welcome. Open an issue or connect with me on [LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE).
