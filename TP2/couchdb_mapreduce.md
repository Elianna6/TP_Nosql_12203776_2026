# CouchDB et MapReduce

> TP2 – Partie 1 : découvrir CouchDB, comprendre le principe du MapReduce et l'appliquer, d'abord sur une base de films, puis sur une matrice de liens entre pages web.

---

## 1. Présentation de CouchDB

**CouchDB** est une base NoSQL **documentaire** développée par Apache, comme MongoDB : les données sont des **documents JSON**.

Ce qui la distingue :

| Caractéristique | Explication |
|---|---|
| **API HTTP / REST** | on parle à CouchDB uniquement avec des requêtes HTTP (`GET`, `PUT`, `POST`, `DELETE`), via `curl`, Postman ou un navigateur. Il n'y a pas de langage ni de shell spécifique. |
| **Interface web Fauxton** | une interface graphique incluse, accessible à `http://localhost:5984/_utils` |
| **Révisions (`_rev`)** | chaque modification d'un document crée une nouvelle révision. Pour modifier un document, il faut donner sa révision actuelle, ce qui évite d'écraser le travail de quelqu'un d'autre. |
| **Vues MapReduce** | pour interroger les données, on écrit des fonctions **map** et **reduce** en JavaScript. |
| **Réplication** | CouchDB synchronise facilement plusieurs bases, même hors ligne. |

### Équivalences avec le HTTP

| Action | Méthode HTTP | URL |
|---|---|---|
| Créer une base | `PUT` | `/films` |
| Créer un document avec un id choisi | `PUT` | `/films/mon_id` |
| Créer un document avec un id automatique | `POST` | `/films` |
| Lire un document | `GET` | `/films/mon_id` |
| Modifier un document | `PUT` (avec `_rev`) | `/films/mon_id` |
| Supprimer un document | `DELETE` | `/films/mon_id?rev=...` |
| Insérer plusieurs documents | `POST` | `/films/_bulk_docs` |

Documentation : une fois CouchDB lancé, elle est disponible à `http://127.0.0.1:5984/_utils/docs/`.

---

## 2. Installation avec Docker

### 2.1 Lancer CouchDB

```bash
docker run -d --name couchdbdemo -e COUCHDB_USER=khejia -e COUCHDB_PASSWORD=test -p 5984:5984 couchdb
```

| Option | Rôle |
|---|---|
| `-d` | lance le conteneur en arrière-plan |
| `--name couchdbdemo` | nom du conteneur |
| `-e COUCHDB_USER=...` / `-e COUCHDB_PASSWORD=...` | identifiants de l'administrateur |
| `-p 5984:5984` | rend le port 5984 du conteneur accessible sur la machine |
| `couchdb` | image officielle (téléchargée automatiquement la première fois) |

Vérifier que le conteneur tourne :

```bash
docker ps
```

```
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                    NAMES
1fb5dcb06656   couchdb   "tini -- /docker-ent…"   14 seconds ago   Up 13 seconds   0.0.0.0:5984->5984/tcp   couchdbdemo
```

> Pour l'arrêter : `docker stop couchdbdemo`. Pour le relancer plus tard : `docker start couchdbdemo`.

### 2.2 Tester la connexion

```bash
curl -X GET http://khejia:test@localhost:5984
```

```json
{"couchdb":"Welcome","version":"3.5.3","git_sha":"7a1f97558","uuid":"...","features":["access-ready","partitioned","pluggable-storage-engines","reshard","scheduler"],"vendor":{"name":"The Apache Software Foundation"}}
```

L'identifiant et le mot de passe sont passés directement dans l'URL : `http://utilisateur:motdepasse@hôte:port`.

### 2.3 Interface graphique (Fauxton)

Ouvrir `http://localhost:5984/_utils` dans un navigateur et se connecter avec `khejia` / `test`. On peut y créer des bases, voir les documents et écrire des vues MapReduce à la souris.

---

