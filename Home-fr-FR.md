## gazpar_2_mqtt : Récupérez vos données de consommation GRDF

gazpar_2_mqtt est un script Python qui permet de récupérer les données du site Web de GRDF et de les publier sur un broker MQTT.

Les entrées MQTT peuvent être utilisées, entre autres, dans Home Assistant.

Pour le moment, il n'est disponible qu'en tant que conteneur Docker et **pas encore en tant que module complémentaire HASSIO ou HAOS**.

## Configuration

1. **Vérifiez vos identifiants de connexion:** Assurez-vous d'avoir les identifiants de connexion corrects pour accéder au site Web de GRDF. Consultez le guide [ici](https://github.com/vingerha/gazpar_2_mqtt/wiki/1.-Verify-credentials) pour les instructions.
2. **Configurez votre conteneur:** Suivez les étapes détaillées dans le guide d'installation [ici](https://github.com/vingerha/gazpar_2_mqtt/wiki/2.-Installation) pour configurer votre conteneur Docker et exécuter le script gazpar_2_mqtt.

**Remarques importantes:**

* Les deux premières images illustrent les anciennes URL de connexion GRDF, qui peuvent ne plus fonctionner de la même manière.
* Actuellement, gazpar_2_mqtt n'est pas disponible en tant que module complémentaire HAOS, mais une demande est en cours.

En résumé, gazpar_2_mqtt est un outil pratique pour récupérer et publier vos données de consommation de gaz GRDF via un broker MQTT. Il nécessite actuellement une configuration de conteneur Docker, mais une future intégration à Home Assistant est potentiellement envisagée.
