# Cahier des charges

## La question

Comment le responsable du trading court-terme d'un opérateur de stockage par batterie peut-il décider chaque matin avant 7 h 30 d'engager sa capacité en réserve primaire (FCR) ou de la réserver pour charger lors des épisodes de prix négatifs du lendemain sur le marché Day-Ahead français (zone FR), en prédisant les heures à prix négatifs avec une PR-AUC à maximiser et des probabilités calibrées générant un revenu net journalier supérieur aux stratégies de référence (toujours FCR et persistance) ?

## 1. La décision

Le système d'offres automatique, dont répond le responsable trading, arbitre chaque matin avant la clôture des enchères FCR (8 h 00 la veille) pour chaque créneau d'enchère du lendemain : engager la batterie en FCR, ou la garder libre pour se charger à prix négatif. Une batterie engagée en FCR n'est plus disponible pour se charger à la demande.

Pour un actif de référence stylisé (puissance $P = 10\text{ MW}$, capacité $E = 20\text{ MWh}$, rendement aller-retour $\eta = 0,90$), les deux erreurs ont les coûts suivants, calibrés uniquement sur le jeu d'entraînement 2024 :
- **Garder la batterie libre à tort** (aucune heure négative sur le créneau, Faux Positif) : la rémunération FCR du créneau est perdue, en supposant un gain nul hors prix négatifs :
  $$C_{\text{FP}} = P \times \text{Prix médian FCR}_{2024} \quad (\text{entre 400 et 600 € par créneau})$$
- **L'engager en FCR à tort** (au moins une heure négative sur le créneau, Faux Négatif) : on manque la charge rémunérée à prix négatif et la revente lors de la pointe du soir, net de la prime FCR perçue :
  $$C_{\text{FN}} = E \times \left(\eta \cdot \overline{P}_{\text{soir, 2024}} - \overline{P}_{\text{négatif, 2024}}\right) - C_{\text{FP}} \quad (\text{[À CALCULER SUR 2024] € par créneau})$$

La batterie est laissée libre dès que la probabilité prédite d'occurrence d'au moins une heure négative sur le créneau dépasse le seuil de décision bayésien :
$$p^* = \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}} \quad (\text{[À CALCULER SUR 2024]})$$

## 2. La cible

`negatif` = 1 si le prix Day-Ahead de la zone France pour l'heure $h$ du jour $J$ est strictement inférieur à $0\text{ €/MWh}$, et 0 sinon.
Depuis le passage au pas de 15 minutes (1er octobre 2025), le prix horaire est défini comme la moyenne arithmétique de ses quatre quarts d'heure. Un créneau FCR $B$ est considéré comme « négatif » s'il contient au moins une heure négative, avec une probabilité agrégée $\hat{p}_B = 1 - \prod_{h \in B}(1 - \hat{p}_h)$.

- **Horizon et disponibilité :** prédite la veille ($J-1$) à 7 h 30, avant la clôture FCR de 8 h 00 ; observée la veille vers 13 h 00, à la publication des résultats du couplage Day-Ahead (postérieure à la décision).
- **Ce que la cible ne capture pas :** l'amplitude des prix négatifs ($-0,01\text{ €/MWh}$ et $-400\text{ €/MWh}$ comptent identiquement), les opportunités sur les marchés infrajournaliers et d'équilibrage, ainsi qu'un quart d'heure négatif isolé dans une heure globalement positive.

## 3. La métrique

