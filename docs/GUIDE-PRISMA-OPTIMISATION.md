# Guide technique — Prisma, PostgreSQL et optimisation d'OmniRetail

> Guide de conception, d'exploitation et d'optimisation pour les applications Next.js et les bases PostgreSQL d'OmniRetail.
>
> **Important :** vérifier les versions, les noms de services, les variables et l'architecture réellement présentes dans le dépôt applicatif avant d'appliquer un exemple. Les extraits sont des modèles, pas une description supposée de chaque table ou variable.

## 1. Objectifs et périmètre

Ce guide couvre la modélisation Prisma, les migrations, les performances SQL, les connexions PostgreSQL, la sécurité, les sauvegardes, Docker et la supervision. Le contexte cible comprend plusieurs applications Next.js, PostgreSQL et une infrastructure partagée (Nginx, Grafana, Prometheus, Loki). Chaque application doit conserver son périmètre de données et ses paramètres existants.

## 2. Audit initial

Avant toute modification, inventorier :
- versions de Node.js, Next.js, Prisma CLI, Prisma Client, PostgreSQL, Docker et Compose ;
- applications, services, réseaux et volumes ;
- bases, schémas, rôles SQL et connexions ;
- tâches planifiées, workers et dépendances externes ;
- sauvegardes, rétention, procédure de restauration et objectifs RPO/RTO.

Commandes de départ :

