# Partitionnement (Sharding) sous MongoDB

> TP1 – Partie 3 : mettre en place un cluster MongoDB partitionné, insérer beaucoup de données et observer comment MongoDB les répartit.

---

## 1. Introduction

### 1.1 Qu'est-ce que le sharding ?

Le **sharding** (partitionnement) découpe une collection en morceaux, les **chunks**, répartis sur plusieurs serveurs, les **shards**. Chaque shard ne contient qu'**une partie** des données.

**Pourquoi ?** Quand un seul serveur ne suffit plus (trop de données, trop de requêtes), on ajoute des machines au lieu d'acheter une machine plus puissante : c'est la **scalabilité horizontale**.

### 1.2 Sharding ≠ réplication

| | Réplication | Sharding |
|---|---|---|
| Principe | **les mêmes données** copiées sur plusieurs serveurs | **des données différentes** sur chaque serveur |
| But | disponibilité, tolérance aux pannes | capacité, performance |

En production, on combine les deux : **chaque shard est un replica set**.

### 1.3 Les composants d'un cluster

| Composant | Rôle |
|---|---|
| **Shards** | stockent les données (chacun une partie) |
| **Config server** (CSRS) | stocke la « carte » du cluster : quel chunk est sur quel shard |
| **mongos** | routeur : les clients se connectent à lui, il envoie chaque requête au bon shard |

### 1.4 Vocabulaire

- **Clé de sharding (shard key)** : le champ qui sert à répartir les documents. Ici, `titre`.
- **Chunk** : une plage de valeurs de la clé, par exemple tous les titres de « A » à « F ». Un chunk est sur un seul shard.
- **Balancer** : un processus automatique qui **déplace des chunks** d'un shard à l'autre pour équilibrer les données.

---

## 2. Pré-requis

- MongoDB installé : `mongod`, `mongos` et `mongosh` (voir [mongodb.md](mongodb.md))
- **6 terminaux** ouverts et nommés pour s'y retrouver :

| Terminal | Rôle |
|---|---|
| ConfigSvr | serveur de configuration |
| Shard1 | shard 1 |
| Shard2 | shard 2 |
| Router | routeur mongos |
| Init | initialisation des replica sets |
| Client | commandes d'administration |

>  Si MongoDB a été installé avec apt, le service `mongod` tourne déjà sur le port **27017**, qui est aussi le port par défaut de `mongos`. On peut soit l'arrêter (`sudo systemctl stop mongod`), soit lancer `mongos` sur un autre port. Ici j'utilise le port **27100**.

---

## 3. Créer les répertoires de données

Chaque serveur a besoin de son propre dossier pour stocker ses fichiers. Dans le terminal **Init** :

```bash
mkdir -p ~/tp-sharding && cd ~/tp-sharding
mkdir -p configsvrdb serv1 serv2
```

> Tous les terminaux doivent être placés dans `~/tp-sharding` (`cd ~/tp-sharding`).

---

## 4. Démarrer le config server

### 4.1 Lancer l'instance

Terminal **ConfigSvr** :

```bash
mongod --configsvr --replSet replicaconfig --dbpath configsvrdb --port 27019
```

| Option | Rôle |
|---|---|
| `--configsvr` | ce serveur est un config server |
| `--replSet replicaconfig` | il fait partie du replica set `replicaconfig` |
| `--dbpath configsvrdb` | dossier des données |
| `--port 27019` | port d'écoute |

Le terminal affiche des logs et reste occupé : c'est normal, on le laisse tourner.

### 4.2 Initialiser le replica set

Même avec un seul serveur, le config server **doit** être un replica set initialisé. Terminal **Init** :

```bash
mongosh --port 27019
```

```js
rs.initiate({
  _id: "replicaconfig",
  configsvr: true,
  members: [{ _id: 0, host: "localhost:27019" }]
})
```

Résultat : `{ ok: 1, ... }`

### 4.3 Vérifier

```js
rs.status().members.map(m => ({ name: m.name, state: m.stateStr }))
```

