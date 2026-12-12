# MongoDB (NoSQL documentaire)

> TP1 – Partie 2 : installer MongoDB, importer une base de films et apprendre à l'interroger.

---

## 1. Introduction

### 1.1 Qu'est-ce que MongoDB ?

**MongoDB** est une base NoSQL **documentaire** : au lieu de lignes dans des tables, elle stocke des **documents JSON** (en interne du BSON, du JSON binaire).

| MongoDB | Équivalent SQL |
|---|---|
| Base (`lesfilms`) | Base de données |
| Collection (`films`) | Table |
| Document `{ ... }` | Ligne |
| Champ (`title`, `year`) | Colonne |

**Différences avec le SQL :**

- **pas de schéma fixe** : deux documents d'une même collection peuvent avoir des champs différents ;
- un document peut contenir des **sous-documents** et des **tableaux**, ce qui évite les jointures ;
- on interroge les données avec des **filtres écrits en JSON**.

### 1.2 Les outils

| Outil | Rôle |
|---|---|
| `mongod` | le serveur MongoDB (port **27017** par défaut) |
| `mongosh` | le client en ligne de commande  |
| **MongoDB Compass** | l'interface graphique |
| `mongoimport` | importer un fichier JSON/CSV dans une collection |

---

## 2. Installation (Ubuntu 24.04)

Documentation officielle :
- Serveur : https://www.mongodb.com/docs/manual/administration/install-community-linux/
- Shell : https://www.mongodb.com/docs/mongodb-shell/install/

### 2.1 Ajouter le dépôt MongoDB et installer

```bash
sudo apt install gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-9.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-9.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-9.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/9.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-9.0.list
sudo apt update
sudo apt install -y mongodb-org
```

Le paquet `mongodb-org` installe tout : le serveur `mongod`, le routeur `mongos`, le shell `mongosh` et les outils (`mongoimport`…).

>  Si la doc propose une version plus récente, remplacer `9.0` par celle-ci.

### 2.2 Démarrer le serveur

```bash
sudo systemctl start mongod
sudo systemctl status mongod     # doit afficher "active (running)"
sudo systemctl enable mongod     # (optionnel) démarrage automatique
```

### 2.3 Se connecter

```bash
mongosh
```

On arrive sur l'invite `test>` : par défaut, on est sur la base `test`.

> Avec **MongoDB Compass**, on se connecte avec l'URI `mongodb://localhost:27017`.

---

## 3. Premières commandes

```
test> show dbs                  // liste les bases et leur taille
                                // (au départ : admin, config, local)
test> use lesfilms              // change de base (elle est créée au 1er insert)
switched to db lesfilms

lesfilms> show collections      // liste les collections de la base
```

> Dans le shell, `db` = la base courante, et `db.films` = la collection `films` de cette base.

---

## 4. Importer les films

### 4.1 Importer films.json

Se placer dans le dossier qui contient `films.json`, puis lancer (dans un terminal normal, pas dans mongosh) :

```bash
mongoimport --db lesfilms --collection films --jsonArray --file films.json
```

| Option | Rôle |
|---|---|
| `--db lesfilms` | base de destination |
| `--collection films` | collection de destination |
| `--jsonArray` | le fichier est un tableau `[ {...}, {...} ]` |
| `--file` | chemin du fichier |

Résultat :

```
connected to: mongodb://localhost/
278 document(s) imported successfully. 0 document(s) failed to import.
```

### 4.2 Vérifier l'import

```
lesfilms> show collections
films
lesfilms> db.films.countDocuments()
278
```

### 4.3 Comprendre la structure d'un document

```
lesfilms> db.films.findOne()
```

```js
{
  _id: 'movie:74',
  title: 'La Guerre des Mondes',
  year: 2005,
  genre: 'Aventure',
  summary: '...',
  country: 'US',
  director: {                                   // ← sous-document
    _id: 'artist:488', last_name: 'Spielberg', first_name: 'Steven', birth_date: 1946
  },
  actors: [                                     // ← tableau de documents
    { last_name: 'Cruise', first_name: 'Tom', birth_date: 1962 },
    { last_name: 'Fanning', first_name: 'Dakota', birth_date: 1994 },
    ...
  ],
  grades: [                                     // ← tableau de notes
    { note: 65, grade: 'D' }, { note: 67, grade: 'B' }, ...
  ]
}
```

---

## 5. Requêtes

Syntaxe générale :

```js
db.collection.find( { filtre }, { projection } )
```

- **filtre** : quels documents garder (comme le `WHERE`)
- **projection** : quels champs afficher (comme le `SELECT`) : `1` = afficher, `0` = cacher

### 5.1 Filtrer sur un champ

```
lesfilms> db.films.find({ genre: "Action" })
lesfilms> db.films.countDocuments({ genre: "Action" })
36
```

→ SQL : `SELECT * FROM films WHERE genre = 'Action'`

