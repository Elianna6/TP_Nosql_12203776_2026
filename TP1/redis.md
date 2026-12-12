# Redis (NoSQL clé-valeur)

> TP1 – Partie 1 : installer Redis, comprendre son fonctionnement et manipuler ses différentes structures de données.

---

## 1. Introduction

### 1.1 Les 4 familles NoSQL

Les bases NoSQL abandonnent le modèle en tables du SQL pour gagner en simplicité, en performance et en capacité à se répartir sur plusieurs machines. On distingue 4 familles :

| Famille | Principe | Exemples |
|---|---|---|
| **Clé-valeur** | une clé unique → une valeur, accès uniquement par la clé | **Redis**, Memcached, DynamoDB |
| **Documentaire** | une clé → un document JSON dont on peut interroger les champs | MongoDB, CouchDB |
| **Colonnes** | données rangées par familles de colonnes, pour de très gros volumes | Cassandra, HBase |
| **Graphe** | nœuds + relations entre eux | Neo4j |

### 1.2 Qu'est-ce que Redis ?

**Redis** (*REmote DIctionary Server*) est une base **clé-valeur** qui garde toutes ses données **en mémoire vive (RAM)**, ce qui la rend extrêmement rapide. Elle peut aussi sauvegarder ses données sur disque pour ne pas les perdre au redémarrage.

- **Fonctionnement** : client / serveur. Le serveur `redis-server` écoute sur le port **6379**, et on lui parle avec le client `redis-cli`.
- **Usages typiques** : cache, compteur de visites, sessions utilisateurs, classements, messagerie temps réel.
- **Particularité** : la valeur n'est pas forcément un simple texte. Ce peut être une **liste**, un **ensemble**, un **ensemble trié** ou un **hash**.

---

## 2. Installation

### 2.1 Installer Redis (Ubuntu)

```bash
sudo apt update
sudo apt install redis-server
```

Le service démarre automatiquement. Pour vérifier qu'il tourne :

```bash
sudo systemctl status redis-server
```

### 2.2 Se connecter au serveur

```bash
redis-cli -h 127.0.0.1 -p 6379
```

- `-h` : adresse du serveur (ici la machine locale)
- `-p` : port (6379 par défaut)

`redis-cli` tout court suffit aussi, puisque ce sont les valeurs par défaut.

### 2.3 Tester la connexion

```
127.0.0.1:6379> PING
PONG
```

Si le serveur répond `PONG`, tout fonctionne.

> Les commandes Redis ne sont **pas sensibles à la casse** (`SET` = `set`), mais les **clés le sont** (`User` ≠ `user`).

---

## 3. Les chaînes : clé → valeur

C'est l'utilisation de base : on range une valeur sous une clé.

| Commande | Rôle |
|---|---|
| `SET clé valeur` | crée la clé (ou écrase sa valeur) |
| `GET clé` | lit la valeur |
| `DEL clé` | supprime la clé |

```
127.0.0.1:6379> SET demo "bonjour"
OK
127.0.0.1:6379> SET user:1234 "khejia"
OK
127.0.0.1:6379> GET user:1234
"khejia"
127.0.0.1:6379> DEL user:1234
(integer) 1
127.0.0.1:6379> DEL user:1234
(integer) 0
```

- `DEL` renvoie le **nombre de clés supprimées** : 1 la première fois, 0 la seconde parce que la clé n'existe plus.
- Le nom `user:1234` est une **convention** (`type:id`) pour organiser les clés. Redis n'a ni table ni schéma.

---

## 4. Compteurs : INCR / DECR

**Exemple concret :** compter le nombre de visiteurs d'un site web par jour.

```
127.0.0.1:6379> SET visiteurs:13nov 0
OK
127.0.0.1:6379> INCR visiteurs:13nov
(integer) 1
127.0.0.1:6379> INCR visiteurs:13nov
(integer) 2
127.0.0.1:6379> INCRBY visiteurs:13nov 10
(integer) 12
127.0.0.1:6379> DECR visiteurs:13nov
(integer) 11
```

| Commande | Rôle |
|---|---|
| `INCR clé` | +1 |
| `DECR clé` | −1 |
| `INCRBY clé n` / `DECRBY clé n` | +n / −n |

> Ces opérations sont **atomiques** : même si 1 000 visiteurs arrivent en même temps, aucune incrémentation n'est perdue. Si la clé n'existe pas, `INCR` la crée à 0 avant d'ajouter 1.

---

## 5. Durée de vie d'une clé : EXPIRE / TTL

On peut demander à Redis de **supprimer une clé automatiquement** au bout d'un certain temps. C'est très utile pour un cache ou une session qui doit expirer.

```
127.0.0.1:6379> SET macle valeur
OK
127.0.0.1:6379> TTL macle
(integer) -1
127.0.0.1:6379> EXPIRE macle 120
(integer) 1
127.0.0.1:6379> TTL macle
(integer) 120
127.0.0.1:6379> PERSIST macle
(integer) 1
127.0.0.1:6379> TTL macle
(integer) -1
127.0.0.1:6379> TTL inexistante
(integer) -2
```

