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

**2. Spécifiez le chemin du fichier dans les paramètres :**

Une fois le fichier `prices.csv` rempli, vous devez spécifier son emplacement dans la configuration de gazpar2mqtt. Cela peut être fait de deux manières :

   - **Docker Compose :**

     Modifiez votre fichier `docker-compose.yml` et ajoutez la ligne suivante à la section `environment` :

     ```yaml
     PRICES_FILE: /chemin/vers/votre/prices.csv
     ```

     Remplacez `/chemin/vers/votre/prices.csv` par l'emplacement réel de votre fichier `prices.csv` sur votre système.

   - **Autonome (non recommandé) :**

     Modifiez le fichier `param.py` et mettez à jour la variable `PRICES_FILE` avec le chemin d'accès à votre fichier `prices.csv`.

**Remarques importantes :**

* Assurez-vous que le fichier `prices.csv` est accessible à l'utilisateur exécutant le script gazpar2mqtt.
* Les informations de prix dans le fichier permettent à gazpar2mqtt d'estimer vos coûts de gaz plus précisément en fonction de votre structure tarifaire spécifique.

En suivant ces étapes, vous pouvez utiliser gazpar2mqtt avec vos propres prix de l'énergie pour une analyse des coûts plus personnalisée de votre consommation de gaz.