## 3. Manipuler les documents avec curl

### 3.1 Créer une base

```bash
curl -X PUT http://khejia:test@localhost:5984/films
```

```json
{"ok":true}
```

### 3.2 Créer un document (PUT, id choisi)

```bash
curl -X PUT http://khejia:test@localhost:5984/films/doc -d '{"cle":"valeur"}'
```

```json
{"ok":true,"id":"doc","rev":"1-0f3beea1048634b34d8091e22ab3c6fb"}
```

`rev` est la **révision** du document. Le `1-` signifie que c'est la première version.

### 3.3 Lire un document

```bash
curl -X GET http://khejia:test@localhost:5984/films/doc
```

```json
{"_id":"doc","_rev":"1-0f3beea1048634b34d8091e22ab3c6fb","cle":"valeur"}
```

### 3.4 Lire les informations de la base

```bash
curl -X GET http://khejia:test@localhost:5984/films
```

```json
{"db_name":"films","doc_count":1,"doc_del_count":0,"sizes":{"file":20820,"external":16,"active":260}, ...}
```

### 3.5 Modifier un document

Si on renvoie un `PUT` sur un document existant **sans sa révision**, CouchDB refuse :

```bash
curl -X PUT http://khejia:test@localhost:5984/films/doc -d '{"cle":"nouvelle"}'
```

```json
{"error":"conflict","reason":"Document update conflict."}
```

Il faut indiquer la révision actuelle dans `_rev` :

```bash
curl -X PUT http://khejia:test@localhost:5984/films/doc -d '{"_rev":"1-0f3beea1048634b34d8091e22ab3c6fb","cle":"nouvelle valeur"}'
```

```json
{"ok":true,"id":"doc","rev":"2-01bba4f7a382fc9ee328157203e1f2bb"}
```

La révision passe à `2-...`. C'est le mécanisme de CouchDB pour éviter que deux personnes s'écrasent mutuellement leurs modifications.

### 3.6 Créer un document avec un id automatique (POST)

```bash
curl -X POST http://khejia:test@localhost:5984/films -H "Content-Type: application/json" -d '{"title":"Test","year":2024}'
```

```json
{"ok":true,"id":"222cc4fa9134236be8cb15e07f000ead","rev":"1-11d04e237a024b1bf194af8902f60d9c"}
```

On peut aussi envoyer le contenu d'un fichier avec `-d @fichier.json` :

```bash
curl -X POST http://khejia:test@localhost:5984/films -d @movie:10098.json -H "Content-Type: application/json"
```

### 3.7 Supprimer un document

```bash
curl -X DELETE "http://khejia:test@localhost:5984/films/doc?rev=2-01bba4f7a382fc9ee328157203e1f2bb"
```

```json
{"ok":true,"id":"doc","rev":"3-5377496fe474a5f742c27e6a642f9857"}
```

Le document n'est pas effacé physiquement : il est marqué comme supprimé (nouvelle révision).

```bash
curl -X GET http://khejia:test@localhost:5984/films/doc
```

```json
{"error":"not_found","reason":"deleted"}
```

### 3.8 Importer toute la collection de films (_bulk_docs)

Le fichier `films_couchdb.json` contient 278 films, au format attendu par `_bulk_docs` :

```json
{ "docs": [ { "_id": "movie:11", "title": "La Guerre des étoiles", ... }, ... ] }
```

```bash
curl -X POST http://khejia:test@localhost:5984/films/_bulk_docs -d @films_couchdb.json -H "Content-Type: application/json"
```

```json
[{"ok":true,"id":"movie:11","rev":"1-c404285f..."},{"ok":true,"id":"movie:24","rev":"1-7f851a64..."}, ...]
```

> **Attention :** la commande doit être lancée dans le dossier qui contient `films_couchdb.json` (ou il faut donner le chemin complet après le `@`).

Vérification :

```bash
curl -X GET http://khejia:test@localhost:5984/films
```