| Commande | Rôle |
|---|---|
| `EXPIRE clé secondes` | la clé sera supprimée dans *n* secondes |
| `TTL clé` | temps restant : `-1` = pas d'expiration, `-2` = clé inexistante |
| `PERSIST clé` | annule l'expiration |

Options de `EXPIRE clé secondes [NX|XX|GT|LT]` :

- `NX` : seulement si la clé n'a pas encore d'expiration
- `XX` : seulement si elle en a déjà une
- `GT` : seulement si la nouvelle durée est plus grande
- `LT` : seulement si la nouvelle durée est plus petite

---

## 6. Les structures de données

Redis ne stocke pas que des chaînes : une clé peut contenir une structure, et `TYPE clé` donne son type.

### 6.1 Les listes (List)

Une liste est **ordonnée** et accepte les **doublons**. On ajoute et on retire des éléments à gauche (début) ou à droite (fin).

```
127.0.0.1:6379> RPUSH mesCours "Services Web"
(integer) 1
127.0.0.1:6379> RPUSH mesCours "BDA"
(integer) 2
127.0.0.1:6379> LPUSH mesCours "NoSQL"
(integer) 3
127.0.0.1:6379> LRANGE mesCours 0 -1
1) "NoSQL"
2) "Services Web"
3) "BDA"
127.0.0.1:6379> LPOP mesCours
"NoSQL"
127.0.0.1:6379> RPOP mesCours
"BDA"
127.0.0.1:6379> LRANGE mesCours 0 -1
1) "Services Web"
```

| Commande | Rôle |
|---|---|
| `RPUSH` / `LPUSH` | ajoute à droite / à gauche (renvoie la nouvelle taille) |
| `RPOP` / `LPOP` | retire et renvoie l'élément de droite / de gauche |
| `LRANGE clé début fin` | affiche une partie de la liste (`0 -1` = toute la liste) |

> `RPUSH` + `LPOP` = une **file** (premier arrivé, premier servi). `LPUSH` + `LPOP` = une **pile**.

### 6.2 Les ensembles (Set)

Un ensemble a des éléments **tous différents** et **sans ordre**.

```
127.0.0.1:6379> SADD utilisateurs "Vincent" "Ines" "Marc"
(integer) 3
127.0.0.1:6379> SADD utilisateurs "Vincent"
(integer) 0
127.0.0.1:6379> SMEMBERS utilisateurs
1) "Vincent"
2) "Ines"
3) "Marc"
127.0.0.1:6379> SREM utilisateurs "Marc"
(integer) 1
```

Le second `SADD` renvoie `0` : « Vincent » est déjà présent, donc il n'est pas ajouté une deuxième fois.

**Opérations entre deux ensembles :**

```
127.0.0.1:6379> SADD admins "Ines" "Paul"
(integer) 2
127.0.0.1:6379> SUNION utilisateurs admins
1) "Paul"
2) "Vincent"
3) "Ines"
127.0.0.1:6379> SINTER utilisateurs admins
1) "Ines"
```

| Commande | Rôle |
|---|---|
| `SADD` / `SREM` | ajouter / retirer un élément |
| `SMEMBERS` | lister les éléments |
| `SUNION clé1 clé2` | union des deux ensembles |
| `SINTER clé1 clé2` | éléments communs |

### 6.3 Les ensembles triés (Sorted Set)

Chaque élément a un **score**, et Redis garde les éléments **triés par score**. C'est la structure parfaite pour un **classement**.

```
127.0.0.1:6379> ZADD score 19 "Ines"
(integer) 1
127.0.0.1:6379> ZADD score 20 "Khejia"
(integer) 1
127.0.0.1:6379> ZADD score 20 "Elianna"
(integer) 1
127.0.0.1:6379> ZRANGE score 0 -1
1) "Ines"
2) "Elianna"
3) "Khejia"
127.0.0.1:6379> ZREVRANGE score 0 -1 WITHSCORES
1) "Khejia"
2) "20"
3) "Elianna"
4) "20"
5) "Ines"
6) "19"
```

| Commande | Rôle |
|---|---|
| `ZADD clé score élément` | ajoute un élément avec son score |
| `ZRANGE clé 0 -1` | du plus petit score au plus grand |
| `ZREVRANGE clé 0 -1` | du plus grand au plus petit (= classement) |
| `WITHSCORES` | affiche aussi les scores |

> À score égal (Khejia et Elianna ont 20), Redis trie par ordre alphabétique.

### 6.4 Les hashs (Hash)

Un hash est **une clé qui contient plusieurs couples champ → valeur**, comme un objet. C'est idéal pour représenter un utilisateur.

```
127.0.0.1:6379> HSET user:11 username youhou
(integer) 1
127.0.0.1:6379> HSET user:11 age 31
(integer) 1
127.0.0.1:6379> HSET user:11 mail a@a.com
(integer) 1
127.0.0.1:6379> HGETALL user:11
1) "username"
2) "youhou"
3) "age"
4) "31"
5) "mail"
6) "a@a.com"
```

Plusieurs champs d'un coup :

