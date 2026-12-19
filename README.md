# OmniRetail — Database & Performance Optimization

Documentation technique pour fiabiliser et optimiser PostgreSQL, Prisma, les applications Next.js et l'infrastructure Docker d'OmniRetail.

## Objectifs
- Structurer les données avec Prisma et PostgreSQL.
- Gérer des migrations contrôlées.
- Améliorer les performances SQL et applicatives.
- Sécuriser les accès et les opérations métier.
- Tester les sauvegardes et restaurations.
- Superviser les applications et la base.

## Architecture concernée
Le contexte comprend plusieurs applications Next.js conteneurisées, PostgreSQL et des composants partagés tels que Nginx et la stack Grafana / Prometheus / Loki. Les noms de services, variables et paramètres réels restent ceux du dépôt applicatif. Aucun secret ne doit être publié ici.

## Documentation
- [Guide Prisma, PostgreSQL et optimisation](docs/GUIDE-PRISMA-OPTIMISATION.md)

## Avant toute intervention
1. Identifier les versions réellement installées de Next.js, Prisma et PostgreSQL.
2. Lire les fichiers Compose et les fichiers `.env.example`.
3. Ne jamais publier de mot de passe, jeton, certificat privé ou fichier `.env`.
4. Tester migrations et restaurations hors production.
5. En production, utiliser les migrations versionnées et relues ; ne pas lancer de commande destructive improvisée.

Ce dépôt est un référentiel d'ingénierie. Les exemples sont à adapter après inspection du schéma, des volumes, des requêtes et des contraintes réelles d'OmniRetail.
