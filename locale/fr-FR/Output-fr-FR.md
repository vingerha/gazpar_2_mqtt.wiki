## 1. MQTT

### Mesures

Dernières mesures :

| Rubrique                        | Description |
|------------------------------|--------------|
| gazpar/PCE/last/index        | Index de gaz en m3 de la dernière mesure |
| gazpar/PCE/last/date              | Date de la dernière mesure |
| gazpar/PCE/last/energy            | Consommation de gaz en kWh de la dernière mesure |
| gazpar/PCE/last/gas               | Consommation de gaz en m3 de la dernière mesure  |
| gazpar/PCE/last/conversion_factor | Facteur de conversion en kWh/m3 de la dernière mesure  |

Mesures publiées :

| Rubrique                                  | Description                                               |
|----------------------------------------|-----------------------------------------------------------|
| gazpar/PCE/published/index             | Index de gaz en m3 de la dernière mesure publiée             |
| gazpar/PCE/published/start_date        | Date de début de la période de la dernière mesure publiée    |
| gazpar/PCE/published/end_date          | Date de fin de la période de la dernière mesure publiée                                   |
| gazpar/PCE/published/energy            | Consommation de gaz en kWh de la dernière mesure publiée      |
| gazpar/PCE/published/gas               | Consommation de gaz en m3 de la dernière mesure publiée       |
| gazpar/PCE/published/conversion_factor | Facteur de conversion en kWh/m3 de la dernière mesure publiée |


Mesures calculées sur le calendrier :

| Rubrique | Description |
| --- | --- |
| gazpar/PCE/histo/current_year_gas | Consommation de gaz en m3 de l'année en cours |
| gazpar/PCE/histo/previous_year_gas | Consommation de gaz en m3 de l'année précédente |
| gazpar/PCE/histo/current_month_gas | Consommation de gaz en m3 du mois en cours |
| gazpar/PCE/histo/previous_month_gas | Consommation de gaz en m3 du mois précédent |
| gazpar/PCE/histo/current_month_previous_year_gas | Consommation de gaz en m3 du mois en cours, il y a 1 an |
| gazpar/PCE/histo/current_week_gas | Consommation de gaz en m3 de la semaine en cours |
| gazpar/PCE/histo/previous_week_gas | Consommation de gaz en m3 de la semaine précédente |
| gazpar/PCE/histo/current_week_previous_year | Consommation de gaz en m3 de la semaine en cours, il y a 1 an |
| gazpar/PCE/histo/day-1_gas | Consommation de gaz en m3, il y a 1 jour |
| gazpar/PCE/histo/day-2_gas | Consommation de gaz en m3, il y a 2 jours |
| gazpar/PCE/histo/day-3_gas | Consommation de gaz en m3, il y a 3 jours |
| gazpar/PCE/histo/day-4_gas | Consommation de gaz en m3, il y a 4 jours |
| gazpar/PCE/histo/day-5_gas | Consommation de gaz en m3, il y a 5 jours |
| gazpar/PCE/histo/day-6_gas | Consommation de gaz en m3, il y a 6 jours |
| gazpar/PCE/histo/day-7_gas | Consommation de gaz en m3, il y a 7 jours |

Mesures calculées sur des périodes glissantes :

| Rubrique | Description |
| --- | --- |
| gazpar/PCE/histo/rolling_year_gas | Consommation de gaz en m3 sur 1 an glissant |
| gazpar/PCE/histo/rolling_year_last_year_gas | Consommation de gaz en m3 sur 1 an glissant, il y a 1 an |
| gazpar/PCE/histo/rolling_month_gas | Consommation de gaz en m3 sur 1 mois glissant |
| gazpar/PCE/histo/rolling_month_last_month_gas | Consommation de gaz en m3 sur 1 mois glissant, il y a 1 mois |
| gazpar/PCE/histo/rolling_month_last_year_gas | Consommation de gaz en m3 sur 1 mois glissant, il y a 1 an |
| gazpar/PCE/histo/rolling_month_last_2_year_gas | Consommation de gaz en m3 sur 1 mois glissant, il y a 2 ans |
| gazpar/PCE/histo/rolling_week_gas | Consommation de gaz en m3 sur 1 semaine glissante |
| gazpar/PCE/histo/rolling_week_last_week_gas | Consommation de gaz en m3 sur 1 semaine glissante, il y a 1 semaine |
| gazpar/PCE/histo/rolling_week_last_year_gas | Consommation de gaz en m3 sur 1 semaine glissante, il y a 1 an |
| gazpar/PCE/histo/rolling_week_last_2_year_gas | Consommation de gaz en m3 sur 1 semaine glissante, il y a 2 ans |