```json
{"db_name":"films","doc_count":278, ...}
```

Lire un film par son identifiant :

```bash
curl -X GET http://khejia:test@localhost:5984/films/movie:10098
```

```json
{
  "_id": "movie:10098",
  "_rev": "1-a9ad1a0a8ec461bac3ce06dee5b3e6a4",
  "title": "Le Kid",
  "year": 1921,
  "genre": "Comédie",
  "summary": "Un pauvre vitrier recueille un enfant abandonné par sa mère ...",
  "country": "US",
  "director": { "_id": "artist:13848", "last_name": "Chaplin", "first_name": "Charlie", "birth_date": 1889 },
  "actors": [
    { "last_name": "Chaplin", "first_name": "Charlie", "birth_date": 1889 },
    { "last_name": "Coogan", "first_name": "Jackie", "birth_date": 1914 }
  ]
}
```

---

## 4. Le principe du MapReduce

### 4.1 Le problème

On veut répondre à une question du type « **combien de films par année ?** » sur une très grande quantité de documents, potentiellement répartis sur des centaines de serveurs. Impossible de tout ramener sur une seule machine.

MapReduce, inventé par Google pour son moteur de recherche, découpe le travail en **deux fonctions simples** que l'on peut exécuter en parallèle partout.

### 4.2 Les 3 étapes

```
 Documents            MAP                    TRI / REGROUPEMENT          REDUCE
                (sur chaque doc)              (fait par le système)     (par clé)

 Le Kid, 1921  ──►  (1921, "Le Kid")    ──►  1921 : ["Le Kid"]       ──►  (1921, 1)
 Titanic, 1997 ──►  (1997, "Titanic")        1997 : ["Titanic",      ──►  (1997, 6)
 Jackie Brown  ──►  (1997, "Jackie Brown")           "Jackie Brown",
   1997                                               ...]
 ...           ──►  ...                      ...                      ──►  ...
```

1. **Map** : appliquée **à chaque document, indépendamment des autres**. Elle transforme le document en zéro, une ou plusieurs paires **(clé, valeur)** avec la fonction `emit(clé, valeur)`. La clé est ce sur quoi on veut regrouper.
2. **Tri et regroupement** (*shuffle*) : fait automatiquement par le système. Toutes les valeurs qui ont la **même clé** sont rassemblées et envoyées au même endroit.
3. **Reduce** : appliquée **à chaque groupe**. Elle reçoit une clé et la liste de ses valeurs, et les résume en une seule valeur (somme, nombre, moyenne…).

> **Analogie :** dépouiller une élection dans plusieurs bureaux de vote. Chaque bureau lit ses bulletins un par un (**map** : un bulletin → « candidat X : 1 voix »). On regroupe les résultats par candidat (**tri**), puis on additionne (**reduce**). Les bureaux travaillent en parallèle, ce qui rend le dépouillement beaucoup plus rapide.

### 4.3 Pourquoi c'est efficace

- La fonction **map** ne dépend que d'un document : chaque serveur peut l'appliquer à **sa partie** des données, en parallèle.
- La fonction **reduce** peut être appliquée **par morceaux** : on réduit sur chaque serveur, puis on réduit les résultats intermédiaires entre eux. Il faut donc que reduce donne le même résultat qu'on l'applique en une fois ou en plusieurs étapes (comme une somme).
- On ne déplace sur le réseau que des petits résultats, pas les documents entiers.

> C'est l'équivalent d'un `GROUP BY` en SQL : `SELECT year, COUNT(*) FROM films GROUP BY year`. La clé émise par map joue le rôle du `GROUP BY`, et reduce celui du `COUNT`.

### 4.4 MapReduce dans CouchDB : les vues

Dans CouchDB, une requête MapReduce s'appelle une **vue**. Elle est enregistrée dans un document spécial, le **design document** (`_design/...`).

