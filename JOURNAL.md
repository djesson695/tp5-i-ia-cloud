# Journal, séance 5

## Tableau de décisions

Fixé le 07/12/2026 à 18:49, avant tout export et toute mesure.

| Décision | Valeur | Raison |
|---|---|---|
| Suffixe | `djabou` | identique à S1 |
| Rappel minimal d'une variante, au seuil servi | 0,89 | rappel cible de 0,90, à une lésion près sur 59 (la lésion posée sur le seuil, question 4.1 de S4) |
| Écart max. de probabilité pour « le même modèle » (ONNX / PyTorch) | 1e-5 | tolérance de concordance de S4 |
| Décisions changées max. pour garder la même famille de version | 1 | seule la lésion posée exactement sur le seuil peut basculer par arrondi |
| Covariable surveillée en priorité | `tbp_tile_type` | le risque annoncé : un centre en lumière polarisée seule |
| Statistique de dérive | PSI | celle de `scripts/derive.py` |
| Seuil d'alerte du PSI | 0,25 | convention usuelle d'un changement important |
| Seuil de surveillance du PSI | 0,10 | convention usuelle d'un changement modéré |
| Fenêtre glissante | 200 inférences | compromis entre délai et bruit |
| Levier de dérive provoquée | `eclairage` (second : `age`) | le scénario du centre partenaire |

**Question 0.1.** Un seuil choisi après coup s'ajusterait, même sans le vouloir, à ce que montrent les courbes : juste au-dessus du bruit observé, ou juste sous le pic qu'on veut voir signalé. La détection paraîtrait bonne par construction.

**Question 0.2.** La quantization ne protège que la vitesse et le coût ; la surveillance protège les patients, en disant quand les réponses ne sont plus fiables.
