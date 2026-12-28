# Règles du simulateur de Liens

Canon : 17 avril 1298 · 12h12 · révision 0d3c136f6fc70320 · actualisation 2026-12-28T17:00:00+00:00. Lecture seule.

Les résultats hypothétiques des jets ne font jamais partie du canon. Les seuils de référence historiques ne sont pas universels.

| Règle | Paramètre |
| --- | --- |
| id | "CODEX-MANA-V3-LIEN" |
| status | "Règles V3 validées et appliquées en RP ; seuils D100 de référence E–B attestés pour le registre historique, pas universels." |
| source | "TXT 09–11, validation du Codex V3 (15/11/2026, 22h58) ; TXT 12–13, registre D100 (18/11/2026, 22h07) ; TXT 16–19, exemple des 123 corps et 167 tentatives." |
| max_attempts | 3 |
| rank_cost_per_attempt | {"A":45,"B":16,"C":12,"D":7,"E":3,"F":2,"S":110} |
| rank_threshold_d100_reference | {"B":35,"C":50,"D":65,"E":80} |
| threshold_source | "TXT 12–13, 18/11/2026 22h07 : registre des 784 résultats D100 ; E ≤80, D ≤65, C ≤50, B ≤35. TXT 12–13, 23/11/2026 01h25 : quatre maîtres C, seuil ≤50. Seuils particuliers restent possibles selon la cible." |
| threshold_examples_nonuniversal | [{"range":[84,90],"rank":"F","source":"TXT 01–03 · grappe 28 corps, six F, seuils individuels 84–90"},{"rank":"A","source":"TXT 12–13 · Vor’Ghar, arbitré par MJ à 15 %, explicitement non démontré comme probabilité historique universelle","value":15},{"rank":"S","source":"Aucun seuil universel vérifié dans les sources consultées","value":null}] |
| group_size_distinct_bodies | {"cohort":[5,100],"individual":[1,4],"legion_min":101} |
| collective_base | 2 |
| cohort_attempt_factor | {"A":32.09,"B":7.09,"C":1.59,"D":0.44,"E":0.09,"F":0.09,"S":90.09} |
| legion_attempt_factor | {"A":28.075,"B":6.075,"C":1.325,"D":0.375,"E":0.075,"F":0.075,"S":75.075} |
| legion_cohort_attempts | 100 |
| collective_floor_top_individual_attempts | 4 |
| rounding | "Arrondi supérieur unique après somme pondérée ; plancher des quatre tentatives individuelles les plus coûteuses. Seuil de technique selon corps distincts de ce rituel, pas le nombre de jets." |
| call | {"cohort_base":2,"cohort_divisor":30,"individual_per_link":3,"legion_base":6,"legion_divisor":75} |
| recall | {"cohort_base":1,"cohort_divisor":36,"individual_per_link":2,"legion_base":4,"legion_divisor":90} |
| mana_max_post_awakening | 285 |
| natural_regeneration_per_hour | {"awake_rest":32.57,"intense_combat":0,"ordinary":21.71,"sleep":43.43} |
| constraints | ["Dépouilles réellement mortes, accessibles/éligibles, balisées si nécessaire ; tentative individuelle et indépendante même dans un rituel collectif.","D100 de 1 à 100 inclus ; réussite si jet ≤ seuil choisi ; arrêt immédiat après réussite ; le troisième échec ferme définitivement la possibilité de créer ce Lien.","Les échecs consomment du mana ; pas de récupération pendant l’effort magique intense.","Créer un Lien ne déplace ni ne restaure, n’éveille pas automatiquement la conscience et n’affecte pas à une formation ; Rappel et Appel sont des opérations distinctes.","Refus définitif de recrutement ≠ destruction définitive d’un Lien existant.","Rangs SS et tarifs au-delà de S non établis dans ce barème ; aucun extrapolation.","Ce simulateur ne modifie aucun registre canonique ni aucune réserve réelle."] |
| recall_reception | {"cost_change":false,"emergency":"Destination sécurisée compatible","first_recall":"COG-ACC-001 (−3200,+1000)","formed_unit":"Organisation conservée","id":"STD-RAP-ACC-001","large_creature":"COG-MON-001 (−2800,+400)","ordinary":"Destination existante ou sélectionnée","source":"C23 10h52–11h03","status":"ACTIF"} |
| restoration | {"acceleration":"DÉSACTIVÉE · EXP-REST-001 suspendu sur décision joueur, 4 chambres rendues au centre","availability":"Immédiate après restauration complète","count":4878,"durations":[{"duration":"Quelques secondes à 2 min","max_min":2,"type":"Légères"},{"duration":"2 à 10 min","max_min":10,"min_min":2,"type":"Moyennes"},{"duration":"10 à 30 min","max_min":30,"min_min":10,"type":"Graves"},{"duration":"30 à 90 min","max_min":90,"min_min":30,"type":"Humanoïde extrême"},{"duration":"1 à 4 h","max_min":240,"min_min":60,"type":"Créature massive extrême"}],"id":"REG-REST-001","limits":"Aucun retour d’un Lien détruit ; pas de résurrection biologique, pas d’éveil automatique, pas de modification de rang.","source":"C23 11h18–11h31 ; C23 11h31–11h46 ; TXT 7, 27 décembre 1297","state":"ACTIF · référentiel canonique permanent"} |