- La fonction **map est obligatoire**. La fonction **reduce est facultative** : sans elle, on obtient simplement la liste des paires (clé, valeur) triées par clé, ce qui sert déjà d'**index**.
- CouchDB calcule la vue **une fois**, puis la met à jour automatiquement quand des documents changent. Les requêtes suivantes sont donc très rapides.
- Les résultats sont **toujours triés par clé**.

---

## 5. Vues MapReduce sur les films

### 5.1 Créer une vue avec l'interface Fauxton

1. Ouvrir la base `films`.
2. Cliquer sur **+** à côté de **Design Documents**, puis sur **New View**.
3. Donner un nom au design document (par exemple `stats`) et à la vue (par exemple `par_annee`).
4. Écrire la fonction **map**, puis choisir la fonction **reduce** : aucune (`NONE`), une fonction intégrée (`_count`, `_sum`, `_stats`) ou une fonction personnalisée (`CUSTOM`).
5. Cliquer sur **Save Document and Build Index**.
6. Pour voir le résultat réduit, aller dans **Options**, cocher **Reduce**, puis choisir le niveau de regroupement (**Group Level** : exact).

> Quand on enregistre la vue, le résultat affiché est celui du **map seul**. Le reduce ne s'applique que si on coche **Reduce** dans les options.

### 5.2 Créer une vue avec curl

La même vue peut être créée en envoyant le design document :

```bash
curl -X PUT http://khejia:test@localhost:5984/films/_design/stats -d '{
  "views": {
    "par_annee": {
      "map": "function (doc) { emit(doc.year, doc.title); }",
      "reduce": "_count"
    }
  }
}'
```

Et on l'interroge avec :

```
GET /films/_design/stats/_view/par_annee
```

### 5.3 Premier essai : une map minimale

```javascript
function (doc) {
  emit(doc._id, 44);
}
```

Pour chaque document, on émet son identifiant comme clé et une valeur fixe (44). Cela montre que la map est bien appelée **une fois par document** : on obtient 278 lignes.

### 5.4 Exemple 1 : nombre de films par année

**Map** : extraire l'année (clé) et le titre (valeur).

```javascript
function (doc) {
  emit(doc.year, doc.title);
}
```

Résultat de la map seule (`?reduce=false`), trié par année :

```bash
curl "http://khejia:test@localhost:5984/films/_design/stats/_view/par_annee?reduce=false&limit=3"
```

```json
{"total_rows":278,"offset":0,"rows":[
{"id":"movie:10098","key":1921,"value":"Le Kid"},
{"id":"movie:631","key":1927,"value":"L'Aurore"},
{"id":"movie:832","key":1931,"value":"M le maudit"}
]}
```

Tous les films d'une année précise (`?key=1997`) :

```json
{"total_rows":278,"offset":161,"rows":[
{"id":"movie:184","key":1997,"value":"Jackie Brown"},
{"id":"movie:2817","key":1997,"value":"On connaît la chanson"},
{"id":"movie:330","key":1997,"value":"Le monde perdu : Jurassic Park"},
{"id":"movie:563","key":1997,"value":"Starship Troopers"},
{"id":"movie:597","key":1997,"value":"Titanic"},
{"id":"movie:754","key":1997,"value":"Volte/Face"}
]}
```

**Reduce** : compter les valeurs de chaque groupe.

#### Le piège du rereduce

La première idée est de compter la longueur de la liste :

```javascript
function (keys, values) {
  return values.length;
}
```

Elle donne pourtant de **faux résultats** :

```bash
curl "http://khejia:test@localhost:5984/films/_design/stats/_view/par_annee"
```

```json
{"rows":[ {"key":null,"value":2} ]}
```

On obtient 2 au lieu de 278 films au total, et `?key=1997&group=true` donne 2 au lieu de 6.

