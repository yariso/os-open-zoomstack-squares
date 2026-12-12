# OS Open Zoomstack in squares

The Ordnance Survey OS Open Zoomstack vector tiles for Great Britain, cut into squares about 25 km across (zoom 10 tiles), so that a map of one area can be fetched by itself.

Each file in the release is an SQLite database named `column-row.db` (zoom 10, rows counted from the south, as in MBTiles). It has one table, `tiles(zoom_level, tile_column, tile_row, tile_data)`, holding the tiles of that square at zooms 5 to 14 as gzipped vector tiles, unchanged from the Ordnance Survey file. Squares of open sea are left out.

Contains OS data © Crown copyright and database right 2026.

The data is licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Source: [OS Open Zoomstack](https://osdatahub.os.uk/downloads/open/OpenZoomstack). This is not an Ordnance Survey product and Ordnance Survey does not endorse it.
