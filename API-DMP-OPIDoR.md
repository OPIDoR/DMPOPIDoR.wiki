# Documentation

## Headers
Les headers à fournir sont les suivants : 
* "Authorization:Token token=<API_TOKEN>"
* "Content-Type: application/json"

API_TOKEN se trouve dans votre profil utilisateur. Il est généré une fois que les droits d'utiliser l'API ont été attribués par l'administrateur de la plateforme.

Exemple avec curl:

`curl --header "Content-Type: application/json" --header "Authorization: Token token=<API_token>" https://opidor-preprod.inist.fr/api/v0/themes/storage-security/extract`

## Themes 
### Extraire les réponses des plans à partir d'un thème 
Il est désormais possible d'extraire les **réponses** des plans **auquel l'utilisateur a accès**, à partir de l'**identifiant d'un thème**. Par défaut, les plans concernés sont les **plans créés par l'utilisateur** de l'API ainsi que les **plans qu'on lui a partagés**. 

Appel de l'API sur l'URL suivante avec la méthode `GET` : `/api/v0/themes/:theme_slug/extract` 

Liste des paramètres :  
  - `theme_slug `(obligatoire) : "Slug" du thème ([Liste de thèmes](https://github.com/OPIDoR/DMPOPIDoR/wiki/Liste-des-themes-DMP-OPIDoR))
  - `question_id`: Identifiant de la question 
  - `template_id`: Identifiant du modèle 
  - `start_date`: Date de début (toutes les réponses créées après la date de début) 
  - `end_date`: Date de fin (toutes les réponses créées avant la date de fin) 