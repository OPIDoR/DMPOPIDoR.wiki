# Documentation

##### Table of Contents  
[Headers](#Headers)  
[Extraire un Schema](#extraire-un-schema)  
[Exporter un plan](#exporter-un-plan)


## Headers
Les headers à fournir sont les suivants : 
* "Authorization:Token token=<API_TOKEN>"
* "Content-Type: application/json"

API_TOKEN se trouve dans votre profil utilisateur. Il est généré une fois que les droits d'utiliser l'API ont été attribués par l'administrateur de la plateforme.

Exemple avec curl:

`curl --header "Content-Type: application/json" --header "Authorization: Token token=<API_token>" https://madmp-preprod.inist.fr/api/v0/madmp/fragments/1234`

## Extraire un Schema
Permet d'obtenir un des schémas utilisé pour générer les formulaires maDMP, à partir de son identifiant.
### GET /api/v0/madmp/schemas/:id
L'API répond avec le status HTTP 200 et la réponse JSON suivante :
```json
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "$id": "../Documentation/Implementation/data_model/Json/",
    "title": "ProjectStandard",
    "description": "ProjectStandard template",
    "type": "object",
    "class": "ProjectStandard",
    "properties": {
        "title": {
            "type": "string",
            "description": "Titre du projet",
            "label@fr_FR": "Titre du projet",
            "label@en_GB": "Project title"
        },
        "acronym": {
            "type": "string",
            "description": "Acronyme du projet",
            "label@fr_FR": "Acronyme du projet",
            "label@en_GB": "Project acronym"
        },
        "description": {
            "type": "string",
            "description": "Description du projet",
            "inputType": "textarea",
            "label@fr_FR": "Résumé du projet",
            "label@en_GB": "Project abstract"
        },
        (...)
    },
    "to_string": []
}
```

## Exporter un plan
Permet d'obtenir un des schémas utilisé pour générer les formulaires maDMP, à partir de son identifiant.