Mesures calculées sur des seuils :

| Rubrique | Description |
| --- | --- |
| gazpar/PCE/thresold/current_month_thresold | Seuil en kWh du mois en cours |
| gazpar/PCE/thresold/current_month_thresold_percentage | Pourcentage de la consommation d'énergie et du seuil du mois en cours |
| gazpar/PCE/thresold/current_month_thresold_problem | Avertissement lorsque la consommation d'énergie est supérieure à 80% du seuil du mois en cours |
| gazpar/PCE/thresold/previous_month_thresold | Seuil en kWh du mois précédent |
| gazpar/PCE/thresold/previous_month_thresold_percentage | Pourcentage de la consommation d'énergie et du seuil du mois précédent |
| gazpar/PCE/thresold/previous_month_thresold_problem | Avertissement lorsque la consommation d'énergie est supérieure à 80% du seuil du mois précédent |

Remarque : le pourcentage de seuil peut être modifié dans la variable d'environnement

### Statut

| Rubrique | Description |
| --- | --- |
| gazpar/PCE/status/date | Date et heure de la dernière exécution de gazpar2mqtt |
| gazpar/PCE/status/value | Dernier état d'exécution de gazpar2mqtt (ON ou OFF) |

## 2. Home Assistant (mode découverte)

Config:
```
HASS_DISCOVERY = True (ou : pour dockercompose)
HASS_PREFIX = homeassistant
HASS_DEVICE_NAME = gazpar
```

Gazpar2mqtt fournit des appareils compatibles MQTT pour Home Assistant. La fonction de découverte permet d'utiliser des appareils MQTT avec un minimum de configuration.

