# Mesures, séance 5 (mesures 1 à 6 et 11, questions 1.1 à 4.7 et 5.7)

## Environnement

Mon Mac est en macOS 13 : `torch 2.14.1` et `onnxruntime 1.31.0` ne s'y installent pas. L'export et la comparaison des variantes ont donc été faits dans un conteneur Linux arm64 (natif, non émulé) avec les versions exactes de l'énoncé.

## Partie 1

### Mesure 1 : point de départ (S4)

| Grandeur | Valeur |
|---|---|
| Empreinte de `modele.pt` identique à `sha256_poids` | oui (`a768d76615aff682`) |
| Taille du modèle | 44,8 Mo |
| Taille de l'image `2.0.0` | 1,08 Go |
| Démarrage jusqu'au premier 200 | 31,9 s (44,5 s hors ligne) |
| Mémoire au repos | 467 Mio |
| Latence locale p50 / p95 (amd64 émulé) | 3 654 / 3 833 ms |
| Mesure 19, 20 utilisateurs sur B1 | p50 130 ms, p95 970 ms, processeur 52 % |
| Mesure 20, part de `3D: white` | manifeste 55,23 %, archive 52,73 % |

**Question 1.1.** PyTorch et ONNX Runtime répartissent le calcul sur tous les cœurs du portable, chacun à sa façon. Le plus rapide à huit fils peut être le plus lent à un seul, qui est la situation du B1.

**Question 1.2.** Au premier appel, la mémoire de travail est allouée et les noyaux de calcul sont préparés ou optimisés (les caches sont aussi froids). Cela ne se reproduit plus ensuite.

## Partie 2

### Mesure 2 : export

| Relevé | Valeur |
|---|---|
| `modele.onnx` / `modele.pt` | 44,8 Mo / 44,8 Mo |
| Écart maximal de logit (lot de 4) | 5,7e-06 |
| Second export, même empreinte | oui (trois exports identiques) |
| Empreinte de `modele.onnx` | `7afed83e0a797861` |

Le tout premier passage a affiché une `FileNotFoundError` après le contrôle de parité ; elle ne s'est pas reproduite (`sorties/export.txt`).

**Question 2.1.** Sans `eval()`, le réseau serait exporté en mode entraînement : les couches **BatchNorm** utiliseraient les statistiques du lot au lieu de leurs statistiques apprises. Le logit différerait nettement de celui de PyTorch, et l'écart l'aurait montré.

**Question 2.2.** `check_model` vérifie que le fichier est un graphe ONNX bien formé (opérateurs, types, formes). L'assertion vérifie qu'il **calcule la même chose** que le réseau.

**Question 2.3.** Fixer 3 × 128 × 128 garantit la taille sur laquelle le modèle a été entraîné et validé. Une image de 300 px est redimensionnée en 128 × 128 par l'API avant le calcul.

## Partie 3

### Mesure 3 : trois variantes (arm64 natif, 1 fil, `sorties/comparaison.txt`)

| Variante | Taille (Mo) | p50 (ms) | p95 (ms) | Proba de contrôle | Rappel | Alertes | ROC-AUC | Écart max de proba | Décisions changées |
|---|---|---|---|---|---|---|---|---|---|
| PyTorch | 44,8 | 36,4 | 53,9 | 0,068066 | 0,8983 | 326 | 0,9027 | 0 | 0 |
| ONNX | 44,8 | 24,4 | 26,4 | 0,068065 | 0,8983 | 326 | 0,9027 | 4e-06 | 0 |
| ONNX int8 | 11,3 | 10,1 | 10,6 | 0,114223 | 0,9153 | 334 | 0,9034 | 0,21 | 34 |

### Mesure 4 : ce que change l'int8

| Relevé | Valeur |
|---|---|
| Vers `a_examiner` / vers `surveillance` | 21 / 13 |
| Malignes parmi les décisions changées | 1 |
| Rapport int8 / PyTorch : médiane, min, max | 1,10 / 0,30 / 5,22 |

**Question 3.1.** Oui : 53 malignes sur 59 ici (0,898) contre 54 dans le meta (0,915). La lésion `ISIC_1480614` est à 3e-09 sous le seuil : le seuil étant le score d'une lésion (question 4.1 de S4), un changement d'environnement suffit à la faire basculer. Une variante se juge sur les **décisions changées**, pas sur le seul rappel.

**Question 3.2.** Oui sur mon poste (24 contre 36 ms). Cela ne prouve rien pour le B1 : processeur arm64 contre x86, jeux d'instructions différents. Le gain acquis dans tous les cas : plus besoin d'installer PyTorch, donc une image bien plus petite.

**Question 3.3.** L'int8 est **refusé** : 34 décisions changées pour 1 autorisée, écart de probabilité de 0,21. Son rappel passe le critère, ce qui ne suffit pas. Ce serait un autre modèle que 2.0.0.

| Décision de déploiement | Valeur |
|---|---|
| Variante déployée | ONNX float32 |
| Version servie | **2.1.0** (même calcul que 2.0.0, nouveau moteur) |

**Question 3.4.** Il faudrait réévaluer la variante sur des données indépendantes (et rechoisir le seuil), puis la faire valider cliniquement avant tout usage. J'ai fait aujourd'hui une partie de la première : la comparaison sur la validation.

## Partie 4

