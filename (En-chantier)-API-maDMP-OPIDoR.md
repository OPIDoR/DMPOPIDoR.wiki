# Documentation

## Headers
Les headers à fournir sont les suivants : 
* "Authorization:Token token=<API_TOKEN>"
* "Content-Type: application/json"

API_TOKEN se trouve dans votre profil utilisateur. Il est généré une fois que les droits d'utiliser l'API ont été attribués par l'administrateur de la plateforme.

Exemple avec curl:

`curl --header "Content-Type: application/json" --header "Authorization: Token token=<API_token>" https://madmp-preprod.inist.fr/api/v0/madmp/fragments/1234`