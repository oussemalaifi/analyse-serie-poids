# Perte de poids : séparer le signal du bruit

Le poids varie au cours d'une même journée. Ce projet estime cette variation, la retire des mesures, puis évalue la perte réelle d'un sujet suivi pendant deux semaines.

![Évolution du poids corrigée des variations horaires](docs/poids-corrige.png)

## Méthode

1. **Phase 1** : 80 pesées à différentes heures, pour modéliser la variation journalière (LOESS)
2. **Correction** : cette variation est retirée des 15 mesures de la phase 2
3. **Phase 2** : régression linéaire sur le poids corrigé, puis sur la masse grasse

## Résultats

| Mesure | Estimation |
|---|---|
| Écart moyen entre 8 h et 20 h | +0,37 kg |
| Perte de poids | 0,163 kg par jour (R² = 0,72, p < 0,001) |
| Perte de masse grasse sur la période | 1,88 kg |

## Limites

Un seul sujet et 15 mesures en phase 2 : le résultat ne se généralise pas. La masse grasse varie beaucoup d'un jour à l'autre, et son estimation reste fragile.

## Lancer le projet

Ouvrir `Laifi_Oussama.Rmd` dans RStudio, avec `poids.xlsx` dans le même dossier. Le rendu est disponible dans `Laifi_Oussama.html`.

**Stack** : R, dplyr, ggplot2, lubridate, R Markdown
