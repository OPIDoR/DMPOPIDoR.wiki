# Gestion des Services Externes

Un "service externe" peut être un organisme, une plateforme ou une infrastructure souhaitant collecter de façon automatisée (API) des informations contenues dans des plans de gestion des données créés sur DMP OPIDoR. Tous les services externes proposés ont été validés par DMP OPIDoR.

La gestion des services externes est seulement disponible pour les plans structurés. Le formulaire de gestion est affiché dans l’onglet **Partager** d’un plan de gestion lorsque des droits d'accès au plan ont été attribués à un service externe par DMP OPIDoR.

## Attribution des droits en lecture

Les droits en lecture sont attribués de manière automatique dans deux cas : 
- Lorsque le rédacteur du DMP utilise un formulaire lié à un service externe (ex: Plateforme de stockage/de calcul) et décide d'envoyer une notification (si disponible), une demande de confirmation est affichée. Après acceptation, la notification est envoyée et le service se voit attribuer un droit d'accès en lecture.
- *A venir* : Lorsqu'un service externe accède à un produit de recherche par son identifiant local et unique (UUID), on considère que le rédacteur du plan a partagé cet identifiant avec la plateforme et a donc donné implicitement un droit d'accès à son PGD.

## Gestion des droits d'accès

Si un droit d'accès a été attribué au PGD, le tableau listant les services accédant au plan est affiché. A tout moment l'utilisateur peut révoquer le droit d'accès en lecture à son plan