**Question 4.1.** (1) ONNX Runtime remplace PyTorch. (2) Quatre covariables facultatives, contrôlées. (3) Une ligne JSON par inférence sur la sortie standard. (4) `/model/info` ajoute le format, le fichier servi, son empreinte et les covariables acceptées.

**Question 4.2.** Contre l'API tabulaire : on surveillerait un autre modèle que celui qui répond. Contre une statistique d'image : elle signale un changement sans dire quelle population change. Faiblesse des champs facultatifs : c'est le poste de consultation qui les fournit ; s'il se trompe, la surveillance est faussée, et s'il les omet, elle devient aveugle (d'où le suivi du taux d'absence).

**Question 4.3.** Une absence est un cas normal, comptée à part. Une modalité inconnue créerait une catégorie fantôme dans le tableau de bord et révèle une erreur du client : mieux vaut la refuser.

**Question 4.4.** App Service collecte déjà la sortie standard et l'envoie à Log Analytics (partie 4.3), sans code. Un SDK ajouterait des dépendances, donc des CVE possibles.

**Question 4.5.** Un `chown -R /app` après `COPY model/` recopierait le modèle dans une couche supplémentaire (environ 45 Mo de plus). Son absence ne casse rien : l'application ne fait que lire des fichiers lisibles par tous.

**Question 4.6.** `*.pt` ne vise que la racine du contexte ; `**/*.pt` vise aussi `model/modele.pt`. Avec `*.csv` seul, `model/manifeste_echantillon.csv` (avec des identifiants de patients) pourrait entrer dans l'image.

### Écarts avec le Dockerfile fourni

La base figée par digest datait du 16/11. Au 07/12, le scan y trouve 16 CVE distinctes dans 7 paquets (openssl, glibc) : `captures/docker_scout_cves_base_fournie.txt`. J'ai remplacé le digest par celui du jour dans `api-s5/Dockerfile` (l'original est conservé sous `api-s5/Dockerfile.fourni`).

### Mesure 5 : image S5

| Relevé | Valeur |
|---|---|
| `docker scout cves --exit-code` | code 0, 0 C / 0 H / 0 M / 0 L |
| Construction | 95 s |
| Probabilité de contrôle servie | 0,068065, identique à la mesure 3 (écart 0) |
| `sha256_fichier_servi` égal à celui de la variante | oui |
| `IP_0000001` en clair dans le journal | non |

Ligne de journal d'un appel avec covariables :

```json
{"ts": "2026-12-07T18:00:43.415Z", "request_id": "7cbc9f44-98f0-44f8-8afd-14bfa45baf90", "model_version": "2.1.0", "image_digest": null, "patient_ref": "0ab979e73f5c5f22", "probabilite_maligne": 0.068065, "seuil_applique": 0.00038182637560628586, "rappel_cible": 0.9, "decision": "a_examiner", "covariables": {"age_tranche": "60-69", "sex": "male", "anatom_site_general": null, "tbp_tile_type": "3D: white"}, "inference_ms": 3231.3, "http_status": 200, "input_schema_version": "2.0", "env": "local"}
```

### Mesure 6 : S4 / S5 sur mon poste (amd64 émulé)

| Grandeur | S4 | S5 |
|---|---|---|
| Taille de l'image | 1,08 Go | 281 Mo |
| Taille du modèle | 44,8 Mo | 44,8 Mo |
| Démarrage hors ligne | 44,5 s | 6,8 s |
| Mémoire au repos | 467 Mio | 285 Mio |
| Latence p50 / p95, 50 appels | 3 654 / 3 833 ms | 3 036 / 3 148 ms |
| `--cpus 1`, 1 fil | | 3 038 / 3 306 ms |
| `--cpus 1`, `ORT_THREADS=8` | | 7 690 / 8 297 ms |

**Question 4.7.** Huit fils se disputent un seul processeur : les changements de contexte et le bridage du quota rendent l'appel 2,5 fois plus lent. D'où le fil unique par défaut. Ce réglage compte pour tout déploiement sous quota de processeur : instances de conteneur et Kubernetes du projet.

## Partie 5

### Mesure 11 : S4 / S5 sur B1, mêmes paliers

Ligne `Aggregated`, 3 minutes par palier, aucun échec, même conteneur du début à la fin.

| Palier | S4 : débit, p50, p95 | S5 : débit, p50, p95 | S5 : processeur max |
|---|---|---|---|
| 1 (10 utilisateurs) | 2,45 req/s, 120 ms, 340 ms | 2,50 req/s, 74 ms, 250 ms | 38 % |
| 2 (20 utilisateurs) | 4,60 req/s, 130 ms, 970 ms | 4,80 req/s, 77 ms, 360 ms | 46 % |

Mémoire du plan : 70 à 74 % (81 % en S4). Le rapport `captures/s5-palier2-rapport-test-charge.pdf` correspond au palier 2.

**Question 5.7.** Pas tout à fait. L'engagement de S3 était « jusqu'à 10 utilisateurs, 95 % des prédictions en moins de 230 ms » : S5 mesure un p95 de 260 ms sur `/predict` (370 ms en S4). Tout le gain vient du moteur ONNX Runtime et de l'image plus légère, puisque l'int8 n'a pas été retenu (mesure 3 : 36 → 24 ms par inférence en natif).