\`\`\`bash
node --version
pnpm --version
docker --version
docker compose version
pnpm list prisma @prisma/client next
\`\`\`

Dans PostgreSQL :

\`\`\`sql
SELECT version();
SHOW server_version;
\`\`\`

Ne pas déduire une version déployée uniquement à partir d'un fichier de configuration : vérifier le service qui tourne réellement.

## 3. Variables et secrets

Conserver les noms de variables réellement utilisés dans le projet. \`DATABASE_URL\` est courant, mais ne pas renommer une variable existante sans mettre à jour tous ses consommateurs.

- Versionner uniquement des modèles tels que \`.env.example\`.
- Exclure \`.env\`, les jetons, mots de passe et certificats privés de Git.
- Injecter les secrets au déploiement depuis un mécanisme protégé.
- Ne jamais écrire une URL de connexion complète dans les logs.
- Restreindre les permissions des fichiers de configuration.
- Encoder correctement les caractères spéciaux d'une URL de connexion.

Ce dépôt documentaire ne doit contenir aucune valeur secrète ou donnée de production.

## 4. Modéliser avec Prisma

Le schéma doit représenter les règles métier, les contraintes d'intégrité et les accès fréquents, pas seulement les formulaires de l'interface.

### Exemple de modèles génériques

\`\`\`prisma
model Category {
  id        String    @id @default(cuid())
  name      String    @unique
  products  Product[]
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}

model Product {
  id          String   @id @default(cuid())
  sku         String   @unique
  name        String
  description String?
  price       Decimal  @db.Decimal(12, 2)
  isActive    Boolean  @default(true)
  categoryId  String
  category    Category @relation(fields: [categoryId], references: [id], onDelete: Restrict)
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([categoryId])
  @@index([isActive, createdAt])
}
\`\`\`

Cet exemple est illustratif : il ne prétend pas reproduire le schéma exact d'OmniRetail.

### Choix des types et relations

- Utiliser \`Decimal\` pour les montants financiers, avec une précision SQL décidée.
- Éviter les flottants binaires pour les prix.
- Stocker les dates de façon cohérente, généralement en UTC.
- Définir les champs obligatoires, facultatifs et les valeurs par défaut.
- Utiliser des contraintes SQL pour les invariants métier.
- Choisir explicitement \`Restrict\`, \`Cascade\` ou \`SetNull\` selon le cycle de vie des données.
- Ne choisir JSON/JSONB que si la flexibilité est nécessaire et documentée.

Une validation applicative améliore l'expérience utilisateur, mais ne remplace pas une contrainte unique en base : deux requêtes concurrentes peuvent passer un contrôle préalable simultanément.

### Index

Créer des index pour les filtres, jointures, tris et paginations réellement fréquents. Les index accélèrent certaines lectures, mais consomment du stockage et ralentissent les écritures.

Un index composite dépend de l'ordre des colonnes. Par exemple, \`(tenantId, createdAt)\` peut aider une requête qui filtre par tenant puis trie par date. Il ne remplace pas automatiquement un index individuel sur chaque colonne.

Éviter les index « au cas où ». Mesurer les requêtes et les plans d'exécution avant et après.

## 5. Prisma Client dans Next.js

Dans un serveur Next.js persistant, réutiliser une instance Prisma Client. En développement, le rechargement à chaud peut sinon multiplier les instances.

\`\`\`ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma?: PrismaClient;
};

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient();

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
\`\`\`

Adapter l'import généré au générateur et à la version Prisma du projet : le chemin d'import peut différer.

- Ne pas créer un client par requête HTTP.
- Ne pas appeler \`$disconnect()\` après chaque requête dans un serveur persistant.
- Ne jamais exposer Prisma Client au navigateur.
- Garder les accès aux données dans des modules serveur.
- Sélectionner explicitement les champs renvoyés.
- Utiliser les transactions pour les écritures atomiques.

## 6. Connexions et pooling PostgreSQL

Le nombre de connexions potentielles est approximativement :

\`instances applicatives × connexions maximales par instance + workers + outils\`

Garder une marge pour les migrations et l'administration. Surveiller les pools de toutes les applications, pas seulement d'un conteneur.

\`\`\`sql
SELECT datname, usename, application_name, state, count(*) AS connections
FROM pg_stat_activity
GROUP BY datname, usename, application_name, state
ORDER BY connections DESC;
\`\`\`

\`\`\`sql
SHOW max_connections;
\`\`\`

Ne pas augmenter immédiatement \`max_connections\` pour corriger une saturation. Chercher d'abord les connexions inactives, les fuites, les pools trop grands et les workers.

### PgBouncer

Un pooler peut être utile si plusieurs instances ouvrent beaucoup de connexions. Il ajoute une couche à exploiter : mode de pooling, compatibilité avec les prepared statements et les sessions, monitoring et configuration des URL applicatives/directes. Tester les transactions et les fonctionnalités utilisées avant adoption. Ne pas l'ajouter sans mesure démontrant le besoin.

Les paramètres exacts du pool Prisma/driver dépendent de la version et du mode d'accès : ne pas copier aveuglément une option trouvée en ligne.

## 7. Migrations Prisma

### Développement

\`\`\`bash
pnpm prisma migrate dev --name add_product_status
pnpm prisma generate
\`\`\`

Relire le SQL généré, vérifier les contraintes, valeurs par défaut, conversions et éventuelles suppressions de colonnes.

### Production

\`\`\`bash
pnpm prisma migrate deploy
\`\`\`

En production, appliquer les migrations versionnées et relues avec \`migrate deploy\`, dans un processus de déploiement contrôlé. **Ne pas utiliser \`migrate dev\` en production.** Ne pas utiliser \`db push\` comme mécanisme normal de déploiement d'un schéma de production : il ne remplace pas un historique de migrations contrôlé.

### Checklist de déploiement

1. Vérifier branche, commit et migrations.
2. Confirmer la base cible et l'environnement.
3. Vérifier une sauvegarde récente et exploitable.
4. Lire le SQL de migration et évaluer les verrous/temps d'exécution.
5. Tester sur une copie représentative.
6. Vérifier la compatibilité avec les anciennes instances encore actives.
7. Exécuter \`migrate deploy\`.
8. Contrôler santé, logs et parcours métier.
9. Prévoir une correction ou une restauration.

### Expand / migrate / contract

Pour un changement incompatible, procéder par étapes. Exemple de renommage :

1. Ajouter la nouvelle colonne sans supprimer l'ancienne.
2. Déployer un code compatible avec les deux versions.
3. Copier les données progressivement (backfill reprenable).
4. Basculer les lectures vers la nouvelle colonne.
5. Vérifier qu'aucun code ne dépend encore de l'ancienne.
6. Supprimer l'ancienne colonne dans une migration ultérieure.

Sur les grandes tables, découper les changements et mesurer les verrous. PostgreSQL propose \`CREATE INDEX CONCURRENTLY\` pour limiter le blocage des écritures, mais cette commande a des contraintes transactionnelles : vérifier le comportement de l'outil de migration et tester l'opération. Après une interruption, contrôler l'état de l'index avant de recommencer.

## 8. Optimisation des requêtes

### Mesurer avant d'optimiser

Suivre p50/p95/p99, fréquence, nombre de lignes lues et retournées, temps SQL, attentes, verrous, volume transféré et taux d'erreur. En production, éviter de journaliser des paramètres contenant des données personnelles ou secrets.

### Projection ciblée

\`\`\`ts
const products = await prisma.product.findMany({
  where: { isActive: true },
  select: { id: true, name: true, price: true },
  orderBy: { name: "asc" },
  take: 50,
});
\`\`\`

Ne pas récupérer tous les champs si l'écran n'en utilise que quelques-uns.

### Éviter N+1

Charger les relations nécessaires dans une requête maîtrisée :

\`\`\`ts
const orders = await prisma.order.findMany({
  take: 50,
  select: {
    id: true,
    createdAt: true,
    customer: { select: { id: true, name: true } },
  },
});
\`\`\`

Vérifier le SQL réellement émis et le coût de la jointure ; une inclusion relationnelle massive n'est pas automatiquement performante.

### Pagination

\`skip/take\` convient à de petites listes ou des pages peu profondes. Sur de grandes tables, envisager une pagination par curseur :

\`\`\`ts
const rows = await prisma.product.findMany({
  take: 25,
  ...(cursor ? { skip: 1, cursor: { id: cursor } } : {}),
  orderBy: { id: "asc" },
});
\`\`\`

Pour une pagination par date, ajouter un critère unique de départage. Le curseur et l'ordre doivent correspondre à un index adapté.

### Plans d'exécution

\`\`\`sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, name
FROM product
WHERE is_active = true
ORDER BY created_at DESC
LIMIT 50;
\`\`\`

**Attention :** \`EXPLAIN ANALYZE\` exécute la requête. Pour une requête qui modifie des données, ne l'utiliser que dans un environnement maîtrisé.

Examiner les scans, estimations vs lignes réelles, jointures, tris disque, buffers lus et filtres. Un sequential scan n'est pas automatiquement mauvais : il peut être optimal sur une petite table ou une requête qui lit beaucoup de lignes.

Maintenir des statistiques utiles et vérifier le fonctionnement d'autovacuum/auto-analyze. Ne pas lancer des opérations lourdes sur une base chargée sans évaluer leur impact.

## 9. Transactions, concurrence et idempotence

Utiliser une transaction lorsque plusieurs écritures doivent réussir ou échouer ensemble :

\`\`\`ts
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({
    data: { customerId, status: "PENDING" },
  });

  await tx.orderItem.createMany({
    data: items.map((item) => ({
      orderId: order.id,
      productId: item.productId,
      quantity: item.quantity,
    })),
  });
});
\`\`\`

Garder les transactions courtes. Éviter les appels HTTP lents à un service externe dans une transaction. Choisir le niveau d'isolation selon le risque métier et prévoir une reprise bornée en cas de conflit.

Pour les commandes, paiements et webhooks, prévoir une clé d'idempotence stockée avec une contrainte unique. Enregistrer atomiquement la clé et le résultat métier : un contrôle en mémoire ne protège pas plusieurs instances.

Pour le stock, une mise à jour conditionnelle atomique évite le schéma fragile « lire puis décrémenter » :

\`\`\`sql
UPDATE inventory
SET quantity = quantity - 1
WHERE id = $1 AND quantity >= 1
RETURNING quantity;
\`\`\`

Adapter cet exemple au modèle réel. Aucune ligne retournée signifie que la condition n'était pas satisfaite.

## 10. Cache et Next.js

Le cache réduit la charge, mais peut renvoyer des données périmées ou les divulguer au mauvais utilisateur.

- Ne jamais partager dans un cache public une réponse privée.
- Définir durée de vie et invalidation.
- Invalider après les mutations concernées.
- Pour des données par utilisateur/tenant, intégrer un cloisonnement strict dans la clé et les autorisations.
- Vérifier le comportement de cache de la version Next.js réellement installée.
- Mesurer hits, misses et coût de rafraîchissement.

Les paniers, droits, soldes, stocks et commandes demandent une stratégie cohérente avec les exigences métier.

## 11. Traitements asynchrones

Les imports, exports, rapports, synchronisations et traitements longs peuvent nécessiter une file persistante. Prévoir idempotence, tentatives limitées avec backoff, dead-letter queue, timeouts, métriques de profondeur/ancienneté et procédure de reprise.

Un \`setTimeout\` dans un conteneur web n'est pas une file durable : le processus peut redémarrer ou être répliqué.

## 12. Sécurité

### Moindre privilège

Séparer les rôles applicatifs, migrations, sauvegardes et administration. L'application ne doit pas se connecter comme superuser.

### Réseau et conteneurs

- Ne pas publier PostgreSQL sur Internet.
- Utiliser des réseaux Docker adaptés.
- N'exposer que les ports nécessaires.
- Restreindre les interfaces de supervision.
- Maintenir images et dépendances à jour.
- Limiter les privilèges des conteneurs.
- Définir des healthchecks sans secret.

### Données

- Utiliser TLS lorsque les connexions traversent un réseau non fiable.
- Protéger et faire tourner les secrets.
- Chiffrer et restreindre les sauvegardes.
- Expurger les logs.
- Définir la rétention des données et des exports.
- Valider toutes les entrées côté serveur.
- Vérifier l'autorisation sur chaque ressource, pas seulement l'affichage des boutons.
- Utiliser des requêtes paramétrées, jamais du SQL assemblé par concaténation d'entrées utilisateur.

## 13. Sauvegardes et restauration

Définir les objectifs :
- **RPO** : perte de données maximale acceptable ;
- **RTO** : délai cible de remise en service ;
- fréquence, rétention, chiffrement et emplacement distant ;
- responsabilités et procédure d'alerte.

Exemple de sauvegarde logique :

\`\`\`bash
pg_dump --format=custom --no-owner --file=omniretail.dump "$DATABASE_URL"
\`\`\`

Restaurer avec \`pg_restore\` dans une base de test dédiée. Ne jamais tester une restauration en écrasant la production.

Pour des besoins de continuité plus stricts, étudier les sauvegardes physiques et l'archivage continu des WAL pour permettre une restauration à un instant donné (PITR). Cette architecture exige configuration, surveillance et tests.

Test de restauration périodique :
1. Récupérer une sauvegarde depuis l'emplacement distant.
2. Restaurer dans un environnement isolé.
3. Vérifier tables, contraintes et volumes.
4. Exécuter des parcours métier.
5. Mesurer le temps réel.
6. Documenter les écarts et corriger la procédure.

Une sauvegarde locale sur le même volume que la base ne protège pas contre la perte de ce volume ou de l'hôte.

## 14. Docker et exploitation

Pour PostgreSQL, utiliser un volume persistant, des healthchecks, une politique de redémarrage adaptée et une surveillance de l'espace disque et des inodes. Planifier les mises à jour et tester redémarrages et restaurations.

Ne jamais supprimer un volume Docker sans avoir identifié son contenu et vérifié la sauvegarde. Les commandes de suppression de volumes peuvent détruire les données.

Les fichiers Compose existants restent la source de vérité pour les noms de services et les dépendances. Ne pas remplacer la configuration réelle par des exemples de ce guide.

## 15. Supervision Grafana, Prometheus et Loki

### Métriques PostgreSQL

Surveiller :
- connexions actives/inactives et saturation ;
- transactions et durée des requêtes ;
- verrous, attentes et deadlocks ;
- lectures/écritures et cache, avec interprétation ;
- taille des bases et croissance ;
- autovacuum ;
- espace disque ;
- erreurs et redémarrages.

Un exporter PostgreSQL peut exposer les métriques à Prometheus. Limiter ses droits, restreindre son endpoint au réseau de supervision et contrôler les métriques et labels. Éviter les labels à cardinalité élevée (ID utilisateur, ID commande, etc.).

### Tableaux de bord Grafana

Créer des vues distinctes :
1. Santé : disponibilité, erreurs, connexions, CPU, mémoire, disque.
2. Requêtes : latence, requêtes lentes, transactions, verrous.
3. Capacité : taille, croissance, connexions, stockage.
4. Application : latence HTTP, taux d'erreur, temps SQL.
5. Conteneurs : redémarrages, mémoire, CPU et réseau.

Les seuils doivent être définis à partir d'une ligne de base réelle, avec unités et périodes explicites.

### Logs Loki

Structurer les logs avec service, environnement, niveau, request/trace ID et durée. Ne jamais enregistrer mots de passe, tokens, cookies ou données personnelles non nécessaires. Un identifiant de corrélation relie les événements sans exposer de données privées.

### Alertes

Prévoir des alertes calibrées pour : base indisponible, connexions saturées, disque presque plein, hausse durable du p95/p99, erreurs HTTP, deadlocks récurrents, sauvegarde échouée/trop ancienne, file en retard et redémarrages répétés.

Chaque alerte doit indiquer gravité, service, symptôme, lien vers le dashboard et première action de diagnostic.

## 16. Méthode de diagnostic d'une lenteur

1. Décrire le symptôme, son périmètre et sa fréquence.
2. Mesurer latence HTTP et temps SQL.
3. Identifier la requête sans exposer ses données.
4. Vérifier le nombre de requêtes par appel applicatif.
5. Examiner plan SQL et index.
6. Contrôler connexions, verrous et attentes.
7. Contrôler CPU, mémoire, disque et réseau.
8. Comparer avant/après.
9. Documenter le gain et les effets secondaires.

Ne pas ajouter un index, augmenter la mémoire ou changer les paramètres PostgreSQL sans hypothèse mesurable.

## 17. Checklist de mise en production

### Modèle et migrations
- [ ] Schéma Prisma relu et conforme au métier.
- [ ] Relations et contraintes d'unicité définies.
- [ ] Index justifiés par les requêtes.
- [ ] Migrations versionnées et testées.
- [ ] SQL généré inspecté.
- [ ] Déploiement et compatibilité documentés.

### Performance
- [ ] Prisma Client réutilisé correctement.
- [ ] Pools et connexions mesurés.
- [ ] Requêtes fréquentes profilées.
- [ ] N+1 vérifié.
- [ ] Pagination adaptée au volume.
- [ ] Plans d'exécution examinés.
- [ ] Cache et invalidation documentés.
- [ ] Traitements longs externalisés si nécessaire.

### Sécurité et exploitation
- [ ] Aucun secret dans Git.
- [ ] Rôles SQL à privilèges minimaux.
- [ ] PostgreSQL non exposé publiquement.
- [ ] Autorisations contrôlées côté serveur.
- [ ] Logs expurgés.
- [ ] Sauvegardes protégées et restauration testée.
- [ ] Healthchecks, métriques et alertes opérationnels.
- [ ] RPO/RTO documentés.

## 18. Commandes de référence

Vérifier les scripts du projet et la version des outils avant exécution.

\`\`\`bash
pnpm list prisma @prisma/client
pnpm prisma validate
pnpm prisma generate

# Développement uniquement
pnpm prisma migrate dev --name describe_the_change

# Production : migrations versionnées
pnpm prisma migrate deploy
pnpm prisma migrate status
\`\`\`

Requêtes PostgreSQL utiles :

\`\`\`sql
-- Connexions par état
SELECT state, count(*)
FROM pg_stat_activity
GROUP BY state;

-- Tables les plus volumineuses
SELECT schemaname, relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 20;

-- Utilisation observée des index
SELECT schemaname, relname, indexrelname, idx_scan,
       idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
\`\`\`

Les statistiques d'index sont cumulatives depuis leur dernière remise à zéro ; elles ne suffisent pas seules à décider de supprimer un index.

## 19. Références officielles

- Prisma : https://www.prisma.io/docs
- Prisma Migrate : https://www.prisma.io/docs/orm/prisma-migrate
- Prisma — optimisation : https://www.prisma.io/docs/orm/prisma-client/queries/query-optimization-performance
- PostgreSQL : https://www.postgresql.org/docs/
- PostgreSQL — sauvegarde : https://www.postgresql.org/docs/current/backup.html
- PostgreSQL — EXPLAIN : https://www.postgresql.org/docs/current/using-explain.html
- PostgreSQL — statistiques : https://www.postgresql.org/docs/current/monitoring-stats.html
- Docker : https://docs.docker.com/
- Next.js : https://nextjs.org/docs

## Maintenance du guide

À chaque évolution majeure, mettre à jour les versions réellement déployées, décisions d'architecture, migrations importantes, métriques de référence et procédures de restauration testées. Ne jamais ajouter de secrets, données personnelles réelles ou dumps de production.