- **Métrique métier (décision) :** revenu net journalier de la batterie (en €/jour) sur le jeu de validation (2025), obtenu en appliquant la règle de décision $\hat{p}_B > p^*$ et les coûts unitaires fixés en section 1.
- **Seuil d'utilité :** le modèle est jugé utile s'il bat strictement la meilleure des deux règles de référence — « toujours engager en FCR » et « persistance » (ligne 6) — sur le revenu net journalier, tout en atteignant une **PR-AUC > 0,80** sur la prédiction horaire.
- **Métriques statistiques (calibration) :** Log-loss et Brier score sur les probabilités horaires, ainsi que la PR-AUC (la classe positive représentant ~5 % des heures, l'exactitude est écartée car un classifieur trivial « jamais négatif » atteint 95 % sans valeur économique). La calibration des probabilités est critique car l'optimalité du seuil $p^*$ suppose $\hat{p}_B \approx \mathbb{P}(Y_B = 1)$.

## 4. Les garde-fous

- **Prévention stricte des fuites de données :** chaque variable porte son horodatage de publication ; un test automatisé bloque l'entraînement si une donnée publiée après 7 h 30 la veille ($J-1$) entre dans le modèle. Sont donc exclus : les prix du jour $J$, la consommation et la production réalisées après 7 h 30 la veille, la prévision de consommation $J-1$ d'ENTSO-E (publiée jusqu'à 2 h avant la clôture Day-Ahead) et les prévisions éoliennes/solaires $J-1$ d'ENTSO-E (publiées jusqu'à 18 h 00 la veille).
- **Données météo et réseau :** utilisation exclusive des prévisions météo émises la veille (`*_previous_day1` d'Open-Meteo) et des données ODRÉ éco2mix *temps réel* disponibles à 7 h 30 (jamais les données *définitives* consolidées a posteriori).
- **Découpage chronologique strict :** entraînement sur 2024 (incluant l'estimation de $C_{\text{FP}}, C_{\text{FN}}, p^*$ et l'éventuelle recalibration des probabilités), validation sur 2025, et test final sur janvier à novembre 2026 lu une seule fois en fin de projet.
- **Confidentialité :** aucune donnée personnelle (uniquement des séries nationales agrégées et des prévisions météorologiques).
- **Gouvernance et repli :** le modèle génère automatiquement les offres chaque matin à 7 h 30. En cas de donnée manquante ou tardive, le système bascule sur la stratégie sûre « toujours FCR ». Chaque exécution est journalisée (horodatage, probabilités prédites, offre transmise). **Signataire :** la responsable des risques de marché, qui valide le seuil $p^*$ et dispose d'un arrêt d'urgence à tout moment.

## 5. Les données

- **Prix Day-Ahead France :** [ENTSO-E Transparency Platform](https://transparency.entsoe.eu) (API REST, jeton gratuit ; usage académique sans republication). *Plan B public :* [SMARD](https://www.smard.de/en/downloadcenter/download-market-data) (Bundesnetzagentur, zone FR, licence CC BY 4.0).
- **Consommation et production par filière :** RTE, données éco2mix nationales temps réel (consommation, nucléaire, éolien, solaire, hydraulique, soldes d'échanges) via [ODRÉ](https://odre.opendatasoft.com) (Licence Ouverte Etalab), filtrées à leur disponibilité avant 7 h 30 à $J-1$.
- **Météo prévue la veille :** [Open-Meteo Previous Runs API](https://open-meteo.com/en/docs/previous-runs-api), variables `*_previous_day1` (rayonnement solaire, vent à 100 m, température) sur une grille de points représentatifs des parcs éoliens/solaires français et frontaliers (Allemagne, Espagne). Disponible depuis janvier 2024 sous licence CC BY 4.0.
- **Prix FCR :** résultats des enchères de la coopération FCR sur [regelleistung.net](https://www.regelleistung.net) (ou ENTSO-E *Balancing*), utilisés uniquement pour calibrer $C_{\text{FP}}$ et évaluer la métrique métier.
- **Période et volumétrie :** du 1er janvier 2024 au 30 novembre 2026 (~25 500 heures normalisées en UTC pour gérer les changements d'heure), comptant plus de 1 250 heures négatives (352 en 2024, 513 en 2025, 407 au premier semestre 2026 selon RTE).
- **Limites et trous identifiés :** absence d'archive `previous_day1` sur Open-Meteo avant janvier 2024 (limitant l'historique à 3 ans) ; transition au pas 15 minutes le 1er octobre 2025 nécessitant une agrégation horaire homogène ; valeurs manquantes ponctuelles sur l'API ENTSO-E à quantifier lors de l'EDA ; modélisation simplifiée du vieillissement et des contraintes physiques de la batterie.

## 6. Le plan

Au 10/12/2026 notre plan prend la forme suivante :

- **Naïf :** double référence — stratégie « toujours FCR » et modèle de persistance (un créneau de $J$ est libéré si le même créneau à $J-1$ a enregistré au moins une heure négative, information connue depuis la veille à 13 h 00).
- **Meilleur (Machine Learning tabulaire) :** régression logistique régularisée (L2) et **LightGBM** calibré (*isotonic* ou *Platt scaling* sur 2024), exploitant les variables calendaires, la charge résiduelle prévue via la météo `previous_day1` (France et voisins) et les prix décalés, seuillés à $p^*$.
- **Lourd (Deep Learning) :** architecture séquentielle **GRU** ou **MLP résiduel multi-horizon** prenant conjointement l'historique récent et le profil météo prévu des 24 heures du lendemain pour prédire simultanément le vecteur des 24 probabilités horaires (capturant les corrélations intra-journalières entre heures consécutives).

## 7. Le personna

**L'entreprise incarnée Calanques Storage (équipe Quant & Data Science) :**
Nous incarnons l'équipe *Quantitative & Data Science* de **Calanques Storage**, un opérateur et agrégateur indépendant de systèmes de stockage par batterie (BESS) en France métropolitaine, exploitant un portefeuille d'actifs lithium-ion (LFP) raccordés au réseau de transport RTE (modélisé ici à travers une unité standard de $10\text{ MW} / 20\text{ MWh}$, rendement aller-retour $\eta = 88\,\%$).
Jusqu'en 2023, la stratégie historique de Calanques Storage consistait à allouer 100 % de sa capacité à la réserve primaire (FCR), qui assurait une rente stable. Mais l'arrivée massive de nouvelles batteries sur le réseau français entre 2024 et 2026 a comprimé les prix de la FCR, tandis que l'essor du photovoltaïque en France et les exports renouvelables allemands et espagnols ont multiplié les épisodes de prix négatifs sur le marché *Day-Ahead* (accentués par le passage au pas 15 minutes en octobre 2025). L'entreprise cherche donc à basculer vers un arbitrage dynamique quotidien entre sécurité FCR et captation des prix négatifs.

**Demande interne (contrepartie opérationnelle)  Le Desk Trading Court-Terme :**
La demande interne vient du **responsable du trading court-terme** (Thomas) et son équipe d'opérateurs algorithmiques, qui pilotent les automates d'enchères sur les plateformes de la coopération FCR (*regelleistung.net* / RTE) et sur EPEX SPOT. Aujourd'hui, le desk arbitre manuellement vers 7 h 15 chaque matin en croisant des bulletins météo et son intuition pour décider s'il retire une tranche de capacité de l'enchère FCR de 8 h 00, une méthode non reproductible qui génère soit des manques à gagner lors des épisodes négatifs non anticipés, soit des pertes sèches de primes FCR. Le desk demande un outil automatisé, explicable et intégré à son pipeline pré-enchères à 7 h 30.

## 8. Les vraies personnes

Florent : étudiant ingénieur en dernière année à Centrale Méditerranée, en DDEFi, option Data. Il souhaite s'orienter vers un poste de Data Scientist ou d'ingénieur de recherche en IA, avec éventuellement la possibilité de poursuivre en thèse. Il aime le rugby, les jeux vidéo et les projets personnels autour de l'IA.

Nicola : étudiant ingénieur à Centrale Méditerranée en DDEFi, option Data, et également inscrit en parallèle au M2 Data Science de l'AMU. Il souhaite travailler dans le domaine de la Data Science. Il apprécie la randonnée, le football et, plus généralement, l'informatique et l'IA.

Alexandre : étudiant ingénieur à Centrale Méditerranée en DDEFi, option Data, et également inscrit en parallèle au M2 Data Science de l'AMU. Il souhaiterait s'orienter vers les métiers de la Data et de l'IA, idéalement en tant que Data Scientist en début de carrière, au sein d'un grand groupe du secteur énergétique (nucléaire ou énergies renouvelables). Ses principaux centres d'intérêt sont la littérature, la géopolitique et le football.