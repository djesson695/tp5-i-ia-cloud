# TP5 : optimiser le modèle et surveiller la dérive

DermaScan, module « Industrialisation de l'IA dans le Cloud » (YNOV, Master 2).

## À lire

| Document | Contenu |
|---|---|
| [JOURNAL.md](JOURNAL.md) | Seuils et critères fixés avant mesure |
| [MESURES.md](MESURES.md) | Export ONNX, image et charge |
| [SURVEILLANCE.md](SURVEILLANCE.md) | Détection de dérive |

## Dossiers

| Dossier | Contenu |
|---|---|
| `api-s5/` | API, Dockerfile et modèle ONNX |
| `scripts/` | Export, comparaison, rejeu, dérive et requêtes KQL |
| `surveillance/` | Journaux d'inférence et distribution de référence |
| `charge/` | Scénario Locust, résultats CSV (`csv/`) et rapports HTML (`rapports/`) |
| `sorties/` | Sorties brutes |
| `captures/` | Preuves d'exécution |

Les scripts se lancent depuis la racine, par exemple `python scripts/derive.py mesurer surveillance/reference_covariables.json surveillance/journal_azure.jsonl 200 0.25`. Les données ISIC et les poids PyTorch ne sont pas versionnés.