Le membre doit passer en `PRIMARY` après quelques secondes. On quitte avec `exit`.

---

## 5. Démarrer les deux shards

### 5.1 Lancer les instances

Terminal **Shard1** :

```bash
mongod --replSet replicashard1 --dbpath serv1 --shardsvr --port 20004
```

Terminal **Shard2** :

```bash
mongod --replSet replicashard2 --dbpath serv2 --shardsvr --port 20005
```

`--shardsvr` indique que le serveur est un **shard**. Chaque shard est son propre replica set.

### 5.2 Initialiser leurs replica sets

Terminal **Init** :

```bash
mongosh --port 20004
```

```js
rs.initiate({ _id: "replicashard1", members: [{ _id: 0, host: "localhost:20004" }] })
exit
```

```bash
mongosh --port 20005
```

```js
rs.initiate({ _id: "replicashard2", members: [{ _id: 0, host: "localhost:20005" }] })
exit
```

Résultat attendu à chaque fois : `{ ok: 1, ... }`

---

## 6. Démarrer le routeur mongos

Terminal **Router** :

```bash
mongos --configdb replicaconfig/localhost:27019 --port 27100
```

- `--configdb` : où trouver le config server (`nomDuReplicaSet/hôte:port`)
- `mongos` ne stocke **aucune donnée** : il lit la carte du cluster sur le config server.

---

## 7. Ajouter les shards au cluster

À partir de maintenant, **tout passe par mongos**. Terminal **Client** :

```bash
mongosh --port 27100
```

L'invite devient `[direct: mongos] test>`.

```js
sh.addShard("replicashard1/localhost:20004")
sh.addShard("replicashard2/localhost:20005")
```

Résultat :

```
{ shardAdded: 'replicashard1', ok: 1, ... }
{ shardAdded: 'replicashard2', ok: 1, ... }
```

Vérification :

```js
sh.status()
```

```
shards
[
  { _id: 'replicashard1', host: 'replicashard1/localhost:20004', ... },
  { _id: 'replicashard2', host: 'replicashard2/localhost:20005', ... }
]
active mongoses
[ { '9.0.8': 1 } ]
```

---

## 8. Activer le sharding

Les bases et les collections ne sont **pas partitionnées par défaut**.

### 8.1 Sur la base

```js
sh.enableSharding("mabasefilms")
```

### 8.2 Sur la collection, avec la clé de sharding

```js
sh.shardCollection("mabasefilms.films", { "titre": 1 })
```

```
{ collectionsharded: 'mabasefilms.films', ok: 1, ... }
```