**Pourquoi ?** Comme expliqué au § 4.3, CouchDB applique reduce **par morceaux**. Il réduit d'abord des paquets de lignes, puis rappelle reduce **sur les résultats intermédiaires** : c'est le **rereduce**. Au deuxième passage, `values` ne contient plus des titres mais des nombres déjà calculés (par exemple `[22, 22, 23, ...]`). `values.length` compte alors le nombre de paquets au lieu de les additionner.

CouchDB indique dans quel cas on se trouve grâce au 3ᵉ paramètre, `rereduce` :

```javascript
function (keys, values, rereduce) {
  if (rereduce) {
    return sum(values);      // 2e passage : on additionne les comptes intermédiaires
  }
  return values.length;      // 1er passage : on compte les titres
}
```

Résultat correct :

```json
{"rows":[ {"key":null,"value":278} ]}
```

**Le plus simple** est d'utiliser la fonction intégrée **`_count`**, qui gère ce cas toute seule :

```javascript
_count
```

#### Le paramètre group

| Requête | Résultat |
|---|---|
| `?reduce=false` | les lignes de la map, sans reduce |
| sans option | **un seul** résultat pour toute la vue (`key: null`, 278 films) |
| `?group=true` | un résultat **par clé**, c'est-à-dire par année |
| `?key=1997&group=true` | le résultat pour une seule clé |
| `?startkey=2000&endkey=2002&group=true` | un intervalle de clés |

```bash
curl "http://khejia:test@localhost:5984/films/_design/stats/_view/par_annee?group=true&limit=5"
```

```json
{"rows":[
{"key":1921,"value":1},
{"key":1927,"value":1},
{"key":1931,"value":1},
{"key":1936,"value":2},
{"key":1937,"value":1}
]}
```

```bash
curl "http://khejia:test@localhost:5984/films/_design/stats/_view/par_annee?startkey=2000&endkey=2002&group=true"
```

```json
{"rows":[
{"key":2000,"value":5},
{"key":2001,"value":3},
{"key":2002,"value":5}
]}
```

### 5.5 Exemple 2 : nombre de films par acteur

Un film a **plusieurs** acteurs : la map peut faire **plusieurs `emit`** pour un même document.

**Map**

```javascript
function (doc) {
  for (var i = 0; i < doc.actors.length; i++) {
    emit({"prenom": doc.actors[i].first_name, "nom": doc.actors[i].last_name}, doc.title);
  }
}
```

La clé est ici un **objet** (prénom + nom). Résultat de la map seule (1 633 lignes, une par couple acteur-film) :

```json
{"total_rows":1633,"offset":0,"rows":[
{"id":"movie:1443","key":{"prenom":"A.J.","nom":"Cook"},"value":"Virgin suicides"},
{"id":"movie:155","key":{"prenom":"Aaron","nom":"Eckhart"},"value":"The Dark Knight : Le Chevalier noir"},
{"id":"movie:46738","key":{"prenom":"Abdelghafour","nom":"Elaaziz"},"value":"Incendies"}
]}
```

**Reduce** : `_count`, pour la même raison que plus haut.

```bash
curl "http://khejia:test@localhost:5984/films/_design/stats/_view/par_acteur?group=true"
```

Les acteurs qui apparaissent dans le plus de films (1 210 acteurs différents) :

| Acteur | Nombre de films |
|---|---|
| Harrison Ford | 13 |
| Robert De Niro | 8 |
| Al Pacino | 7 |
| Kirsten Dunst | 7 |
| Carrie Fisher | 6 |

> Avec le reduce `values.length`, chaque acteur apparaissait avec 1 ou 2 films seulement, à cause du rereduce.

**Variante avec une clé tableau** : `emit([nom, prénom], titre)`. Les clés tableau sont triées élément par élément, ce qui permet de chercher tous les « Ford » d'un coup :

```bash
curl -G "http://khejia:test@localhost:5984/films/_design/stats/_view/par_acteur_tab" \
  --data-urlencode 'startkey=["Ford"]' --data-urlencode 'endkey=["Ford",{}]' --data-urlencode 'reduce=false'
```