### 5.2 Plusieurs conditions (ET)

Il suffit de mettre plusieurs champs dans le filtre :

```
lesfilms> db.films.countDocuments({ genre: "Action", country: "FR" })
3
lesfilms> db.films.find({ genre: "Action", country: "FR", year: 1963 }, { _id: 0, title: 1 })
[ { title: 'Les tontons flingueurs' } ]
```

### 5.3 Choisir les champs affichés (projection)

```
lesfilms> db.films.find({ genre: "Action", country: "FR" }, { _id: 0, title: 1, year: 1 })
[
  { title: "L'Homme de Rio", year: 1964 },
  { title: 'Nikita', year: 1990 },
  { title: 'Les tontons flingueurs', year: 1963 }
]
```

- `title: 1, year: 1` : n'affiche que ces champs
- `_id: 0` : cache l'identifiant, qui est affiché par défaut
- `{ grades: 0 }` : affiche tout **sauf** les notes

### 5.4 Opérateurs de comparaison

| Opérateur | Signification |
|---|---|
| `$gt` / `$gte` | > / ≥ |
| `$lt` / `$lte` | < / ≤ |
| `$ne` | ≠ |
| `$in` | dans une liste |

```
lesfilms> db.films.find({ year: { $lt: 1960 } }, { _id: 0, title: 1, year: 1 }).sort({ year: 1 }).limit(3)
[
  { title: 'Le Kid', year: 1921 },
  { title: "L'Aurore", year: 1927 },
  { title: 'M le maudit', year: 1931 }
]

lesfilms> db.films.find({ genre: { $in: ["Western", "Guerre"] } }, { _id: 0, title: 1, genre: 1 })
[
  { title: 'Impitoyable', genre: 'Western' },
  { title: 'Le Bon, la Brute et le Truand', genre: 'Western' },
  { title: "L'Armée des ombres", genre: 'Guerre' },
  { title: 'The Revenant', genre: 'Western' }
]
```

### 5.5 Trier et limiter

```
lesfilms> db.films.find({}, { _id: 0, title: 1, year: 1 }).sort({ year: -1 }).limit(3)
[
  { title: 'Atlantique', year: 2019 },
  { title: 'An Officer and a Spy', year: 2019 },
  { title: 'Star Wars, épisode IX', year: 2019 }
]
```

- `sort({ year: 1 })` : croissant / `sort({ year: -1 })` : décroissant
- `limit(n)` : garde les *n* premiers résultats

### 5.6 Chercher dans un sous-document (notation pointée)

```
lesfilms> db.films.find({ "director.last_name": "Tarantino" }, { _id: 0, title: 1 })
[
  { title: 'Kill Bill : Volume 1' }, { title: 'Kill Bill : Volume 2' },
  { title: 'Reservoir Dogs' }, { title: 'Jackie Brown' }, { title: 'Pulp Fiction' },
  { title: 'Inglourious Basterds' }, { title: 'Django Unchained' }
]
```

>  Avec un point dans le nom du champ, les **guillemets sont obligatoires** : `"director.last_name"`.

### 5.7 Chercher dans un tableau

MongoDB regarde **chaque élément** du tableau :

```
lesfilms> db.films.find({ "actors.last_name": "DiCaprio" }, { _id: 0, title: 1, year: 1 })
[
  { title: 'Titanic', year: 1997 },
  { title: 'Inception', year: 2010 },
  { title: 'Django Unchained', year: 2012 },
  { title: 'The Revenant', year: 2015 }
]

lesfilms> db.films.find({ "actors.last_name": "DiCaprio", year: 1997 }, { _id: 0, title: 1 })
[ { title: 'Titanic' } ]
```

Au moins une note ≥ 95 :

```
lesfilms> db.films.find({ "grades.note": { $gte: 95 } }, { _id: 0, title: 1 }).limit(3)
[
  { title: "2001 l'Odyssée de l'espace" },
  { title: 'Indiana Jones et la dernière croisade' },
  { title: 'Taxi Driver' }
]
```

**Toutes** les notes ≥ 50, c'est-à-dire aucune note < 50 :

```
lesfilms> db.films.countDocuments({ grades: { $not: { $elemMatch: { note: { $lt: 50 } } } } })
16
```

>  `$elemMatch` teste les conditions **sur un même élément** du tableau. `$not` inverse le résultat.

### 5.8 OU logique : $or

```
lesfilms> db.films.countDocuments({ $or: [ { "actors.last_name": "DiCaprio" }, { year: 1997 } ] })
9
```

→ films avec DiCaprio **ou** sortis en 1997.

### 5.9 Valeurs distinctes et existence d'un champ