- `"mabasefilms.films"` : la collection `films` de la base `mabasefilms`
- `{ "titre": 1 }` : les films sont répartis selon leur titre, par **plages** (A…F sur un shard, G…Z sur l'autre, par exemple)

>  Si la collection contient déjà des données, il faut d'abord créer l'index : `db.films.createIndex({ titre: 1 })`.

---

## 9. Insérer des données et observer

### 9.1 (Optionnel) Réduire la taille des chunks

Par défaut, un chunk fait **128 Mo**. Avec des petits documents, il faudrait des centaines de Mo de données pour voir une migration. Pour observer le phénomène rapidement, on réduit la taille à **1 Mo** :

```js
use config
db.settings.updateOne({ _id: "chunksize" }, { $set: { value: 1 } }, { upsert: true })
```

### 9.2 Insérer les films

Lancer le programme Python fourni sur le site du cours. Il insère des films générés aléatoirement dans la collection `films` de la base `mabasefilms` (un million par défaut, un par un). Le programme doit se connecter au routeur `mongos` (port 27100 ici).

> Pour un gros volume, il vaut mieux insérer par lots (`insert_many`) qu'un par un : c'est beaucoup plus rapide.

### 9.3 Suivre la migration des chunks en direct

Pendant l'insertion, dans un autre terminal connecté à mongos, on compte les chunks de chaque shard :

```js
use config
const uuid = db.collections.findOne({ _id: "mabasefilms.films" }).uuid
db.chunks.aggregate([
  { $match: { uuid: uuid } },
  { $group: { _id: "$shard", nb: { $sum: 1 } } }
])
```

Ce que j'ai observé (200 000 films insérés, chunks de 1 Mo), avec un relevé toutes les 6 secondes :

```
16:44:53  replicashard1: 1
16:44:59  replicashard1: 1   replicashard2: 1
16:45:05  replicashard1: 1   replicashard2: 6
16:45:11  replicashard1: 1   replicashard2: 10
16:45:17  replicashard1: 1   replicashard2: 14
16:45:23  replicashard1: 1   replicashard2: 19
16:45:29  replicashard1: 1   replicashard2: 19
```

**Explications :**

1. Au début, toute la collection tient dans **1 seul chunk** sur `replicashard1`.
2. Les données grossissent et le **balancer** voit que replicashard1 contient beaucoup plus de données que replicashard2.
3. Il **découpe** des morceaux d'environ 1 Mo et les **migre** vers replicashard2, un par un.
4. Il s'arrête quand les deux shards ont **à peu près le même volume** de données.

>  Les shards n'ont pas le même nombre de chunks (1 contre 19), et c'est normal : depuis MongoDB 6, le balancer équilibre le **volume de données** et non le nombre de chunks.

### 9.4 Voir la répartition finale

```js
use mabasefilms
db.films.getShardDistribution()
```

ou dans `sh.status()` :

```
balancer
{ 'Currently enabled': 'yes', 'Currently running': 'no',
  'Migration Results for the last 24 hours': { '19': 'Success' } }
shardedDataDistribution
[ { ns: 'mabasefilms.films',
    shards: [
      { shardName: 'replicashard2', numOwnedDocuments: 96316, numOrphanedDocs: 0 },
      { shardName: 'replicashard1', numOwnedDocuments: 103684, numOrphanedDocs: 78398 } ] } ]
```

- **103 684** films sur replicashard1 et **96 316** sur replicashard2 : c'est équilibré (52 % / 48 %).
- 19 migrations réussies.
- **Orphelins (78 398)** : ce sont les documents déjà copiés vers replicashard2 mais pas encore supprimés de replicashard1. MongoDB les efface automatiquement après environ 15 minutes. Ils ne sont pas comptés dans les requêtes : `db.films.countDocuments()` renvoie bien `200000`.

### 9.5 Voir l'historique des migrations

```js
use config
db.changelog.find({ what: "moveChunk.commit" }).count()
19
```

Exemple de migration : de `MinKey` à `"Chasseur Empire 557934"`, 4 142 documents (1 Mo) envoyés de replicashard1 vers replicashard2.

### 9.6 Requête ciblée ou diffusée ?

```js
db.films.find({ titre: "Ombre Nuit 12" }).explain().queryPlanner.winningPlan.stage
'SINGLE_SHARD'          // filtre sur la clé → 1 seul shard interrogé

db.films.find({ genre: "Drame" }).explain().queryPlanner.winningPlan.stage
'SHARD_MERGE'           // pas la clé → tous les shards interrogés, puis fusion
```

>  Filtrer sur la **clé de sharding** permet de n'interroger qu'un shard, ce qui est beaucoup plus efficace.

### 9.7 Test : un shard tombe en panne

On arrête replicashard2 (Ctrl+C dans son terminal), puis on relance des requêtes depuis mongos :

```js
db.films.find({ titre: { $gte: "Retour", $lt: "Rêve" } }).limit(1)
//  OK : ces titres sont sur replicashard1

db.films.countDocuments({ genre: "Drame" }, { maxTimeMS: 8000 })
//  MaxTimeMSExpired : la requête a besoin des deux shards
```

→ Les données du shard en panne sont inaccessibles, mais le reste du cluster fonctionne. C'est pour ça qu'en production chaque shard est un replica set.

---

## 10. Arrêter le cluster

Ctrl+C dans chaque terminal, dans cet ordre : Router, Shard1, Shard2, ConfigSvr. Pour tout effacer : `rm -rf ~/tp-sharding`.

---

## 11. Questions — Réponses

### Q1 — Qu'est-ce que le sharding et pourquoi l'utiliser ?
Répartir les documents d'une collection sur plusieurs serveurs. On l'utilise quand un seul serveur ne suffit plus (volume, débit) : on ajoute des machines au lieu d'en acheter une plus puissante (scalabilité horizontale).

### Q2 — Différence entre sharding et réplication ?
- **Réplication** : les mêmes données sur plusieurs serveurs → disponibilité.
- **Sharding** : les données découpées entre serveurs → capacité.

En production, chaque shard est un replica set.

### Q3 — Composants d'une architecture shardée ?
- **Shards** : stockent les données
- **Config servers** : stockent les métadonnées
- **mongos** : routeur

### Q4 — Responsabilités des config servers (CSRS) ?
Stocker la carte du cluster dans la base `config` : la liste des shards, les collections shardées et leur clé, et **quel chunk est sur quel shard** (`config.chunks`). Le balancer tourne aussi sur eux. Sans eux, mongos ne sait plus où sont les données, d'où l'obligation de les répliquer.

### Q5 — Rôle du mongos ?
Le point d'entrée des clients. Il regarde la clé de sharding dans la requête, l'envoie au(x) bon(s) shard(s), puis fusionne les résultats. Il ne stocke rien, et on peut en lancer plusieurs.

### Q6 — Comment MongoDB choisit le shard d'un document ?
Valeur de la clé de sharding → chunk qui contient cette valeur → shard qui possède ce chunk (lu dans `config.chunks`).
Exemple du TP : un titre < `"Nuit Roi 651251"` va sur replicashard2, les autres sur replicashard1.

### Q7 — Qu'est-ce qu'une clé de sharding ? Pourquoi est-elle essentielle ?
C'est le champ qui sert à répartir les documents. Elle décide si les données sont bien équilibrées et si les requêtes sont ciblées (un shard) ou diffusées (tous les shards). Elle est difficile à changer après coup.

### Q8 — Critères d'une bonne clé ?
- **Cardinalité élevée** : beaucoup de valeurs différentes
- **Répartition uniforme** : pas une valeur qui concentre tous les documents
- **Non monotone** : ne doit pas toujours augmenter
- **Utilisée dans les requêtes** fréquentes

### Q9 — Qu'est-ce qu'un chunk ?
Une plage de valeurs de la clé `[min, max[`, stockée sur un seul shard. C'est l'unité qu'on déplace. Taille max par défaut : 128 Mo.

### Q10 — Comment fonctionne le splitting ?
Couper un chunk en deux plages plus petites. Seules les métadonnées changent, aucune donnée n'est déplacée. Depuis MongoDB 6, c'est le balancer qui découpe au moment de migrer. On l'a vu dans le TP : replicashard1 a gardé un gros chunk dont des morceaux de 1 Mo ont été détachés.

### Q11 — Que fait le balancer ?
Il surveille la répartition et **migre des chunks** du shard le plus chargé vers le moins chargé, automatiquement et en arrière-plan.

### Q12 — Quand et comment déplace-t-il des chunks ?
- **Quand** : l'écart de données entre deux shards dépasse environ 3 fois la taille d'un chunk.
- **Comment** : il copie la plage vers le shard destination, enregistre le changement dans les config servers, puis l'ancien shard supprime sa copie (les orphelins). Dans le TP : 19 migrations en 24 secondes.

### Q13 — Qu'est-ce qu'un hot shard ? Comment l'éviter ?
Un shard qui reçoit presque toute la charge pendant que les autres ne font rien. On l'évite avec une clé non monotone, une clé **hachée** ou une clé composée.

### Q14 — Problème d'une clé monotone ?
Avec une clé qui augmente toujours (date, compteur, ObjectId), chaque nouveau document va dans le **dernier chunk**, donc toujours sur le même shard : c'est un hot shard, et le balancer doit déplacer des données en permanence.

### Q15 — Activer le sharding ?
```js
sh.enableSharding("mabasefilms")
sh.shardCollection("mabasefilms.films", { titre: 1 })
```

### Q16 — Ajouter un nouveau shard ?
```bash
mongod --replSet replicashard3 --dbpath serv3 --shardsvr --port 20006
# puis rs.initiate(...) sur ce serveur
```
```js
sh.addShard("replicashard3/localhost:20006")   // depuis mongos
```
Le balancer lui envoie ensuite des chunks automatiquement.

### Q17 — Vérifier l'état du cluster ?
```js
sh.status()                          // vue d'ensemble
db.films.getShardDistribution()      // répartition d'une collection
sh.getBalancerState()                // balancer activé ?
sh.isBalancerRunning()               // en train de migrer ?
use config
db.chunks.find()                     // détail des chunks
db.changelog.find()                  // historique des migrations
```

### Q18 — Quand utiliser une clé hachée (hashed) ?
Quand la clé est monotone, ou pour répartir les écritures uniformément. Défaut : les requêtes par intervalle interrogent tous les shards.
```js
sh.shardCollection("mabasefilms.films", { titre: "hashed" })
```

### Q19 — Quand utiliser une clé par plages (ranged) ?
Quand on fait souvent des requêtes par intervalle (`$gt`, `$lt`, tri) sur la clé : les valeurs proches sont dans le même chunk, donc la requête reste ciblée. Il faut une clé non monotone.

### Q20 — Qu'est-ce que le zone sharding ?
Forcer certaines plages de la clé sur certains shards. Exemple : les clients européens sur des serveurs en Europe (latence, RGPD).
```js
sh.addShardToZone("replicashard1", "EU")
sh.updateZoneKeyRange("base.clients", { pays: "FR" }, { pays: "FS" }, "EU")
```

### Q21 — Requêtes multi-shards ?
Si le filtre ne contient pas la clé, mongos envoie la requête à **tous** les shards (scatter-gather), qui répondent en parallèle, puis il fusionne et trie les résultats. On le voit avec `explain()` : `SINGLE_SHARD` ou `SHARD_MERGE`.

### Q22 — Optimiser les requêtes ?
- Mettre la **clé de sharding dans les filtres**
- Créer des **index** adaptés
- Mettre `$match` en premier dans les agrégations
- Projeter seulement les champs utiles
- Vérifier avec `explain()`

### Q23 — Que se passe-t-il si un shard tombe ?
- Si le shard est un replica set à plusieurs nœuds : un secondaire devient primaire et ça continue.
- S'il est entièrement HS : ses données sont inaccessibles, mais les requêtes qui ne concernent que les autres shards marchent toujours (testé au § 9.7).

### Q24 — Sharder une collection existante ?
1. Choisir la clé
2. `db.films.createIndex({ titre: 1 })`
3. `sh.enableSharding("base")` puis `sh.shardCollection("base.films", { titre: 1 })`
4. Attendre que le balancer répartisse les données

Pour changer de clé plus tard : `reshardCollection`.

### Q25 — Outils pour diagnostiquer ?
- `sh.status()` et `getShardDistribution()` : répartition
- `config.changelog` : migrations et erreurs
- `explain()` : requête ciblée ou diffusée
- `db.currentOp()`, `mongostat`, `mongotop` : charge
- Logs de mongod et de mongos

---

## 12. Conclusion

- **Sharding** = répartir les données sur plusieurs serveurs pour passer à l'échelle.
- **Clé de sharding** = le choix le plus important : elle décide de l'équilibre et de la vitesse des requêtes.
- **Chunks** = plages de la clé, découpées et migrées automatiquement par le **balancer**.
- Dans le TP, on est passé de **1 chunk sur 1 shard** à une répartition **52 % / 48 %** en 19 migrations.
- En production, **chaque composant est répliqué** : sinon, la panne d'un shard rend ses données inaccessibles.