```json
{"rows":[
{"id":"movie:3767","key":["Ford","Glenn"],"value":"Gilda"},
{"id":"movie:10675","key":["Ford","Harrison"],"value":"Frantic"},
{"id":"movie:11","key":["Ford","Harrison"],"value":"La Guerre des étoiles"},
...
]}
```

### 5.6 Fonctions reduce intégrées

| Fonction | Résultat |
|---|---|
| `_count` | nombre de lignes |
| `_sum` | somme des valeurs (numériques) |
| `_stats` | somme, nombre, min, max et somme des carrés |

Exemple : nombre de films par genre avec `emit(doc.genre, 1)` et `_sum` :

| Genre | Films |
|---|---|
| Drame | 96 |
| Action | 36 |
| Crime | 29 |
| Comédie | 25 |
| Aventure | 22 |

---

## 6. Aux origines du MapReduce : la matrice des liens du web

### 6.1 Le contexte : PageRank

Google a créé MapReduce pour calculer le **PageRank**, l'importance de chaque page web. On représente le web par une matrice **M** de taille N × N, avec N le nombre de pages (des milliards) :

- $M_{ij}$ = poids du lien de la page $P_i$ vers la page $P_j$ (0 s'il n'y a pas de lien).

Une telle matrice ne tient sur aucune machine. Mais elle est **creuse** : chaque page n'a que quelques dizaines de liens, donc presque toutes les cases valent 0. **On ne stocke que les cases non nulles.**

Exemple utilisé pour les tests (4 pages) :

|      | P1  | P2  | P3  | P4  |
|------|-----|-----|-----|-----|
| **P1** | 0   | 0.5 | 0.5 | 0   |
| **P2** | 0   | 0   | 1.0 | 0   |
| **P3** | 0.6 | 0   | 0   | 0.4 |
| **P4** | 0.3 | 0.3 | 0.4 | 0   |

### 6.2 Question 1 : modèle de documents

#### Modèle A : un document par page (une ligne de la matrice)

Chaque document représente la page $P_i$, c'est-à-dire la ligne $i$, et contient la liste de ses **liens sortants non nuls** :

```json
{ "_id": "P1", "liens": [ { "vers": "P2", "poids": 0.5 }, { "vers": "P3", "poids": 0.5 } ] }
{ "_id": "P2", "liens": [ { "vers": "P3", "poids": 1.0 } ] }
{ "_id": "P3", "liens": [ { "vers": "P1", "poids": 0.6 }, { "vers": "P4", "poids": 0.4 } ] }
{ "_id": "P4", "liens": [ { "vers": "P1", "poids": 0.3 }, { "vers": "P2", "poids": 0.3 }, { "vers": "P3", "poids": 0.4 } ] }
```

- `_id` = la page $P_i$ (numéro de ligne $i$)
- `vers` = la page $P_j$ (numéro de colonne $j$)
- `poids` = $M_{ij}$
- Une case absente vaut 0.

C'est le modèle naturel pour le web : une page web connaît ses liens sortants. La collection **C** est l'ensemble de ces documents.

#### Modèle B : un document par lien (une case non nulle)

```json
{ "_id": "P3-P1", "i": "P3", "j": "P1", "poids": 0.6 }
```

Chaque document est un triplet $(i, j, M_{ij})$. Il est utile quand une page a énormément de liens (un document trop gros) ou quand les liens arrivent au fil de l'eau. Les données d'une même ligne sont alors **éclatées** sur plusieurs documents, voire sur plusieurs serveurs.

**Insertion du modèle A dans CouchDB :**

