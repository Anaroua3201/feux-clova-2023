# Feux de juin 2023 au sud de Clova : sévérité et régénération

Carte web interactive de la sévérité d'un complexe de feux de forêt de 2023 en Haute-Mauricie (ville de La Tuque, Québec) et du suivi de la régénération de la végétation de 2023 à 2026, à partir d'images Sentinel-2 traitées dans Google Earth Engine.

**Carte en ligne :** https://anaroua3201.github.io/feux-clova-2023/

## Question

Les secteurs les plus sévèrement brûlés se régénèrent-ils plus lentement que les secteurs peu touchés ?

## Zone d'étude

Complexe de feux de juin 2023 situé environ 10 km au sud de Clova (unité d'aménagement 043-51, Mauricie), d'environ 28 900 ha. Le complexe comprend le feu 225, d'environ 9 700 ha, allumé par la foudre le 3 juin 2023.

## Données

| Donnée | Source | Licence |
|---|---|---|
| Feux de forêt (depuis 1976) | MRNF, Données Québec | CC-BY 4.0 |
| Sentinel-2 L2A harmonisé (`COPERNICUS/S2_SR_HARMONIZED`) | Copernicus / ESA, via Google Earth Engine | Licence Copernicus |
| Cloud Score+ (`GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED`) | Google | Conditions du catalogue Earth Engine |
| National Burned Area Composite (NBAC) | Ressources naturelles Canada | Licence du gouvernement ouvert – Canada |

## Méthode

1. **Périmètre** : polygones de 2023 du fichier MRNF, fusionnés dans QGIS, puis importés dans GEE.
2. **Composites** : médianes Sentinel-2 estivales, avec un masque de nuages Cloud Score+ (`cs_cdf` ≥ 0,6). Avant le feu : 15 juin au 15 septembre 2022. Après le feu : 20 juillet au 15 septembre 2023.
3. **Sévérité** : NBR = (B8 − B12) / (B8 + B12) ; dNBR = NBR 2022 − NBR 2023. Le dNBR est classé selon les seuils de l'USGS (0,10 ; 0,27 ; 0,44 ; 0,66), comme le recommande la pratique d'UN-SPIDER.
4. **Contrôle** : comparaison avec NBAC. 89 % du périmètre MRNF est confirmé par NBAC.
5. **Régénération** : NBR et NDVI moyens par classe de sévérité, pour chaque été de 2022 à 2026 (15 juillet au 15 septembre). On calcule l'écart avec 2022 et la part de la chute regagnée : (NBR année − NBR 2023) / (NBR 2022 − NBR 2023).
6. **Statistiques** : raster découpé au périmètre (GDAL), polygonisé dans QGIS, puis superficies et indicateurs calculés dans PostgreSQL/PostGIS. L'écart avec GEE est inférieur à 1 %.
7. **Carte web** : OpenLayers 10 et Chart.js. Pour l'affichage, les îlots de moins de 1 ha sont rattachés à la classe voisine (gdal_sieve, connexité 8) et les contours simplifiés à 40 m.

## Résultats

| Classe | Superficie (ha) | % | Écart de NBR avec 2022 (en 2026) | Chute regagnée en 2026 |
|---|---|---|---|---|
| 0 – Non brûlé | 1 047 | 3,6 | 0,029 | 65 % |
| 1 – Faible | 3 197 | 11,1 | 0,141 | 36 % |
| 2 – Modérée-faible | 4 725 | 16,4 | 0,194 | 48 % |
| 3 – Modérée-élevée | 7 128 | 24,8 | 0,237 | 57 % |
| 4 – Élevée | 12 680 | 44,1 | 0,319 | 63 % |

- En 2022, avant le feu, le NBR était semblable dans toutes les classes (0,53 à 0,60).
- Trois ans après le feu, l'écart avec 2022 augmente avec la sévérité : les secteurs les plus brûlés restent les plus éloignés de leur état d'avant.
- Ces secteurs ont pourtant le rattrapage relatif le plus rapide, parce qu'ils partaient de beaucoup plus bas.
- Les classes faibles reculent entre 2023 et 2024, probablement à cause des coupes de récupération des bois brûlés.

## Limites

- La sévérité est **spectrale** : elle n'a pas été validée par des relevés de terrain (Composite Burn Index).
- Le contour NBAC de ce feu provient en partie de l'agence provinciale, donc NBAC n'est pas une validation entièrement indépendante du MRNF.
- Les coupes de récupération après le feu influencent le NBR de 2024 à 2026, et elles ne sont pas masquées.
- Un NBR qui remonte indique un retour de végétation, pas forcément le retour de la forêt d'avant le feu.
- Le système de projection EPSG:32198 n'est pas équivalent : les superficies peuvent varier légèrement selon la projection.

## Structure du dépôt

```
index.html            carte web
data/severite.geojson classes de sévérité (EPSG:4326)
data/perimetre.geojson périmètre du feu (MRNF)
data/serie.csv        NBR et NDVI par classe et par année
```

## Outils

Google Earth Engine (JavaScript), QGIS, GDAL, PostgreSQL/PostGIS, OpenLayers, Chart.js, GitHub Pages.

## Références

- UN-SPIDER. *Recommended Practice: Burn Severity Mapping*. https://un-spider.org/advisory-support/recommended-practices/recommended-practice-burn-severity
- MRNF. *Feux de forêt*. Données Québec. https://www.donneesquebec.ca/recherche/dataset/feux-de-foret
- MRNF. *Plan d'aménagement spécial abrégé – Feu 225, UA 043-51, 2023-2024*.
- Ressources naturelles Canada. *National Burned Area Composite*. https://cwfis.cfs.nrcan.gc.ca/datamart/metadata/nbac
- Google Earth Engine. Catalogue : Sentinel-2 SR Harmonized et Cloud Score+.

## Auteur

Nourredine Anaroua Fodi, géomaticien. Projet personnel d'autoformation (2026), réalisé uniquement avec des données publiques.
