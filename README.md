# The map of OW Game 1

The baked map of [OW Game 1](https://github.com/sebastienguillon/ow-game1), an open-world game in an imagined Paris of 1984. The files are in the [releases](../../releases), in packs of a few MB, because they are too large for the history of the game's own repository.

Nobody needs to download them by hand. `play.cmd` in the game fetches what is missing, or `python tools/map_files.py get`. The game's file `assets/paris.packs` says which version of each pack belongs to a version of the code. Packs are never changed or deleted, so older versions of the game still find their map.

## Sources

The map is made from public survey data under the French [Licence Ouverte / Open Licence 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/) (Etalab):

- **IGN** (geoservices.ign.fr): BD TOPO and LiDAR HD, downloaded in December 2026. For the zoo of Vincennes also the aerial photos of 16 April 1983 (data.geopf.fr).
- **Ville de Paris** (opendata.paris.fr): the street survey PCRS, state of 30 November 2026.
- **Direction générale des Finances publiques** (data.economie.gouv.fr): FANTOIR, the register of streets, state of April 2023.

The data was reworked for the game: it shows an imagined 1984 and is no accurate map. None of the sources endorses the game. All credits are in [docs/CREDITS.md](https://github.com/sebastienguillon/ow-game1/blob/master/docs/CREDITS.md) of the game.