```bash
curl -X PUT http://khejia:test@localhost:5984/pages
curl -X POST http://khejia:test@localhost:5984/pages/_bulk_docs -H "Content-Type: application/json" -d '{"docs": [
 {"_id": "P1", "liens": [ {"vers": "P2", "poids": 0.5}, {"vers": "P3", "poids": 0.5} ]},
 {"_id": "P2", "liens": [ {"vers": "P3", "poids": 1.0} ]},
 {"_id": "P3", "liens": [ {"vers": "P1", "poids": 0.6}, {"vers": "P4", "poids": 0.4} ]},
 {"_id": "P4", "liens": [ {"vers": "P1", "poids": 0.3}, {"vers": "P2", "poids": 0.3}, {"vers": "P3", "poids": 0.4} ]}
]}'
```

### 6.3 Question 2 : norme de chaque ligne

La ligne $i$ est un vecteur $V_i = (M_{i1}, \dots, M_{iN})$. Sa norme vaut :

$$\|V_i\| = \sqrt{M_{i1}^2 + M_{i2}^2 + \dots + M_{iN}^2}$$

Les cases nulles ne comptent pas dans la somme, donc on n'a besoin que des liens stockés.

**Raisonnement MapReduce :**

- **Map** : pour chaque lien $(i \to j)$ de poids $M_{ij}$, émettre la clé $i$ et la valeur $M_{ij}^2$.
- **Tri** : tous les carrés d'une même ligne $i$ sont regroupés.
- **Reduce** : additionner les carrés, ce qui donne $\sum_j M_{ij}^2$.
- **Fin** : prendre la racine carrée.

**Map**

```javascript
function (doc) {
  for (var k = 0; k < doc.liens.length; k++) {
    emit(doc._id, doc.liens[k].poids * doc.liens[k].poids);
  }
}
```

**Reduce**

```javascript
_sum
```

On utilise `_sum` (ou `function (keys, values, rereduce) { return sum(values); }`) : une somme donne le même résultat qu'on l'applique en une fois ou par morceaux, donc pas de problème de rereduce.

Résultat de la map seule (une ligne par lien) :

```json
{"total_rows":8,"rows":[
{"id":"P1","key":"P1","value":0.25},
{"id":"P1","key":"P1","value":0.25},
{"id":"P2","key":"P2","value":1},
{"id":"P3","key":"P3","value":0.16},
{"id":"P3","key":"P3","value":0.36},
{"id":"P4","key":"P4","value":0.09},
{"id":"P4","key":"P4","value":0.09},
{"id":"P4","key":"P4","value":0.16}
]}
```

Résultat avec `?group=true` :

```json
{"rows":[
{"key":"P1","value":0.5},
{"key":"P2","value":1},
{"key":"P3","value":0.52},
{"key":"P4","value":0.34}
]}
```

**Dernière étape, la racine carrée.** CouchDB n'a pas de fonction pour transformer le résultat final (contrairement au `finalize` de MongoDB). On ne peut pas non plus mettre la racine dans le reduce, car $\sqrt{a} + \sqrt{b} \neq \sqrt{a+b}$ : le rereduce donnerait un faux résultat. La racine se calcule donc **côté client**, sur le résultat de la vue :

| Page | $\sum M_{ij}^2$ (vue) | $\|V_i\|$ |
|---|---|---|
| P1 | 0.5 | 0.7071 |
| P2 | 1 | 1 |
| P3 | 0.52 | 0.7211 |
| P4 | 0.34 | 0.5831 |

Vérification à la main pour P3 : $\sqrt{0.6^2 + 0.4^2} = \sqrt{0.36 + 0.16} = \sqrt{0.52} \approx 0.7211$.

> **Remarque :** avec le modèle A, toute la ligne est dans un seul document, donc on pourrait calculer la norme directement dans la map (`emit(doc._id, Math.sqrt(somme))`) sans reduce. Mais la version map + reduce est la seule qui marche avec le **modèle B**, où une ligne est éclatée sur plusieurs documents. C'est l'intérêt du MapReduce. Testée sur le modèle B avec la map `emit(doc.i, doc.poids * doc.poids)`, elle donne exactement les mêmes résultats.

### 6.4 Question 3 : produit matrice × vecteur

