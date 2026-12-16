# SEEKCommons Hub Data

We include in this repo the Wikidata graph snapshots with information about the SEEKCommons research network.

For a live demo, see the website: [https://hub.seekcommons.org](https://hub.seekcommons.org)

For updated information on the Wikidata curation work, please refer to the [wiki](https://www.wikidata.org/wiki/Wikidata:SEEKCommons).

## Data description

Here is the description of the files included in the dataset: 

- `data/entities.json` — browser-facing resource records
- `data/relationships.json` — explicit and derived relationship records
- `data/explicit_relationships.json` — direct Wikidata statement edges
- `data/derived_relationships.json` — catalog convenience links based on shared values
- `data/facets.json` — precomputed facet counts
- `data/metadata.json` — build metadata, including active allow-list counts
- `data/property_allowlist.json` — the exact allow-list used by the build
- `data/entities.csv` — tabular export
- `data/relationships.csv` — tabular export

For the method of building / updating the dataset, please refer to the [development repo](https://github.com/SEEKCommons/seekcommons-hub).

## License

This dataset is licensed as CC-BY 4.0.

## Authors

This semantic web dataset was curated by Robin Isadora Brown, Dorothy Howard, Lane Rasberry, Gerd Heber and LF Murillo.

For citation, please refer to dataset deposited on Zenodo:

`Brown, R., Howard, D., Rasberry, L., Heber, G., & Murillo, L. F. R. (2026). SEEKCommons Hub dataset [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24667553`
 
