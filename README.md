# Portfolio 3 — Qui sont les meilleurs clients d'une boutique ?

## Liens du projet
* **Tableau de bord interactif (Tableau Public)** : (https://public.tableau.com/authoring/portfolio3_17963941525810/Cohortesettauxderetention/Dashboard%201#1)
* **Données utilisées** :
  * [`clients_segments.csv`](./clients_segments.csv)
  * [`cohortes.csv`](./cohortes.csv)
  * [`ca_mensuel.csv`](./ca_mensuel.csv)
  * [`ca_heure.csv`](./ca_heure.csv)

---

## Ce que montre le tableau de bord
* **Indicateurs clés** : chiffre d'affaires total (environ 10,25 M€), nombre de clients uniques (4 334) et panier moyen (~518,30).
* **Évolution mensuelle** : une progression marquée en fin d'année (avec un pic autour de novembre à ~1,45 M€ et un mois de décembre 2011 incomplet).
* **Rétention par cohortes** : sur la cohorte `2010-12`, environ 30 à 40 % des clients reviennent acheter sur plusieurs mois, avec un pic notable à 50,30 % au 11e mois (novembre 2011).
* **Segments clients** : le segment *Fidèles actifs* concentre la grande majorité du chiffre d'affaires (environ 8 M€, soit près de 78 %), tandis que d'autres groupes comme *À réveiller* ou *Perdus* représentent un volume important de clients.
* **Chiffre d'affaires par jour et par heure** : permet de repérer les créneaux horaires et jours les plus actifs.

---

## Recommandations
1. **Relancer les nouveaux clients rapidement** : proposer une relance dans les 30 jours suivant la première commande afin de limiter la baisse de rétention observée dès le premier mois, et suivre la part de nouveaux clients qui repassent commande.
2. **Réactiver les clients « À réveiller »** : cibler les clients inactifs depuis 91 à 180 jours avant qu'ils ne basculent dans les *Perdus*, en mesurant le taux de retour après campagne (par rapport à un groupe témoin non relancé).
3. **Fidéliser les « Fidèles actifs »** : maintenir un suivi dédié et des avantages adaptés à ce segment qui porte l'essentiel du chiffre d'affaires, en surveillant le nombre de clients fidèles passant plus de 90 jours sans achat.

---

## Limites de l'analyse
* **Période incomplète** : l'historique couvre un peu plus d'un an avec un mois de décembre 2011 incomplet.
* **Achats sans identifiant client** : les lignes sans `id_client` sont exclues des analyses clients.
* **Annulations non rattachées** : les annulations ne sont pas directement reliées à la commande d'origine.
* **Profils mélangés** : grossistes et particuliers sont analysés ensemble alors que leurs comportements d'achat diffèrent.
* **Seuils et absence de coûts** : les règles de segmentation reposent sur des seuils choisis, et l'analyse porte sur le chiffre d'affaires sans données de coûts ni de marge.