Vous pouvez consulter la documentation officielle de Home Assistant sur la découverte MQTT : [Documentation Home Assistant Mqtt discovery](https://www.home-assistant.io/docs/mqtt/discovery/).
![image](https://github.com/vingerha/gazpar_2_mqtt/assets/44190435/830d1644-5cd2-4b49-8250-1ee557312ca0)


### Appareil

| Nom de l'appareil | ID de l'appareil | Modèle | Fabricant |
|---|---|---|---|
| gazpar | gazpar_PCE | PCE | GRDF |

Remarque : vous pouvez remplacer le nom d'appareil par défaut "gazpar" en modifiant le paramètre associé.

### Liste des entités

Entités de dernière mesure informative :

| Nom de l'entité | Composant | Classe d'appareil | Description |
|---|---|---|---|
| gazpar_PCE_index | Capteur | Gaz | Index de gaz en m3 de la dernière mesure |
| gazpar_PCE_gas | Capteur | Gaz | Consommation de gaz en m3 de la dernière mesure |
| gazpar_PCE_energy | Capteur | Énergie | Consommation de gaz en kWh de la dernière mesure |
| gazpar_PCE_consumption_date | Capteur | Date | Date de la dernière mesure |
| gazpar_PCE_connectivity | Capteur binaire | Connectivité | Capteur binaire indiquant si la dernière instruction gazpar a réussi (ON) ou échoué (OFF) |

Entités de dernière mesure publiée :

| Nom de l'entité | Composant | Classe d'appareil | Description |
|---|---|---|---|
| gazpar_PCE_published_index | Capteur | Gaz | Index de gaz en m3 de la dernière mesure publiée |
| gazpar_PCE_published_gas | Capteur | Gaz | Consommation de gaz en m3 de la dernière mesure publiée |
| gazpar_PCE_published_energy | Capteur | Énergie | Consommation de gaz en kWh de la dernière mesure publiée |
| gazpar_PCE_published_consumption_start_date | Capteur | Date | Date de début de la dernière période de consommation publiée |
| gazpar_PCE_published_consumption_end_date | Capteur | Date | Date de fin de la dernière période de consommation publiée |

Entités de mesure de calendrier :

| Nom de l'entité | Composant | Classe d'appareil | Description |
|---|---|---|---|
| gazpar_PCE_current_year_gas | Capteur | Gaz | Consommation de gaz en m3 de l'année en cours |
| gazpar_PCE_previous_year_gas | Capteur | Gaz | Consommation de gaz en m3 de l'année précédente |
| gazpar_PCE_previous_2_year_gas | Capteur | Gaz | Consommation de gaz en m3 des 2 années précédentes |
| gazpar_PCE_current_month_gas | Capteur | Gaz | Consommation de gaz en m3 du mois en cours |
| gazpar_PCE_previous_month_gas | Capteur | Gaz | Consommation de gaz en m3 du mois précédent |
| gazpar_PCE_current_month_last_year_gas | Capteur | Gaz | Consommation de gaz en m3 du mois en cours, il y a 1 an |
| gazpar_PCE_current_week_gas | Capteur | Gaz | Consommation de gaz en m3 de la semaine en cours |
| gazpar_PCE_previous_week_gas | Capteur | Gaz | Consommation de gaz en m3 de la semaine précédente |
| gazpar_PCE_current_week_last_year_gas | Capteur | Gaz | Consommation de gaz en m3 de la semaine en cours, il y a 1 an |
| gazpar_PCE_day_1_gas | Sensor | Gaz | Consommation de gaz en m3 du jour -1 |
| gazpar_PCE_day_x_gas | Sensor | Gaz | Consommation de gaz en m3 du jour -x (x=2,3..7) |
| gazpar_PCE_day_1_gas_gross | Sensor | Gaz | Consommation gross de gaz en m3 du jour -1 |
| gazpar_PCE_day_x_gas_gross | Sensor | Gaz | Consommation gross de gaz en m3 du jour -x (x=2,3..7) |


Entités de mesure à fenêtre mobile :

| Nom de l'entité | Composant | Classe d'appareil | Description |
|---|---|---|---|
| gazpar_PCE_rolling_year_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 an glissant |
| gazpar_PCE_rolling_year_last_year_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 an glissant, il y a 1 an |
| gazpar_PCE_rolling_rolling_month_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 mois glissant |
| gazpar_PCE_rolling_month_last_month_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 mois glissant, il y a 1 mois |
| gazpar_PCE_rolling_month_last_year_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 mois glissant, il y a 1 an |
| gazpar_PCE_rolling_month_last_2_year_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 mois glissant, il y a 2 ans |
| gazpar_PCE_rolling_rolling_week_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 semaine glissante |
| gazpar_PCE_rolling_week_last_week_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 semaine glissante, il y a 1 semaine |
| gazpar_PCE_rolling_week_last_year_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 semaine glissante, il y a 1 an |
| gazpar_PCE_rolling_week_last_2_year_gas | Capteur | Gaz | Consommation de gaz en m3 sur 1 semaine glissante, il y a 2 ans |

Entités de mesure de seuil calculées :

| Nom de l'entité | Composant | Classe d'appareil | Description |
|---|---|---|---|
| gazpar_PCE_current_month_thresold | Capteur | Énergie | Seuil en kWh du mois en cours |
| gazpar_PCE_current_month_thresold | Capteur | Aucun | Pourcentage de la consommation d'énergie et du seuil du mois en cours |
| gazpar_PCE_current_month_thresold | Capteur binaire | Problème | Avertissement lorsque la consommation d'énergie est supérieure à 80% du seuil du mois en cours |
| gazpar_PCE_previous_month_thresold | Capteur | Énergie | Seuil en kWh du mois précédent |
| gazpar_PCE_previous_month_thresold | Capteur | Aucun | Pourcentage de la consommation d'énergie et du seuil du mois précédent |
| gazpar_PCE_previous_month_thresold | Capteur binaire | Problème | Avertissement lorsque la consommation d'énergie est supérieure à 80% du seuil du mois précédent |

Remarque : le pourcentage de seuil peut être modifié dans la variable d'environnement.

## 3. InfluxDb

Vous pouvez activer l'exportation de données vers votre base de données InfluxDb v2. InfluxDb v1 n'est actuellement pas pris en charge.
Si vous rencontrez des problèmes de connexion, essayez d'ajouter ceci à la section de service dans docker-compose.yml :

```
network_mode = "host"
```

### 3b. Grafana (pas encore testé)

Exemple de tableau de bord Grafana utilisant InfluxDb v2 et les mesures gazpar2mqtt :
<img src="res/grafana_sample.png?raw=true" width="70%">

Pour intégrer ce tableau de bord dans Grafana, copiez/collez le contenu du fichier [grafana_sample.json](https://github.com/vingerha/gazpar_2_mqtt/blob/main/sample/grafana_sample.json).

## 4. Statistiques à long terme

Pour utiliser les statistiques à long terme, vous devez utiliser les paramètres appropriés dans docker-compose.yml (ou param.py).
Créez un jeton d'accès à long terme dans HA et utilisez-le.

Parmêtres nécessaires (webservice)
Pour docker / container: dans votre docker-compose.yaml
```
HASS_LTS: True
HASS_LTS_HOST: "http://192.168.x.y:8123"
HASS_LTS_TOKEN: 98724kjhawelkj....etc. (utilisez Jeton d'accès longue durée)
```

Pour HAOS, dans le fichier config.yaml, dossier /config/gazpar_2_mqtt 
```
HASS_LTS=True
HASS_LTS_HOST="http://homeassistant.local:8123"
HASS_LTS_TOKEN=98724kjhawelkj....etc. (utilisez Jeton d'accès longue durée)
```

Statistiques générés pur les chiffres 'journalier':
| Nom | Contien|
| ---| ---| 
| gazpar:[device]_[pce-alias]_consumption_stat | journalier en m3|
| gazpar:|s[device]_[pce-alias]_consumption_kwh_stat | journalier en kWh|
| gazpar:[device]_[pce-alias]_consumption_cost_stat | coût journalier|

Statistiques générés pour les chiffres 'publiés' ( périodiqeus):
| Nom | Contien|
| ---| ---| 
|gazpar:[device]_[pce-alias]_consumption_pub_stat | périodiques en m3|
|gazpar:[device]_[pce-alias]_consumption_kwh_pub_stat | périodiques en kWh|
|gazpar:[device]_[pce-alias]_consumption_cost_pub_stat | coût périodique|

Vous pouvez ajouter ces capteurs à votre tableau d'Energie selon vos intérêts

Il faut ignorer l'erreur ou avertissement. Gazpar_2_MQTT fournisse des sensors factice qui répresentent les statistiques long terme. Ces sensors ne doivent pas générer des statistiques eu même. La seule option fourni par HA est state_classe "measurement" mais il reste une petite inconsistence au nibeau de l'attribut ```last_reset``` qui n'est pas facile à éviter (suggestions bienvenus). 

![image](https://github.com/vingerha/gazpar_2_mqtt/assets/44190435/5bd32e97-485e-4a7e-a164-e2599758230f)

## 5. Apexcharts
En utilisant les sensor factices (voir dessus), Apexcharts est disponible aussi
![image](https://github.com/vingerha/gazpar_2_mqtt/assets/44190435/a6537ec4-89ca-4ee2-939b-505faacb6e39)
