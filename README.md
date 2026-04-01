readme = """# 🚗 La fin du diesel : analyse de la transition énergétique du marché automobile français (2010–2025)

## Contexte

Analyse de la transformation structurelle du marché automobile français
sur 15 ans, de la domination du diesel à la montée en puissance du tout-électrique.
Source officielle : SDES / RSVERO – Ministère de la Transition Écologique (data.gouv.fr)
Licence Ouverte Etalab.

## Problématique

> Le diesel représentait 72% du marché en 2012.
> Il tombe sous 5% en 2024.
> L'électrique atteint 20% en 2025.
> Quels enseignements pour les constructeurs français face à l'échéance 2035 ?

## Conclusions clés

| Indicateur | Valeur |
|---|---|
| Part diesel 2012 | 72,4% |
| Part diesel 2024 | 4,8% |
| Perte diesel en 12 ans | −67 points |
| Part électrique 2019 | 1,9% |
| Part électrique 2025 | 19,9% |
| Croissance VE 2019→2025 | ×7 en 6 ans |

- Le diesel s'effondre de façon **structurelle et irréversible** depuis 2012
- L'électrique franchit le cap des **20% de part de marché en 2025**
- Les hybrides rechargeables jouent un rôle de **marche intermédiaire** (pic 2023, stabilisation)
- Les constructeurs français (Renault, Stellantis) tirent leur épingle du jeu
  grâce au bonus écologique conditionné à la fabrication européenne
- L'interdiction des thermiques neufs en UE dès **2035** impose une
  accélération massive de la transition

## Visualisations

![Mix motorisation France](outputs/01_mix_motorisation_france.png)
![Évolution des parts de marché](outputs/03_evolution_parts_motorisation.png)
![Part de marché électrique](outputs/02_part_marche_electrique.png)
![Volumes VE](outputs/04_volumes_ve_renault.png)

## Source des données

- **Fichier principal** : `statistiques_sdes_immatriculations_2025_france_entiere_donnees_v2.xlsx`
- **Producteur** : SDES, RSVERO – Ministère de la Transition Écologique
- **Données constructeurs** : estimations issues des rapports annuels publics
- **Licence** : Licence Ouverte Etalab

## Lancer le projet
```bash
git clone https://github.com/TON_USERNAME/transition-energetique-automobile-france.git
cd transition-energetique-automobile-france
pip install -r requirements.txt
python analyse_renault.py
```

## Stack technique

Python · Pandas · Matplotlib · Seaborn · OpenPyXL
"""

with open('/content/drive/MyDrive/transition-energetique-automobile-france/README.md',
          'w', encoding='utf-8') as f:
    f.write(readme)
print("✅ README créé")
