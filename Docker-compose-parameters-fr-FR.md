Actuellement, les paramètres peuvent être fournis par les arguments de la commande ou par les variables d'environnement du système d'exploitation.

Obligatoires :

| Variable | Description |
|---|---|
| **GRDF_USERNAME** | Votre identifiant de connexion GRDF (ex : monadressemail@email.com) |
| **GRDF_PASSWORD** | Votre mot de passe GRDF |
| **MQTT_HOST** | Nom d'hôte ou adresse IP du broker MQTT |

Optionnels :

| Variable                 | Description                                           | Valeur par défaut        |
|-------------------------|-------------------------------------------------------|----------------------|
| **GRDF_STARTDATE**      | Date début pour collecter (max 3y dans le passé)      | '2020-01-01' (format: YYYY-MM-DD) |
| **SCHEDULE_TIME**       | Heure de rafraîchissement quotidien des données                     | Aucune (format : HH:MM) |
| **MQTT_PORT**           | Port du broker MQTT                                           | 1883                 |
| **MQTT_TOPIC**          | Sujet utilisé comme préfixe                                           | gazpar               |
| **MQTT_CLIENTID**       | Identifiant client à utiliser pour la connexion au broker MQTT | gazou                |
| **MQTT_USERNAME**       | Nom d'utilisateur à utiliser pour la connexion au broker MQTT                      |                      |
| **MQTT_PASSWORD**       | Mot de passe à utiliser pour la connexion au broker MQTT                      |                      |
| **MQTT_QOS**            | QoS pour la publication des messages (0, 1 ou 2)                | 1                    |
| **MQTT_RETAIN**         | Indicateur de rétention                                           | False                |
| **MQTT_SSL**            | Activer la connexion MQTT SSL                                       | False                |
| **STANDALONE_MODE**     | Activer le mode de publication autonome                    | True                 |
| **HASS_DISCOVERY**      | Activer le mode de découverte Home Assistant nécessite aussi prefix et device name | False                |
| **HASS_PREFIX**         | Préfixe du sujet Home Assistant (pour HASS_DISCOVERY)                                 | homeassistant        |
| **HASS_DEVICE_NAME**    | Nom de l'appareil Home Assistant (pour HASS_DISCOVERY)                                 | gazpar               |
| **HASS_LTS**            | Activer l'export vers les statistiques à long terme HA                   | False                |
| **HASS_LTS_DELETE**            | Effacer les statistiques à long terme de HA pour tout les PCE           | False                |
| **HASS_LTS_TOKEN**      | Jeton d'accès longue durée HA de l'hôte ci-dessous                   | ""                   |
| **HASS_LTS_URI**        | URI Home Assistant pour LTS                                 | /api/services/recorder/import_statistics |
| **HASS_LTS_HOST**       | Serveur/hôte Home Assistant                                       | http://192.168.x.y:8123 |
| **THRESOLD_PERCENTAGE** | Pourcentage du seuil à atteindre                                 | 80                   |
| **PRICE_PATH**          | Chemin vers le fichier price.csv                                 | /data                |
| **PRICE_KWH_DEFAULT**   | Prix de l'énergie en € par kWh                                 | 0.04                 |
| **PRICE_FIX_DEFAULT**   | Prix fixe en € par jour                                       | 0.0                  |
| **INFLUXDB_ENABLE**     | Activer l'export vers Influxdb v2                                       | False                |
| **INFLUXDB_HOST**       | Hôte d'Influxdb                                               |                      |
| **INFLUXDB_PORT**       | Port d'Influxdb                                               | 8086                 |
| **INFLUXDB_ORG**       | Organisation Influxdb                                           |                      |
| **INFLUXDB_BUCKET**     | Bucket Influxdb                                               |                      |
| **INFLUXDB_TOKEN**       | Jeton Influxdb avec accès en lecture au bucket                      |                      |
| **INFLUXDB_HORIZON**    | Nombre de jours passés à écrire dans Influxdb                   | 0 (= toutes les données)       |
| **DB_INIT**               | Forcer la réinitialisation de la base de données                | False                |
| **DB_PATH**               | Chemin de la base de données                                         | /data                |
| **DEBUG**               | Activer le mode debug                                             | False                |
