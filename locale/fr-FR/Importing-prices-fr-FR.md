## Gazpar2mqtt et prix de l'énergie personnalisés

Gazpar2mqtt vous permet d'intégrer vos propres prix de l'énergie pour des estimations de coûts plus précises. Voici comment procéder :

**1. Préparez le fichier prices.csv :**

* Téléchargez le fichier d'exemple `prices.csv` fourni par gazpar2mqtt.
* Remplissez les informations suivantes pour chaque ligne :
    * `PCE` : Votre identifiant PCE (trouvé sur le site Web de GRDF).
    * `startDate` : Date de début du prix (format AAAA-MM-JJ).
    * `endDate` : Date de fin du prix (format AAAA-MM-JJ). Utilisez "2999-12-31" pour la dernière entrée.
    * `kwhPrice` : Prix par kWh (TVA et taxe énergétique française incluses).
    * `fixPrice` : Prix fixe journalier (par exemple, frais d'abonnement auprès de votre fournisseur de gaz, TVA incluse).

Voici un exemple :

```
pce;startDate;endDate;kwhPrice;fixPrice
XXXX;2019-11-28;2020-12-27;0.03713;0.25
XXXX;2020-12-28;2021-01-25;0.03472;0.30
XXXX;2021-01-26;2999-12-31;0.03733;0.35
```

## Important: chemin vers le fichier prices.csv
Poour docker/container: placez le dans le dossier définié pour /data (même endroit de votre bdd gazpar2mqtt.sqlite)
Pour HAOS: placez le dans le dossier confg/gazpar_2_mqtt (même endroit de votre config.yaml)
