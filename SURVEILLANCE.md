# Surveillance, séance 5 (mesures 7 à 10 et 12, questions 5.1 à 5.6 et 6.1)

Seuils et fenêtre fixés avant mesure (voir `JOURNAL.md`).

## Mesure 7 : référence (jeu d'entraînement, 4 236 vignettes)

| Covariable | Modalités et proportions | Taux d'absence |
|---|---|---|
| `tbp_tile_type` | white 52,9 %, XP 47,1 % | 0 % |
| `age_tranche` | 60-69 : 34,5 %, 50-59 : 23,4 %, 70-79 : 17,3 % | 0,7 % |
| `anatom_site_general` | posterior torso 30,8 %, lower extremity 26,1 % | 1,7 % |
| `sex` | male 70,7 %, female 29,3 % | 1,6 % |

**Question 5.1.** La référence ne prend que le jeu d'entraînement (4 236), alors que la mesure 20 porte sur le manifeste entier (5 294, validation comprise). La bonne référence est ce que le modèle a réellement appris.

**Question 5.2.** Flux composé comme le jeu complet de S2 (white 28,71 %, XP 71,29 %) :
(0,2871 − 0,5290) × ln(0,2871 / 0,5290) + (0,7129 − 0,4710) × ln(0,7129 / 0,4710) = 0,148 + 0,100 = **0,248**.
C'est juste **sous** mon seuil de 0,25 : cette dérive réelle ne déclencherait pas l'alerte, seulement la surveillance (0,10). Le seuil conventionnel est trop haut pour une covariable à deux modalités. Je ne le change pas après coup.

## Mesure 8 : dérive d'éclairage, en local

Répétition locale avec l'image construite en natif (arm64), même code et même modèle : l'émulation (3 s par appel) aurait pris plus d'une heure. 400 appels conformes puis 400 dérivés.

| Covariable | PSI max conforme | PSI dernière fenêtre | Délai d'alerte |
|---|---|---|---|
| `tbp_tile_type` | 0,0052 | 4,9333 | **82 appels** |
| `age_tranche` | 0,1146 | 0,1224 | aucune alerte |
| `anatom_site_general` | 0,0585 | 0,0366 | aucune alerte |
| `sex` | 0,0294 | 0,0012 | aucune alerte |

Taux `a_examiner` : 25,8 % conforme, 23,5 % dérivé.

## Mesure 9 : second levier (âge)

| Relevé | Valeur |
|---|---|
| Levier | `age` (70 ans et plus) |
| Covariable qui alerte | `age_tranche`, après 52 appels (PSI final 7,11) |
| Autre covariable qui bouge sans alerter | `sex`, PSI 0,111 (0,029 en conforme) |

Taux `a_examiner` : 25,8 % conforme, 32,5 % dérivé.

**Question 5.3.** Pour l'éclairage, non : le taux passe de 25,8 à 23,5 %, ce qui ressemble à du bruit. Pour l'âge, il monte à 32,5 % et pourrait alerter, sans dire pourquoi. Il faut surveiller les entrées, qui montrent la cause, et la sortie, qui montre l'effet.

**Question 5.4.** `age_tranche` a dépassé 0,10 en flux conforme (0,1146). C'est du bruit : sept modalités, dont certaines très rares, estimées sur 200 appels seulement.

**Question 5.5.** Avec 100 appels, l'alerte viendrait environ deux fois plus vite mais le PSI serait plus bruité, donc plus de fausses alertes. En théorie, un flux 100 % XP franchit 0,25 quand il occupe 46 % de la fenêtre, soit environ **91 appels** sur 200 (82 observés).

## Mesure 10 : surveillance en ligne

7 décembre 2026, heures UTC. 600 appels conformes puis 600 dérivés à 1 requête/s (`sorties/azure_rejeu.txt`, `surveillance/journal_azure.jsonl`, `sorties/psi_5min_azure.tsv`).

| Relevé | Valeur |
|---|---|
| Appel → apparition dans Log Analytics | environ 4 min 39 s (18:23:09 → 18:27:48) |
| Lignes exportées / appels envoyés | 1 201 / 1 201 (1 200 rejoués et 1 appel témoin) |
| PSI d'éclairage par 5 min, phase conforme | 0,0006 à 0,0042 |
| Début de la dérive | 18:33:26 |
| Première fenêtre de 5 min au-dessus du seuil | 18:35 (la fenêtre mixte de 18:30 reste à 0,058) |
| Délai d'alerte de `scripts/derive.py` sur le journal Azure | **97 inférences** |

Captures du tableau de bord (requêtes 2, 3 et 4) : `captures/tableau_*`. Les requêtes ont été exécutées dans Log Analytics **sans être épinglées** sur un tableau de bord partagé. Pour la lisibilité, les versions `_lisible` des requêtes 3 et 4 n'affichent que les courbes utiles (`project` ajouté).

**Question 5.6.** Le délai total additionne : (1) le temps d'accumuler assez d'appels dérivés (97 appels, soit environ 1 min 40 à 1 appel/s, bien plus pour un petit centre) ; (2) le délai d'ingestion dans Log Analytics (environ 4 min 30) ; (3) la fenêtre de 5 minutes du graphique ; (4) le temps qu'une personne ouvre le tableau de bord. Sans toucher au seuil, le dernier terme se réduit le plus : une règle d'alerte automatique évite d'attendre qu'on regarde.

## Mesure 12 : fin de séance (`sorties/azure_nettoyage.txt`)

| Contrôle | Observation |
|---|---|
| Ressources avant destruction | 3 : plan App Service, application web, espace Log Analytics |
| Attribution `AcrPull` | supprimée, aucune restante |
| `az group exists` sur le groupe de séance | `false` |
| Groupe du registre | toujours là, tags `1.0.0`, `2.0.0`, `2.1.0`, `s3-backup` |
| Conteneurs de la séance | aucun |
| Crédit restant et écart avec S4 | 27 € (relevé le 8 décembre), soit aucun écart visible avec le relevé du 7 décembre fait après S4 ; la facturation peut avoir du retard |

**Question 6.1.** Je n'ai pas épinglé de tableau de bord, je réponds donc sans l'avoir observé. Un tableau de bord partagé est une ressource distincte, hors du groupe de séance : il survivrait, mais ses graphiques n'auraient plus de source et n'afficheraient plus rien. Pour que la surveillance survive, il faut garder l'espace Log Analytics dans un groupe permanent (comme le registre), avec les requêtes et la référence.