```
127.0.0.1:6379> HMSET user:4 username "patrice" age 31 email a@b.com
OK
127.0.0.1:6379> HGETALL user:4
1) "username"
2) "patrice"
3) "age"
4) "31"
5) "email"
6) "a@b.com"
127.0.0.1:6379> HINCRBY user:4 age 4
(integer) 35
127.0.0.1:6379> HVALS user:4
1) "patrice"
2) "35"
3) "a@b.com"
```

| Commande | Rôle |
|---|---|
| `HSET clé champ valeur` | définit un champ (accepte aussi plusieurs couples) |
| `HMSET` | plusieurs champs d'un coup (ancienne syntaxe, `HSET` fait pareil) |
| `HGET clé champ` | lit un champ |
| `HGETALL clé` | tous les champs et valeurs |
| `HKEYS` / `HVALS` | seulement les noms / seulement les valeurs |
| `HINCRBY clé champ n` | incrémente un champ numérique |

> **Attention :** Attention aux fautes de frappe : `HMPSET` n'existe pas, et Redis répond `(error) ERR unknown command 'HMPSET'`.

---

## 7. Publish / Subscribe (messagerie)

Redis peut aussi servir de **système de messagerie** : des clients s'**abonnent** à un canal, et un autre client y **publie** des messages qu'ils reçoivent en direct.

**Pour tester, ouvrir 2 terminaux** connectés avec `redis-cli`.

**Terminal 2 : s'abonner**

```
127.0.0.1:6379> SUBSCRIBE mescours user:1
Reading messages... (press Ctrl-C to quit)
1) "subscribe"
2) "mescours"
3) (integer) 1
1) "subscribe"
2) "user:1"
3) (integer) 2
```

Le terminal reste en attente de messages.

**Terminal 1 : publier**

```
127.0.0.1:6379> PUBLISH mescours "Un nouveau cours de MONGODB"
(integer) 1
```

`(integer) 1` = nombre d'abonnés qui ont reçu le message.

**Terminal 2 : le message arrive immédiatement**

```
1) "message"
2) "mescours"
3) "Un nouveau cours de MONGODB"
```

**S'abonner avec un motif :**

```
127.0.0.1:6379> PSUBSCRIBE mes*
Reading messages... (press Ctrl-C to quit)
1) "psubscribe"
2) "mes*"
3) (integer) 1
```

→ reçoit les messages de tous les canaux qui commencent par `mes` (`mescours`, `messages`…).

> **Attention :** Les messages ne sont **pas stockés** : un client qui n'est pas abonné au moment de la publication ne les recevra jamais.

---

## 8. Commandes utiles

```
127.0.0.1:6379> KEYS *
1) "user:4"
2) "score"
3) "utilisateurs"
4) "visiteurs:13nov"
5) "demo"
6) "mesCours"
7) "admins"
8) "macle"
127.0.0.1:6379> KEYS user:*
1) "user:4"
127.0.0.1:6379> TYPE score
zset
127.0.0.1:6379> SELECT 1
OK
127.0.0.1:6379[1]>
```

| Commande | Rôle |
|---|---|
| `KEYS *` | liste toutes les clés (`KEYS user:*` pour filtrer) |
| `TYPE clé` | type de la valeur : `string`, `list`, `set`, `zset`, `hash` |
| `SELECT n` | change de base. Redis a 16 bases (0 à 15) et on est sur la **base 0** par défaut |
| `DBSIZE` | nombre de clés dans la base courante |

---

## 9. Récapitulatif

| Type | Commandes principales | Exemple d'usage |
|---|---|---|
| String | `SET` `GET` `DEL` `INCR` `DECR` `EXPIRE` `TTL` | cache, compteur |
| List | `RPUSH` `LPUSH` `LRANGE` `LPOP` `RPOP` | file d'attente, historique |
| Set | `SADD` `SMEMBERS` `SREM` `SUNION` `SINTER` | tags, utilisateurs uniques |
| Sorted Set | `ZADD` `ZRANGE` `ZREVRANGE` | classement, top 10 |
| Hash | `HSET` `HGETALL` `HINCRBY` `HVALS` | profil utilisateur |
| Pub/Sub | `PUBLISH` `SUBSCRIBE` `PSUBSCRIBE` | notifications temps réel |

---

## 10. Où se situe Redis parmi les familles NoSQL ?

| | Redis (clé-valeur) | MongoDB (documentaire) |
|---|---|---|
| Stockage | clé → valeur (ou structure) | documents JSON dans des collections |
| Accès | par la clé uniquement | requêtes sur n'importe quel champ |
| Où | en RAM | sur disque |
| Usage | cache, compteurs, sessions, temps réel | données métier |

---

## 11. Conclusion

Ce TP m'a permis d'installer Redis et de découvrir une base **clé-valeur en mémoire**. Redis est très simple (une clé → une valeur) mais offre des structures riches (listes, ensembles, classements, hashs), des opérations atomiques, l'expiration automatique des clés et un système de messagerie. On l'utilise rarement seul : il sert surtout de **cache** ou d'outil **temps réel**, en complément d'une base comme MongoDB qui stocke les données durablement.