On veut calculer $\phi = M \times W$, avec $W = (w_1, \dots, w_N)$ :

$$\phi_i = \sum_{j=1}^{N} M_{ij} \, w_j$$

L'énoncé suppose que **W tient en mémoire** et qu'il est accessible par toutes les fonctions map et reduce (variable statique).

**Raisonnement MapReduce :**

- **Map** : pour chaque lien $(i \to j)$ de poids $M_{ij}$, calculer la **contribution** $M_{ij} \times w_j$ (on lit $w_j$ dans W) et l'émettre avec la clé $i$.
- **Tri** : toutes les contributions de la ligne $i$ sont regroupées.
- **Reduce** : les additionner, ce qui donne $\phi_i$.

**Map** (avec $W = (1, 2, 3, 4)$ pour le test)

```javascript
function (doc) {
  var W = { "P1": 1, "P2": 2, "P3": 3, "P4": 4 };   // le vecteur W, en mémoire
  for (var k = 0; k < doc.liens.length; k++) {
    var j = doc.liens[k].vers;
    emit(doc._id, doc.liens[k].poids * W[j]);
  }
}
```

**Reduce**

```javascript
_sum
```

Résultat avec `?group=true` :

```json
{"rows":[
{"key":"P1","value":2.5},
{"key":"P2","value":3},
{"key":"P3","value":2.2},
{"key":"P4","value":2.1}
]}
```

Vérification à la main :

| | Calcul | $\phi_i$ |
|---|---|---|
| P1 | 0.5 × 2 + 0.5 × 3 | 2.5 |
| P2 | 1.0 × 3 | 3 |
| P3 | 0.6 × 1 + 0.4 × 4 | 2.2 |
| P4 | 0.3 × 1 + 0.3 × 2 + 0.4 × 3 | 2.1 |

Version pour le **modèle B** (même résultat) :

```javascript
function (doc) {
  var W = { "P1": 1, "P2": 2, "P3": 3, "P4": 4 };
  emit(doc.i, doc.poids * W[doc.j]);
}
```

> **Limite de CouchDB :** une vue ne peut pas lire de variable extérieure ni d'autre document. La seule façon de rendre W « accessible à toutes les fonctions » est donc de l'écrire **dans le code de la map**, comme ci-dessus. Si W change, il faut modifier la vue, et CouchDB recalcule tout l'index. Dans un vrai moteur MapReduce (Hadoop) ou avec le `mapReduce` de MongoDB, W serait passé en paramètre (option `scope` de MongoDB, ou un cache distribué avec Hadoop).

### 6.5 Lien avec PageRank

Le PageRank s'obtient en **répétant** ce produit matrice × vecteur : on part d'un vecteur W où toutes les pages ont la même importance, on calcule $\phi = M^T \times W$, puis on recommence avec $\phi$ comme nouveau W, jusqu'à ce que les valeurs ne bougent plus. Chaque itération est exactement le MapReduce de la question 3, d'où l'invention du MapReduce par Google pour faire ce calcul sur des milliards de pages.

---

## 7. Conclusion

- **CouchDB** est une base documentaire JSON qu'on utilise uniquement via HTTP (`curl`, navigateur, Fauxton). Les révisions `_rev` protègent contre les modifications simultanées.
- **MapReduce** découpe un calcul en deux fonctions : **map** (document → paires clé/valeur, en parallèle) et **reduce** (regroupe et résume les valeurs d'une même clé). C'est un `GROUP BY` qui peut s'exécuter sur des milliers de machines.
- Dans CouchDB, une vue MapReduce sert aussi d'**index** trié par clé. La fonction **reduce** doit gérer le **rereduce** : il vaut mieux utiliser `_count`, `_sum` ou `_stats`. Un `values.length` mal utilisé donne des résultats faux.
- Sur la matrice du web, MapReduce permet de calculer la norme des lignes et le produit matrice × vecteur en ne lisant que les liens existants. C'est la brique de base du PageRank.
