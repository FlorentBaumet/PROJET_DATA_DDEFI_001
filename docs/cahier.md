# Cahier des charges · Calanques Chaleur

## La question

Sur quelles heures du lendemain le responsable d'exploitation de la chaufferie hybride de Marseille doit-il programmer la bascule vers la chaudière électrique avant 9 h la veille pour capter les prix négatifs Day-Ahead, sans payer l'électricité plus cher que le gaz ?

## 1. La décision

Chaque matin avant 9 h 00 CET ($J-1$), pour caler le programme d'appel gaz et l'exploitation avant la clôture du marché Day-Ahead (12 h 00), le responsable d'exploitation décide pour chaque heure $h$ du lendemain ($J$) : **basculer sur la chaudière électrique d'appoint** ($P = 10\text{ MW}$, couplée à un ballon tampon d'eau chaude sanitaire/réseau et sous contrat indexé Spot Day-Ahead FR) ou **rester sur la chaudière gaz**.

En France, l'électricité livrée supporte des frais fixes d'acheminement et de fiscalité (accise industrielle ~20,5 à 25,8 €/MWh + TURPE HTA ~15 à 25 €/MWh, soit $c_{\text{réseau+taxes}} \approx 40\text{ €/MWh}$), du même ordre de grandeur que le coût marginal de la chaleur produite au gaz ($c_{\text{gaz}} \approx 40\text{ €/MWh}$ thermique, d'après les prix PEG/CRE 2024–2025). Les deux termes s'équilibrent : le point mort de bascule se situe donc autour de $P_{\text{Spot}} = 0\text{ €/MWh}$, et le gain ou la perte de la bascule sur une heure $h$ est directement proportionnel au prix Spot.

Les deux erreurs ont des coûts asymétriques, calibrés uniquement sur l'historique 2024 :
- **Basculer à tort** (heure finalement positive, Faux Positif) : l'électricité revient plus cher que le gaz, soit un surcoût moyen horaire $c_{\text{FP}} = P \times \overline{P}_{\text{pos}, 2024}$ *(à calculer sur 2024, ordre de grandeur ~550–600 €/h)*.
- **Rester au gaz à tort** (heure finalement négative, Faux Négatif) : on manque l'économie liée au prix négatif, soit $c_{\text{FN}} = P \times |\overline{P}_{\text{nég}, 2024}|$ *(à calculer sur 2024, ordre de grandeur ~100 €/h)*.

Le seuil de décision bayésien qui minimise le coût attendu est $t^* = \frac{c_{\text{FP}}}{c_{\text{FP}} + c_{\text{FN}}}$ *(ordre de grandeur ~0,80–0,85)*, validé avec la direction des opérations.

## 2. La cible

`negatif = 1` si le prix Day-Ahead France (zone FR) de l'heure $h$ du jour $J$ est strictement inférieur à $0\text{ €/MWh}$, et `0` sinon. Depuis le passage au pas de 15 minutes (1er octobre 2025, EPEX SPOT / SDAC), le prix horaire est défini comme la moyenne arithmétique de ses quatre quarts d'heure.

- **Horizon :** prédite à $J-1$ avant 9 h 00 CET pour les 24 heures de $J$.
- **Connue quand :** à $J-1$ vers 13 h 00 CET, lors de la publication des résultats du couplage Day-Ahead (strictement après la décision).
- **Ce que la cible ne capture pas :** l'amplitude du prix négatif ($-0,1\text{ €/MWh}$ et $-200\text{ €/MWh}$ comptent identiquement), les fluctuations du point mort réel autour de $0\text{ €/MWh}$ liées au cours du gaz (PEG) et aux plages horosaisonnières du TURPE, les contraintes physiques du ballon tampon et de démarrage/arrêt de la chaudière, ainsi qu'un quart d'heure négatif isolé dans une heure globalement positive.

## 3. La métrique

- **Métrique métier (décision) :** coût attendu par jour $C(t) = c_{\text{FP}} \cdot \text{FP} + c_{\text{FN}} \cdot \text{FN}$ évalué sur la validation (2025) au seuil $t^*$ (avec analyse de sensibilité à $\pm 20\,\%$ sur les coûts, et vérification complémentaire en euros réels aux prix horaires observés de 2025).
- **Seuil d'utilité :** le modèle est jugé utile s'il bat strictement la meilleure des deux références — « toujours rester au gaz » et « persistance $J-1$ » — sur le coût attendu en validation, tout en conservant un taux de bascules opérationnellement réaliste.
- **Métriques modèle (suivies en validation) :** PR-AUC (les heures négatives représentant ~4 à 6 % des heures, l'exactitude est écartée car « jamais négatif » atteint ~95 % sans aucun gain), Log-loss et Brier score (comparés au modèle constant $\pi(1-\pi)$), ainsi que la courbe de fiabilité pour vérifier la calibration requise par le seuil $t^*$.

## 4. Les garde-fous

- **Aucune fuite temporelle :** chaque variable porte son horodatage de publication ; un test automatisé dans `tests/` bloque l'entraînement si une donnée publiée après 9 h 00 CET à $J-1$ entre dans le modèle. Sont exclus : les prix de $J$, les réalisations consommation/production après 9 h 00 à $J-1$, ainsi que les prévisions officielles $J-1$ d'ENTSO-E publiées en fin de matinée ou à 18 h 00.
- **Audit des prévisions météo et des données réseau :** utilisation exclusive des prévisions Open-Meteo *Previous Runs* dont l'heure d'initialisation (`init time`) est antérieure à 9 h 00 CET à $J-1$ (`previous_day1`, ou bascule sur `previous_day2` pour toute heure où le run est plus tardif), et des séries ODRÉ éco2mix *temps réel* (jamais les données *définitives* consolidées a posteriori).
- **Coupe chronologique figée :** entraînement (y compris estimation de $c_{\text{FP}}, c_{\text{FN}}, t^*$, normalisation et calibration en *out-of-fold* temporel) sur 2024 uniquement ; validation sur 2025 ; jeu de test sur janvier–novembre 2026 scellé jusqu'à l'évaluation finale.
- **Données personnelles et sécurité opérationnelle :** aucune donnée personnelle (séries nationales agrégées uniquement). Le modèle produit une recommandation horaire ; la validation finale reste humaine (le responsable d'exploitation peut forcer le maintien au gaz à tout moment en cas de donnée manquante ou de contrainte technique). **Signataire :** la directrice des opérations de Calanques Chaleur, qui valide les coûts $c_{\text{FP}}, c_{\text{FN}}$ et dispose d'un droit d'arrêt immédiat.

## 5. Les données

- **Prix Day-Ahead France :** [ENTSO-E Transparency Platform](https://transparency.entsoe.eu) (API REST gratuite, usage académique sans republication). *Plan B public :* [SMARD](https://www.smard.de/en/downloadcenter/download-market-data) (Bundesnetzagentur, zone FR, licence CC BY 4.0).
- **Consommation et production par filière :** RTE éco2mix national temps réel via [ODRÉ](https://odre.opendatasoft.com) (Licence Ouverte Etalab 2.0), filtré avant 9 h 00 CET à $J-1$.
- **Météo prévue la veille :** [Open-Meteo Previous Runs API](https://open-meteo.com/en/docs/previous-runs-api) (licence CC BY 4.0) : rayonnement solaire, vent à 100 m et température sur une grille représentative en France, Allemagne et Espagne.
- **Période et volumétrie :** 1er janvier 2024 au 30 novembre 2026 (~25 500 lignes horaires normalisées en UTC), dont **352 heures négatives en 2024** et **513 en 2025** (bilans électriques RTE), le volume 2026 étant vérifié lors de l'EDA (sans lire le jeu de test pour la modélisation).
- **Ce qui manque :** absence d'archive *Previous Runs* sur Open-Meteo avant janvier 2024 (un seul cycle annuel complet en entraînement) ; pas d'historique horodaté avant 9 h des indisponibilités nucléaires ; valeurs manquantes ponctuelles sur l'API ENTSO-E à quantifier en EDA ; transition au pas 15 minutes le 1er octobre 2025 nécessitant une agrégation horaire homogène.

## 6. Le plan

- **Modèles :**
  - **Naïf :** « toujours rester au gaz » et persistance $J-1$ (basculer à l'heure $h$ si elle était négative à $J-1$, information connue depuis $J-2$ à 13 h 00).
  - **Meilleur (Jalon 2) :** régression logistique régularisée (L2, implémentée *from scratch* puis scikit-learn), calibrée, avec seuil bayésien $t^*$ et étude d'ablation pré-enregistrée.
  - **Lourd (Soutenance finale) :** **LightGBM** calibré (et, en extension si la complexité paie, comparaison avec un modèle séquentiel multi-horizon ou une prédiction directe du prix horaire).
- **Jalons :**
  - **Avant le 15 déc. 2026 (Jalon 1) :** cahier des charges validé, dépôt initialisé, e-mail envoyé.
  - **29 janv. 2027 (Jalon 2) :** pipeline reproductible (`make reproduce` + CI verte), EDA sans fuite, modèle naïf + régression logistique, note `BASELINE.md` et ablation pré-enregistrée.
  - **Veille de la soutenance (11–12 fév. 2027) :** modèle lourd (LightGBM), audit final sur le jeu de test 2026 scellé, `DECISIONS.md`, `AI_APPENDIX.md` et présentation.
- **Rôles (en rotation à chaque jalon) :**
  - Jalon 1 : *[Membre A]* Données, *[Membre B]* Modèle, *[Membre C]* Revue.
  - Jalon 2 : *[Membre B]* Données, *[Membre C]* Modèle, *[Membre A]* Revue.
  - Final : *[Membre C]* Données, *[Membre A]* Modèle, *[Membre B]* Revue.

## Qui nous sommes

### Le persona

**L'entreprise incarnée est Calanques Chaleur (équipe Data interne)**.
Nous incarnons l'équipe *Data & Optimisation* de Calanques Chaleur, opérateur d'un réseau de chaleur urbain à Marseille alimentant des logements collectifs, des équipements publics et des bâtiments tertiaires. Pour couvrir les besoins thermiques du réseau, l'entreprise exploite une chaufferie hybride associant une chaudière gaz principale et une chaudière électrique d'appoint de $10\text{ MW}$ couplée à un ballon tampon d'eau chaude, alimentée par un contrat d'électricité indexé sur le marché *Spot Day-Ahead* français.
Sur le plan économique, les frais fixes d'acheminement et la fiscalité électrique (TURPE HTA + accise industrielle, $\approx 40\text{ €/MWh}$) compensent le coût marginal de la chaleur produite au gaz ($\approx 40\text{ €/MWh}$ thermique) : l'électricité ne devient donc compétitive par rapport au gaz que lorsque le prix *Spot* passe sous **$0\text{ €/MWh}$** (C'est une hypothèse forte, mais elle nous permet de nous concentrer sur notre objectif principal, prédire les moments où le prix de l'électricité sera négatif.). Longtemps cantonnée au gaz en base, Calanques Chaleur souhaite désormais exploiter la multiplication des heures à prix négatifs en France (352 h en 2024, 513 h en 2025, amplifiées par l'essor du photovoltaïque et le passage au pas 15 minutes en octobre 2025) pour réduire sa facture énergétique et ses émissions, tout en évitant le risque financier majeur d'une chauffe électrique sur une heure à prix positif.

**Le client interne (interlocuteur opérationnel) — Le Responsable d'Exploitation de la Chaufferie :**
Notre interlocuteur opérationnel est le responsable d'exploitation de la chaufferie (*Julien*), qui pilote le planning énergétique du site. Chaque matin avant **9 h 00 CET ($J-1$)**, il doit arrêter le programme prévisionnel d'appel gaz et de fonctionnement des équipements pour le lendemain, en amont de la clôture des enchères *Day-Ahead* à 12 h 00.
Jusqu'ici, les bascules vers la chaudière électrique étaient décidées de manière empirique à partir des bulletins météo de la veille ou des prix de l'avant-veille, une méthode trop risquée au regard de la forte asymétrie entre le surcoût d'une bascule à tort ($c_{\text{FP}} \approx 550\text{–}600\text{ €/h}$) et le manque à gagner d'une occasion ratée ($c_{\text{FN}} \approx 100\text{ €/h}$). Il demande un outil de recommandation horaire fiable, automatisé et interprétable avant 9 h 00.

**La signataire (gouvernance et validation) — La Directrice des Opérations :**
Le déploiement de l'outil d'aide à la décision est validé par la directrice des opérations de Calanques Chaleur (Hélène). C'est elle qui arrête les hypothèses économiques de référence, supervise le respect des garde-fous d'exploitation (validation humaine finale et maintien au gaz par défaut en cas de donnée manquante ou d'indisponibilité technique) et dispose d'un droit d'arrêt immédiat sur le système.

### Les vraies personnes

Florent : étudiant ingénieur en dernière année à Centrale Méditerranée, en DDEFi, option Data. Il souhaite s'orienter vers un poste de Data Scientist ou d'ingénieur de recherche en IA, avec éventuellement la possibilité de poursuivre en thèse. Il aime le rugby, les jeux vidéo et les projets personnels autour de l'IA.

Nicola : étudiant ingénieur à Centrale Méditerranée en DDEFi, option Data, et également inscrit en parallèle au M2 Data Science de l'AMU. Il souhaite travailler dans le domaine de la Data Science. Il apprécie la randonnée, le football et, plus généralement, l'informatique et l'IA.

Alexandre : étudiant ingénieur à Centrale Méditerranée en DDEFi, option Data, et également inscrit en parallèle au M2 Data Science de l'AMU. Il souhaiterait s'orienter vers les métiers de la Data et de l'IA, idéalement en tant que Data Scientist en début de carrière, au sein d'un grand groupe du secteur énergétique (nucléaire ou énergies renouvelables). Ses principaux centres d'intérêt sont la littérature, la géopolitique et le football.