```
lesfilms> db.films.distinct("genre")
[
  'Action', 'Adventure', 'Aventure', 'Comedy', 'Comédie', 'Crime', 'Drama',
  'Drame', 'Fantastique', 'Fantasy', 'Guerre', 'Histoire', 'Horreur', 'Musique',
  'Mystery', 'Mystère', 'Romance', 'Science Fiction', 'Science-Fiction',
  'Thriller', 'War', 'Western'
]

lesfilms> db.films.distinct("grades.grade")
[ 'A', 'B', 'C', 'D', 'E', 'F' ]

lesfilms> db.films.countDocuments({ summary: { $exists: false } })
0
```

> On voit « Drame » **et** « Drama » : comme il n'y a pas de schéma, MongoDB ne vérifie pas la cohérence des données saisies.

---

## 6. Modifier un document

```
lesfilms> db.films.updateOne({ _id: "movie:11" }, { $set: { vu: true } })
{ acknowledged: true, matchedCount: 1, modifiedCount: 1, ... }

lesfilms> db.films.findOne({ _id: "movie:11" }, { _id: 0, title: 1, vu: 1 })
{ title: 'La Guerre des étoiles', vu: true }
```

`$set` ajoute ou modifie un champ. Ce film a maintenant un champ `vu` que les autres n'ont pas : c'est possible parce qu'il n'y a pas de schéma.

---

## 7. Agrégations

Le **pipeline d'agrégation** enchaîne des étapes, chacune travaillant sur le résultat de la précédente (l'équivalent de `GROUP BY`, `ORDER BY`… en SQL).

### 7.1 Nombre de films par pays

```
lesfilms> db.films.aggregate([
  { $group: { _id: "$country", nb: { $sum: 1 } } },
  { $sort: { nb: -1 } },
  { $limit: 5 }
])
[
  { _id: 'US', nb: 144 },
  { _id: 'FR', nb: 58 },
  { _id: 'GB', nb: 22 },
  { _id: 'IT', nb: 7 },
  { _id: 'CA', nb: 7 }
]
```

| Étape | Rôle |
|---|---|
| `$group` | regroupe par pays (`"$country"` = valeur du champ) et compte (`$sum: 1`) |
| `$sort` | trie par nombre décroissant |
| `$limit` | garde les 5 premiers |

### 7.2 Films les mieux notés (moyenne)

```
lesfilms> db.films.aggregate([
  { $unwind: "$grades" },
  { $group: { _id: "$title", moyenne: { $avg: "$grades.note" } } },
  { $sort: { moyenne: -1 } },
  { $limit: 3 }
])
[
  { _id: 'Jurassic Park', moyenne: 89.25 },
  { _id: "Les Aventuriers de l'arche perdue", moyenne: 84.75 },
  { _id: "Out of Africa : Souvenirs d'Afrique", moyenne: 83.75 }
]
```

`$unwind` « déplie » le tableau `grades` : un film avec 4 notes devient 4 documents, un par note. On peut ensuite calculer la moyenne avec `$avg`.

---

## 8. Index

Sans index, MongoDB lit **tous** les documents pour répondre à une requête. Un index sur `year` accélère les recherches par année :

```
lesfilms> db.films.createIndex({ year: 1 })
year_1

lesfilms> db.films.find({ year: 1997 }).explain().queryPlanner.winningPlan
{ stage: 'FETCH', inputStage: 'IXSCAN', index: 'year_1' }
```

`IXSCAN` = la requête utilise l'index. Sans index, on verrait `COLLSCAN`, c'est-à-dire un parcours de toute la collection.

---

## 9. Récapitulatif

| MongoDB | SQL |
|---|---|
| `db.films.find({})` | `SELECT * FROM films` |
| `find({ genre: "Action" })` | `WHERE genre = 'Action'` |
| `find({ a: 1, b: 2 })` | `WHERE a = 1 AND b = 2` |
| `find({ $or: [ {...}, {...} ] })` | `WHERE ... OR ...` |
| `find({}, { title: 1, _id: 0 })` | `SELECT title` |
| `find({ year: { $lt: 1960 } })` | `WHERE year < 1960` |
| `.sort({ year: -1 }).limit(3)` | `ORDER BY year DESC LIMIT 3` |
| `countDocuments()` | `SELECT COUNT(*)` |
| `distinct("genre")` | `SELECT DISTINCT genre` |
| `updateOne({...}, { $set: {...} })` | `UPDATE ... SET ...` |
| `aggregate([{ $group }, { $sort }])` | `GROUP BY ... ORDER BY ...` |
| `find({ "director.last_name": "X" })` | jointure |

---

## 10. Conclusion

Ce TP m'a permis d'installer MongoDB, d'importer une base de 278 films et de l'interroger : filtres, projections, tris, recherches dans les sous-documents et les tableaux, agrégations et index. Le modèle **documentaire** permet de stocker un objet complet (film + réalisateur + acteurs + notes) dans un seul document et de l'interroger sans jointure. En contrepartie, l'absence de schéma laisse passer des incohérences (« Drame » / « Drama ») que l'application doit gérer.
