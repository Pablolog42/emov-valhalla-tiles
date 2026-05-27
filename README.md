# emov-valhalla-tiles

Tiles preconstruidos de Valhalla para Chile, usados por el deploy en Railway de [emov-visualizador](https://github.com/Pablolog42/emov-visualizador).

## Releases

Cada release contiene `valhalla_tiles.tar` listo para montar en `/custom_files/` de la imagen `ghcr.io/gis-ops/docker-valhalla/valhalla`.

| Tag | Fuente OSM | Cobertura | Tamaño |
|---|---|---|---|
| [valhalla-tiles-chile-2026-05](https://github.com/Pablolog42/emov-valhalla-tiles/releases/tag/valhalla-tiles-chile-2026-05) | `chile-latest.osm.pbf` de Geofabrik (2026-05-27) | Chile completo (incl. RM + O'Higgins) | 388 MB |

## Cómo regenerar

Desde el repo principal:
```
./tools/build-valhalla-tiles.sh
gh release create valhalla-tiles-chile-<YYYY-MM> custom_files/valhalla_tiles.tar \
  --repo Pablolog42/emov-valhalla-tiles \
  --title "Valhalla tiles - Chile" --notes "..."
```
