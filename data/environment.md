# REG-ENV-001 · Environnement des quatre parcelles

Canon : 17 avril 1298 · 16h08 · révision ed91098d57ac5388 · actualisation 2026-12-28T23:30:22+00:00. Lecture seule.

**Relevé MJ canonique à 16h08 : 4 005 001 points de terrain, maille de 100 m, 27 962 courbes de niveau, 442 fiches individuelles. Aucune transformation physique et aucun temps RP.**

| Parcelle | Nom | Sommet XYZ (m) | Minimum XYZ (m) | Fiches | Courbes 50 m |
| --- | --- | --- | --- | --- | --- |
| PAR-004 | Entraînement | [-145000, 38000, 3200.0] | [-129000, 39000, -85.0] | 86 | 2272 |
| PAR-CITADELLE | Citadelle | [18400, 25200, 1935.0] | [3600, -31400, -61.33] | 118 | 5222 |
| PAR-SAUVAGE | Sauvage | [102000, 32000, 3620.0] | [105100, -14900, 46.0] | 119 | 10982 |
| PAR-JEU | Terrain de jeu | [222000, 32000, 3360.0] | [250000, -32700, 90.3] | 119 | 9486 |


| Type | Nombre |
| --- | --- |
| plateau | 6 |
| canyon | 1 |
| bassin minéral | 2 |
| plaine | 12 |
| lac | 46 |
| rivière | 14 |
| vallée | 23 |
| source | 23 |
| fleuve | 9 |
| mare | 1 |
| bassin expérimental | 1 |
| massif | 48 |
| sommet | 48 |
| caverne | 71 |
| gisement | 45 |
| coupe géologique | 64 |
| nappe | 28 |


## Consultations ciblées
| Parcelle | Détails JSON | Markdown |
| --- | --- | --- |
| PAR-004 | [Fiches exactes](environment-m.json) | [Inventaire](environment-m.md) |
| PAR-CITADELLE | [Fiches exactes](environment-c.json) | [Inventaire](environment-c.md) |
| PAR-SAUVAGE | [Fiches exactes](environment-s.json) | [Inventaire](environment-s.md) |
| PAR-JEU | [Fiches exactes](environment-j01.json) | [Inventaire](environment-j01.md) |


## Sécurité des passages
181 seuils NEC contrôlés par le MJ, 3 externes hors périmètre ; aucune intersection signalée avec eaux/cavernes/canyon/bassins minéraux.
| Seuil | XYZ | Rive la plus proche | Distance horizontale m | Noyau / contrôle m |
| --- | --- | --- | --- | --- |
| PASS-TERR-020-B | [100000, 0, 184] | LAC-S-04B | 8858.9 | 250 / 500 |
| PASS-TERR-021-B | [200000, 0, 236] | LAC-J01-05B | 5994.6 | 250 / 500 |


## Ponts
| ID | Tablier XYZ | Eau XYZ | Cours d’eau | Largeur eau (m) | Écart vertical (m) |
| --- | --- | --- | --- | --- | --- |
| P1 | [3500, 4100, 128] | [3500.0, 4100.0, 123.0] | RIV-C-01 | 18 | 5.0 |
| P2 | [7500, 9100, 310] | [7500.0, 9100.0, 301.0] | RIV-C-02 | 50 | 9.0 |
| P3 | [12200, 12600, 482] | [12200.0, 12600.0, 476.0] | RIV-C-03 | 30 | 6.0 |
| P4 | [14600, 17200, 743] | [14600.0, 17200.0, 739.0] | RIV-C-04 | 14 | 4.0 |


