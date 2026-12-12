# TP NoSQL — Redis & MongoDB

Comptes rendus du TP1 : *Exemples de systèmes NoSQL : clé-valeur (Redis) et documentaire (MongoDB)*.

| Partie | Fichier | Contenu |
|---|---|---|
| 1 | [ redis.md](redis.md) | Installation de Redis, chaînes, compteurs, TTL, listes, ensembles, classements, hashs, Pub/Sub |
| 2 | [ mongodb.md](mongodb.md) | Installation de MongoDB, import de `films.json`, requêtes, agrégations, index |
| 3 | [sharding.md](sharding.md) | Cluster MongoDB partitionné : mise en place, observation du balancer, 25 questions |

## Contenu du dépôt

```
├── README.md
├── redis.md
├── mongodb.md
├── sharding.md
├── figures/            # schémas utilisés dans les comptes rendus
└── scripts/
    ├── insert_films.js     # insère 200 000 films aléatoires (partie 3)
    └── requetes_films.js   # requêtes de la partie 2
```

## Environnement

Ubuntu 24.04 · Redis 7.0.15 · MongoDB 9.0.8 · mongosh 2.14.3
