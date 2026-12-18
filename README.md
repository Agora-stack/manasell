# MANASELL

**La marketplace de proximité qui permet de trouver un produit réellement disponible, auprès d’un vendeur présent, à proximité.**

Projet porté par **Agora Stack**.

## Présentation

MANASELL est une marketplace de proximité qui met en relation les acheteurs et les vendeurs en fonction de la disponibilité réelle des produits, de la présence des vendeurs et de la distance géographique.

La plateforme permet aux acheteurs de rechercher des produits disponibles autour d’eux, de contacter les vendeurs, de passer commande et de suivre leur commande jusqu’à sa réception.

MANASELL intègre également un service de livraison géré directement par la plateforme, à travers une agence unique et des livreurs dont les comptes sont validés par l’administration.

## État du projet

Le projet est actuellement en phase de spécification et de préparation du développement.

Le cahier des charges fonctionnel et technique est disponible en version **2.1**. Il rassemble les règles métier, les fonctionnalités attendues, les parcours utilisateurs, les exigences techniques et les conditions de recette.

Le développement commencera après la validation des règles restantes et la préparation de l’environnement technique.

## Fonctionnement général

MANASELL repose sur trois éléments essentiels :

- **Disponibilité :** l’acheteur consulte uniquement les produits déclarés disponibles par les vendeurs.
- **Présence :** la plateforme tient compte de l’activité et de la disponibilité du vendeur.
- **Proximité :** les résultats sont organisés en fonction de la distance entre l’acheteur et les vendeurs.

L’acheteur peut ensuite commander un produit et choisir entre une livraison par MANASELL ou une remise en main propre convenue avec le vendeur.

## Zone pilote

Le lancement initial est prévu dans la zone de **Calavi, au Bénin**, avec un premier terrain d’expérimentation à **HECM – Calavi**.

- **Public cible :** la plateforme est ouverte à tous. HECM – Calavi constitue le premier terrain d'expérimentation.
- **Périmètre initial :** le lancement se concentre sur cette zone afin de tester le fonctionnement réel de la marketplace.
- **Gratuité commerciale :** aucune commission sur les ventes et aucune publicité pendant la phase pilote.
- **Livraison :** les livraisons sont gérées par l’agence unique MANASELL. Les éventuels frais de livraison sont distincts des commissions commerciales.
- **Paiement :** toute commande livrée par MANASELL doit être payée sur la plateforme. Pour une remise en main propre, l’acheteur et le vendeur conviennent du moyen de paiement.

## Fonctionnalités prévues au MVP

### Acheteurs et vendeurs

- Recherche de produits sans obligation de créer un compte acheteur.
- Inscription et authentification des vendeurs.
- Une boutique par vendeur.
- Gestion du profil, des horaires et de la disponibilité de la boutique.
- Validation administrative des boutiques avant leur publication.

### Catalogue et recherche

- Publication de produits avec un maximum de quatre photos par produit.
- Limite de 1 Mo par photo, avec compression et optimisation automatiques.
- Gestion du stock par produit et par variante.
- Affichage de la disponibilité sans révéler les quantités exactes.
- Recherche par texte, catégorie et distance.
- Prise en compte de la disponibilité et de la position du vendeur.

### Commandes et paiements

- Panier limité à une seule boutique.
- Gestion des commandes et des délais de réponse des vendeurs.
- Réservation temporaire du stock.
- Suivi des différentes étapes de la commande.
- Paiement sur la plateforme pour toute livraison organisée par MANASELL.
- Paiement selon l'accord des parties pour une remise en main propre.

### Livraison MANASELL

- Une agence de livraison unique gérée par MANASELL.
- Création de comptes livreurs dès le MVP.
- Inscription des livreurs sous forme de demande d'intégration à l'agence.
- Vérification et approbation obligatoires par l'administration.
- Gestion des disponibilités des livreurs approuvés.
- Affectation des missions aux livreurs disponibles.
- Suivi des livraisons et confirmation de remise.
- Confirmation automatique de réception lorsque le délai accordé à l'acheteur expire sans réponse, dans le respect de ses droits légaux.

### Communication et confiance

- Messagerie entre acheteurs et vendeurs.
- Notifications push et e-mail.
- Avis et évaluations de 1 à 5 étoiles.
- Gestion des réclamations et des litiges.
- Certification des vendeurs selon les règles de la plateforme.

### Administration

- Back-office centralisé.
- Gestion des utilisateurs, vendeurs et livreurs.
- Validation des boutiques et des demandes d'intégration des livreurs.
- Gestion des commandes, livraisons et réclamations.
- Gestion des rôles et des autorisations.
- Suivi des opérations sensibles.

## Fonctionnalités hors MVP

Les fonctionnalités suivantes ne sont pas prévues pour la première version :

- Panier multi-boutiques.
- Plusieurs boutiques pour un même vendeur.
- Offres Premium.
- Publicité commerciale.
- Extension géographique au-delà du périmètre pilote.

Elles pourront être étudiées dans les versions ultérieures.

## Orientations techniques

MANASELL sera conçue comme une application web responsive, pensée en priorité pour les appareils mobiles.

Les orientations retenues sont les suivantes :

- Application web progressive (PWA).
- Compatibilité avec les smartphones, tablettes et ordinateurs.
- Architecture logicielle modulaire.
- Gestion sécurisée des comptes et des autorisations.
- Protection des données et des opérations sensibles.
- Intégration d'un prestataire de paiement adapté aux besoins du projet.
- Devise utilisée : franc CFA (XOF).

Les choix technologiques définitifs seront arrêtés après l'étude technique et budgétaire.

## Documentation du projet

| Document | Description |
|---|---|
| `CDC_MANASELL_V2_1.pdf` | Cahier des charges fonctionnel et technique : périmètre du MVP, règles métier, exigences, parcours, tests et organisation du projet. |

Le cahier des charges constitue la référence fonctionnelle du projet. Toute évolution d'une règle validée doit suivre le processus de gestion des changements qui y est décrit.

## Organisation du dépôt

Le dépôt GitHub est géré par l'organisation **Agora Stack**.

À ce stade, il est consacré à la documentation et à la préparation du projet. Le code source, les configurations et les ressources techniques seront ajoutés au démarrage du développement.

## Contribution

Les contributions doivent respecter les règles et décisions définies dans le cahier des charges.

Toute modification d'une décision déjà validée doit être documentée et examinée avant son intégration.

Les échanges et propositions d'évolution peuvent être soumis par :

- Une issue GitHub.
- Une pull request.
- Une fiche de changement conformément au processus défini dans le cahier des charges.

## Licence

La licence du projet sera définie ultérieurement.
