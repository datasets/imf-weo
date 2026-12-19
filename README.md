<a className="gh-badge" href="https://datahub.io/core/imf-weo"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

China's economy overtook America's in 2014 when measured at purchasing-power parity, each producing about 16% of world output. Annual figures on 44 measures, including GDP, inflation, unemployment and government debt, for about 190 economies from 1980, from the IMF's April 2015 World Economic Outlook, with its forecasts to 2020.

The [IMF World Economic Outlook][weo] is a twice-yearly survey by IMF staff of global economic developments in the near and medium term. Its [database][weo-db] is a country-level dataset of major macroeconomic variables; this package holds the April 2015 edition.

For the latest edition, with country-group aggregates (World, advanced economies, emerging market and developing economies, euro area, regions), use [core/imf-world-economic-outlook](https://datahub.io/core/imf-world-economic-outlook): its `weo-aggregates.csv` has growth, inflation, government debt, budget balance and unemployment for about 30 IMF groups from 1980, with forecasts.

[weo]: http://www.imf.org/external/ns/cs.aspx?id=29
[weo-db]: http://www.imf.org/external/ns/cs.aspx?id=28

## Data

The source database is made of annual values for each country on 44 indicators
since 1980. In addition the database includes the IMF projects approximately 6
years into the future.

We extract this data and normalize into 2 files:

* Indicators - `data/indicators.csv` - the list of indicators
* Values - `data/values.csv` - set of values for each indicator, country, year tuple.
* Country - 'data/country.csv' - set of value for mapping each ISO country code, WEO country code, and CLDR English Name

### Sources

Note the XLS files actual turn out to be tsv files!

* [Listing page for WEO Database][weo-db]
* 2015 - http://www.imf.org/external/pubs/ft/weo/2015/01/weodata/index.aspx
  * http://www.imf.org/external/pubs/ft/weo/2015/01/weodata/WEOApr2015all.xls
* 2014 - http://www.imf.org/external/pubs/ft/weo/2014/01/weodata/index.aspx
  * http://www.imf.org/external/pubs/ft/weo/2014/01/weodata/WEOApr2014all.xls
* 2011 - http://www.imf.org/external/pubs/ft/weo/2011/02/weodata/index.aspx
  * http://www.imf.org/external/pubs/ft/weo/2011/02/weodata/WEOSep2011all.xls

## Preparation

Code to extract the data from the source WEO Database is in the `scripts`
directory.

## License

This Data Package is licensed by its maintainers under the [Public Domain Dedication and License (PDDL)](http://opendatacommons.org/licenses/pddl/1.0/).