## Géométrie lourde (hébergée par le Site, liens directs)
| Ressource | Format / nombre | SHA-256 |
| --- | --- | --- |
| [env-grid-M.bin](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-grid-M.bin) | Int32 LE centimètres, rangées nord→sud | c556fb294aaa9c3c2d7468f826257e58a7d6d946aef016cd44ed6f62772ce7f5 |
| [env-grid-C.bin](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-grid-C.bin) | Int32 LE centimètres, rangées nord→sud | 6aa56f422df940c72e63faf3a73e56a78257fc728c001e2b3b140a5e4fdd8692 |
| [env-grid-S.bin](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-grid-S.bin) | Int32 LE centimètres, rangées nord→sud | bf8c9bf490e0676c5ccab04b19a1c6d7e936f369dc75e656d0356465f6920645 |
| [env-grid-J01.bin](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-grid-J01.bin) | Int32 LE centimètres, rangées nord→sud | 9026687e2aec53fc1ca16caf9494f41f9912ffd46a937a422bab363f6eb0ef79 |
| [env-overview.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-overview.json) | 40501 | ea6babf3662185ecd3f1c712d30d8f7d985d8df4a84c9abdd937326369355c98 |
| [env-contours/M.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-contours/M.json) | [ID,Z,XY[]] | 9d0298da5edc3f53b112f6aa738f2f5123a549626cd0a5e81d231fb03bad3b38 |
| [env-contours/overview-M.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-contours/overview-M.json) | [ID,Z,XY[]], tracés allégés source MJ | 96ba21f89c24927565b2b67f6f0b9204fe308d6d18d7dd2fef9c62316826babe |
| [env-contours/C.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-contours/C.json) | [ID,Z,XY[]] | 218c6129701041dbe0f1cde8ea54eed1f4f0d4f2c5b10df4ea0c20b7aafb4c90 |
| [env-contours/overview-C.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-contours/overview-C.json) | [ID,Z,XY[]], tracés allégés source MJ | 8997f7192b9b7607e780924736466a67898b727bcf53cea2b2ef728cd9c542dc |
| [env-contours/S.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-contours/S.json) | [ID,Z,XY[]] | fe327a162f85a05bad1cd5853132d668ce89a6abdc494933f245296e571e2304 |
| [env-contours/overview-S.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-contours/overview-S.json) | [ID,Z,XY[]], tracés allégés source MJ | b301d0f8adde269d4ca5614e7673642b69e9482585cb7014b0ad63850eb9ff0c |
| [env-contours/J01.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-contours/J01.json) | [ID,Z,XY[]] | 03712ec9f52e34709b4426c85f9c576ae4fa51860dfcd91865ec94f6d5acd8db |
| [env-contours/overview-J01.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-contours/overview-J01.json) | [ID,Z,XY[]], tracés allégés source MJ | 6e28157893c65f5ee2fbcfbfdf990c597092bb48194d071b154ab993a478c7f9 |
| [env-model.json](https://rei-umbra-codex-necropole.charlotteallaert.chatgpt.site/env-model.json) | 442 | 5a9982f520aa8e98663281b5927b2150ef1b3bec43d249d4acbfb50cafa5d27b |


## Limites de lecture
- Registre de jeu. Nouvelles cotes MJ du 17 avril 1298 à 16 h 08. Aucun temps écoulé et aucune transformation physique. Les noms descriptifs sont des libellés de carte.
- Références antérieures : Atlas V18, emprises REL-01 à 05, trois hauteurs et profondeur du canyon, plateau, sommet à 1 935 m, chalet, P1 à P4, origine, étude ponctuelle d’OUV-MON-001 et REG-PASS-001 à 16 h 08. Les autres valeurs sont de nouveaux arbitrages MJ ou des calculs sur le modèle. Aucun relevé réel.
- Portée territoriale des quatre parcelles. Les identifiants recensent les unités cartographiques à cette échelle, pas chaque fracture, microrelief, fissure ou filet d’eau. Les profils et courbes interpolées ne remplacent pas une étude de fondations.
- Les emprises sont des contours de référence. Les unités thématiques peuvent se recouvrir, leurs surfaces ne sont pas additives. Les limites des massifs historiques de MIL-01 sont rectangulaires. Un sommet distinct est rattaché à chaque massif.
- La grille représente le terrain et les surfaces en eau. Les ouvrages, les tabliers, les niveaux souterrains et les éléments plus fins que la grille utilisent leurs fiches cotées en priorité. Ne pas recaler les portails sur la maille.
- Les altitudes négatives sont relatives à la cour. Le point XYZ est le repère de la fiche. Pour les lacs il correspond au miroir central, pour les cours d’eau à l’amont, pour les cavernes à l’entrée, pour les nappes au toit et pour les gisements au premier niveau reconnu.
- Les axes des cours d’eau suivent le courant, les largeurs et profondeurs suivent les mêmes index. Débits instantanés de jeu, sans garantie de débit durable, qualité ou équilibre saisonnier. Les lacs inférieurs se régulent par infiltration et évaporation. La bathymétrie est une coupe de référence.
- Coupe géologique dominante par carré de 25 km. Profondeurs depuis le sol local, base ultime inconnue. Les ressources natives ne sont pas exportables en tant que telles. Un gisement ne constitue pas un stock extrait.
- Les 181 extrémités internes sont contrôlées par intersection horizontale avec les eaux de surface, les cavernes, le canyon et les bassins minéraux. Les nappes profondes ne sont pas de l’eau libre. Distance du milieu du seuil à la rive la plus proche, non routière. Les 3 extrémités extérieures sont hors périmètre.
- Pour le Terrain de jeu, archiver la couche J01 au renouvellement réel, pas avant. Reconduire le point fixe de PASS-TERR-021 et son noyau. Relever le nouveau terrain et recontrôler le dégagement avant réouverture. Aucun changement de rythme ou de permissions.
- Intégration par identifiant dans REG-ENV-001. Conserver les ID historiques, enrichir les objets et apparier les extrémités à REG-PASS-001. Ne pas dupliquer REL-01 à REL-05, X3, I4, les ponts ou les portails. Les données détaillées des passages proviennent de l’export complémentaire de 16 h 08, postérieur aux données embarquées dans V18.
Les fichiers JSON par parcelle contiennent les 442 fiches complètes, incluant polygones, axes, profils, cavernes, gisements, strates et nappes. Les grilles numériques et tracés lourds sont hébergés sur le Site, pas répliqués dans le miroir textuel GitHub.

Après le relevé, PROJ-PASS-MON-001 est exécuté : quatre seuils ont des projections actualisées depuis REG-PASS. Les contrôles d’origine sont disponibles séparément dans le JSON. Les deux noyaux externes sont désormais 250 m permanents, surveillance 500 m. Aucun contrôle 3D exhaustif ni portance certifiée.
