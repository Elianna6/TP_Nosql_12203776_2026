# MapReduce avec MongoDB

> TP2 – Partie 2 : écrire des fonctions MapReduce dans MongoDB sur la collection `films` du TP1.

---

## 1. Mise en place

On reprend la base `lesfilms` du TP1 (278 films importés depuis `films.json`, voir le TP1). Pour rappel :

```bash
mongoimport --db lesfilms --collection films --jsonArray --file films.json
mongosh
```

```
test> use lesfilms
lesfilms> db.films.countDocuments()
278
```

Champs utilisés dans ce TP :

```js
{
  title: 'La Guerre des étoiles',
  year: 1977,
  genre: 'Aventure',                                   // une chaîne (un seul genre)
  director: { first_name: 'George', last_name: 'Lucas', ... },
  actors: [ { first_name: 'Mark', last_name: 'Hamill', ... }, ... ],
  grades: [ { note: 93, grade: 'C' }, { note: 68, grade: 'C' }, ... ]
}
```

---

## 2. MapReduce dans MongoDB

### 2.1 Syntaxe

```js
db.films.mapReduce(map, reduce, { out: "nom_collection_resultat", finalize: finalize })
db.nom_collection_resultat.find()
```

| Élément | Rôle |
|---|---|
| `map` | fonction appelée **sur chaque document**. Le document courant est `this`, et on produit des paires avec `emit(clé, valeur)`. |
| `reduce` | fonction appelée **pour chaque clé** avec la liste de ses valeurs : `function (clé, valeurs) { return ... }` |
| `out` | collection où le résultat est écrit. Chaque résultat a la forme `{ _id: clé, value: valeur }`. |
| `finalize` | (facultatif) transformation finale de chaque résultat, par exemple diviser une somme par un nombre pour obtenir une moyenne |

### 2.2 Les 3 règles à respecter pour reduce

MongoDB peut appeler `reduce` **plusieurs fois pour une même clé**, en réinjectant un résultat précédent dans `valeurs` (comme le rereduce de CouchDB). Il faut donc :

1. **Renvoyer une valeur de même forme que celle émise par map** : si map émet un nombre, reduce renvoie un nombre ; si map émet `{ somme, nb }`, reduce renvoie `{ somme, nb }`.
2. **Ne pas dépendre de l'ordre** des valeurs ni du nombre d'appels.
3. **Ne pas compter sur reduce pour tout faire** : si une clé n'a qu'**une seule valeur**, reduce n'est **pas appelé** du tout. Les calculs finaux (moyenne) se font dans `finalize`.

> C'est pour ça qu'on ne calcule pas une moyenne directement dans reduce : la moyenne de moyennes partielles est fausse. On transporte `{ somme, nb }` et on divise à la fin dans `finalize`.

### 2.3 Remarque sur la version

Depuis MongoDB 5.0, `mapReduce` est **déprécié** au profit du pipeline d'agrégation. Il fonctionne toujours (MongoDB 9.0 ici), mais affiche :

```
DeprecationWarning: Collection.mapReduce() is deprecated. Use an aggregation instead.
```

---

## 3. Questions

### Q1. Nombre total de films

On émet **la même clé** pour tous les films : ils sont donc tous regroupés ensemble, puis on additionne les 1.

```js
var map = function () {
  emit("total", 1);
};

var reduce = function (cle, valeurs) {
  return Array.sum(valeurs);
};

db.films.mapReduce(map, reduce, { out: "q1_total" });
db.q1_total.find();
```

```
[ { _id: 'total', value: 278 } ]
```

### Q2. Nombre de films par genre

Clé = le genre.

```js
var map = function () {
  emit(this.genre, 1);
};

var reduce = function (cle, valeurs) {
  return Array.sum(valeurs);
};

db.films.mapReduce(map, reduce, { out: "q2_genre" });
db.q2_genre.find().sort({ value: -1 });
```

```
[
  { _id: 'Drame', value: 96 },
  { _id: 'Action', value: 36 },
  { _id: 'Crime', value: 29 },
  { _id: 'Comédie', value: 25 },
  { _id: 'Aventure', value: 22 },
  ...
]
```

22 genres en tout. On retrouve les doublons « Drame » / « Drama » vus au TP1.

### Q3. Nombre de films par réalisateur

`director` est un sous-document. On construit la clé « Prénom Nom ».

```js
var map = function () {
  emit(this.director.first_name + " " + this.director.last_name, 1);
};

var reduce = function (cle, valeurs) {
  return Array.sum(valeurs);
};

db.films.mapReduce(map, reduce, { out: "q3_realisateur" });
db.q3_realisateur.find().sort({ value: -1 });
```

```
[
  { _id: 'Steven Spielberg', value: 13 },
  { _id: 'Alfred Hitchcock', value: 10 },
  { _id: 'Woody Allen', value: 8 },
  { _id: 'Christopher Nolan', value: 7 },
  { _id: 'Quentin Tarantino', value: 7 },
  ...
]
```

133 réalisateurs différents.

### Q4. Nombre d'acteurs uniques

Un film a plusieurs acteurs : la map fait **un `emit` par acteur**. Comme la clé est le nom, chaque acteur n'apparaît qu'**une fois** dans le résultat, quel que soit le nombre de films où il joue. Il suffit ensuite de compter les résultats.

```js
var map = function () {
  this.actors.forEach(function (a) {
    emit(a.first_name + " " + a.last_name, 1);
  });
};

var reduce = function (cle, valeurs) {
  return 1;          // on veut juste savoir que l'acteur existe
};

db.films.mapReduce(map, reduce, { out: "q4_acteurs" });
db.q4_acteurs.countDocuments();
```

```
1210
```

### Q5. Nombre de films par année

```js
var map = function () {
  emit(this.year, 1);
};

var reduce = function (cle, valeurs) {
  return Array.sum(valeurs);
};

db.films.mapReduce(map, reduce, { out: "q5_annee" });
db.q5_annee.find().sort({ _id: 1 });          // par année
db.q5_annee.find().sort({ value: -1 });       // années les plus fournies
```

```
[ { _id: 1921, value: 1 }, { _id: 1927, value: 1 }, { _id: 1931, value: 1 }, { _id: 1936, value: 2 }, ... ]
[ { _id: 2019, value: 10 }, { _id: 2005, value: 9 }, { _id: 2017, value: 9 }, ... ]
```

### Q6. Note moyenne par film

Pour une moyenne, on transporte la **somme** et le **nombre** de notes, puis on divise dans `finalize`.

```js
var map = function () {
  var somme = 0;
  this.grades.forEach(function (g) { somme += g.note; });
  emit(this.title, { somme: somme, nb: this.grades.length });
};

var reduce = function (cle, valeurs) {
  var r = { somme: 0, nb: 0 };
  valeurs.forEach(function (v) { r.somme += v.somme; r.nb += v.nb; });
  return r;
};

var finalize = function (cle, v) {
  return v.somme / v.nb;
};

db.films.mapReduce(map, reduce, { out: "q6_moy_film", finalize: finalize });
db.q6_moy_film.find().sort({ value: -1 });
```

```
[
  { _id: 'Jurassic Park', value: 89.25 },
  { _id: "Les Aventuriers de l'arche perdue", value: 84.75 },
  { _id: "Out of Africa : Souvenirs d'Afrique", value: 83.75 },
  ...
]
```

> Ici, chaque titre n'a qu'un document, donc reduce n'est presque jamais appelé. C'est justement pour ça que la division est dans `finalize`, qui est **toujours** appelé.

### Q7. Note moyenne par genre

Même principe, avec le genre comme clé. On arrondit à 2 décimales.

```js
var map = function () {
  var somme = 0;
  this.grades.forEach(function (g) { somme += g.note; });
  emit(this.genre, { somme: somme, nb: this.grades.length });
};

var reduce = function (cle, valeurs) {
  var r = { somme: 0, nb: 0 };
  valeurs.forEach(function (v) { r.somme += v.somme; r.nb += v.nb; });
  return r;
};

var finalize = function (cle, v) {
  return Math.round(v.somme / v.nb * 100) / 100;
};

db.films.mapReduce(map, reduce, { out: "q7_moy_genre", finalize: finalize });
db.q7_moy_genre.find().sort({ value: -1 });
```

```
[
  { _id: 'Histoire', value: 83.75 },
  { _id: 'War', value: 70 },
  { _id: 'Guerre', value: 69.5 },
  { _id: 'Adventure', value: 62.92 },
  { _id: 'Science-Fiction', value: 54.94 },
  ...
]
```

### Q8. Note moyenne par réalisateur

```js
var map = function () {
  var somme = 0;
  this.grades.forEach(function (g) { somme += g.note; });
  emit(this.director.first_name + " " + this.director.last_name, { somme: somme, nb: this.grades.length });
};

var reduce = function (cle, valeurs) {
  var r = { somme: 0, nb: 0 };
  valeurs.forEach(function (v) { r.somme += v.somme; r.nb += v.nb; });
  return r;
};

var finalize = function (cle, v) {
  return Math.round(v.somme / v.nb * 100) / 100;
};

db.films.mapReduce(map, reduce, { out: "q8_moy_real", finalize: finalize });
db.q8_moy_real.find({ _id: { $in: ["Quentin Tarantino", "Steven Spielberg", "Christopher Nolan"] } });
```

```
[
  { _id: 'Christopher Nolan', value: 41.32 },
  { _id: 'Quentin Tarantino', value: 49.29 },
  { _id: 'Steven Spielberg', value: 55.48 }
]
```

### Q9. Film avec la note maximale la plus élevée

On veut **un seul** résultat global, donc on utilise une clé unique `"max"`. Chaque film émet sa meilleure note, et reduce garde la plus haute. Plusieurs films peuvent avoir la même note maximale, donc on garde **tous les titres à égalité**.

```js
var map = function () {
  var max = Math.max.apply(null, this.grades.map(function (g) { return g.note; }));
  emit("max", { note: max, titres: [this.title] });
};

var reduce = function (cle, valeurs) {
  var r = { note: -1, titres: [] };
  valeurs.forEach(function (v) {
    if (v.note > r.note) {
      r = { note: v.note, titres: v.titres.slice() };
    } else if (v.note === r.note) {
      r.titres = r.titres.concat(v.titres);
    }
  });
  return r;
};

db.films.mapReduce(map, reduce, { out: "q9_max" });
db.q9_max.find();
```

```
{ _id: 'max', value: { note: 100, titres: [ 'Star Wars, épisode IX', 'Frantic', 'Le Dernier des mohicans', "L'Impasse", "L'Empire contre-attaque", ... ] } }
```

La note maximale est **100**, atteinte par **18 films**.

> Les valeurs sont des **objets** `{ note, titres }`. Si map émettait juste un titre, reduce ne pourrait pas savoir quelle note il avait.

### Q10. Nombre de notes supérieures à 70

Chaque film compte ses notes > 70, puis on additionne.

```js
var map = function () {
  var n = 0;
  this.grades.forEach(function (g) { if (g.note > 70) n++; });
  emit("notes > 70", n);
};

var reduce = function (cle, valeurs) {
  return Array.sum(valeurs);
};

db.films.mapReduce(map, reduce, { out: "q10_sup70" });
db.q10_sup70.find();
```

```
[ { _id: 'notes > 70', value: 317 } ]
```

### Q11. Acteurs par genre, sans doublons

Clé = genre, valeur = un objet contenant une liste d'acteurs. Reduce fusionne les listes en supprimant les doublons. On utilise un objet comme ensemble, dont les clés sont uniques.

```js
var map = function () {
  var genre = this.genre;
  this.actors.forEach(function (a) {
    emit(genre, { acteurs: [a.first_name + " " + a.last_name] });
  });
};

var reduce = function (cle, valeurs) {
  var ensemble = {};
  valeurs.forEach(function (v) {
    v.acteurs.forEach(function (a) { ensemble[a] = true; });
  });
  return { acteurs: Object.keys(ensemble).sort() };
};

db.films.mapReduce(map, reduce, { out: "q11_acteurs_genre" });
db.q11_acteurs_genre.findOne({ _id: "Western" });
```

```
{ _id: 'Western', value: { acteurs: [ 'Aldo Giuffrè', 'Anna Levine', 'Brad Carter', 'Clint Eastwood',
  'Domhnall Gleeson', 'Eli Wallach', 'Gene Hackman', 'Jaimz Woolvett', 'Lee Van Cleef', 'Leonardo DiCaprio',
  'Luigi Pistilli', 'Morgan Freeman', 'Paul Anderson', 'Richard Harris', 'Saul Rubinek', 'Tom Hardy', 'Will Poulter' ] } }
```

Nombre d'acteurs différents par genre :

```js
db.q11_acteurs_genre.aggregate([
  { $project: { nb: { $size: "$value.acteurs" } } },
  { $sort: { nb: -1 } }
]);
```

```
[ { _id: 'Drame', nb: 488 }, { _id: 'Action', nb: 188 }, { _id: 'Crime', nb: 154 }, ... ]
```

> On aurait pu émettre directement un tableau, mais l'envelopper dans un objet `{ acteurs: [...] }` garde la même forme partout (map, reduce, résultat), ce qui respecte la règle 1 du § 2.2 et rend le résultat plus lisible.

### Q12. Acteurs qui apparaissent dans le plus de films

Même map que pour la Q4, mais on additionne au lieu de renvoyer 1.

```js
var map = function () {
  this.actors.forEach(function (a) {
    emit(a.first_name + " " + a.last_name, 1);
  });
};

var reduce = function (cle, valeurs) {
  return Array.sum(valeurs);
};

db.films.mapReduce(map, reduce, { out: "q12_acteurs_nb" });
db.q12_acteurs_nb.find().sort({ value: -1 }).limit(5);
```

```
[
  { _id: 'Harrison Ford', value: 13 },
  { _id: 'Robert De Niro', value: 8 },
  { _id: 'Al Pacino', value: 7 },
  { _id: 'Kirsten Dunst', value: 7 },
  { _id: 'Carrie Fisher', value: 6 }
]
```

### Q13. Films classés par lettre de grade majoritaire

Dans la map, on compte les lettres du film (A, B, C…) et on garde la plus fréquente. En cas d'égalité, on garde la première dans l'ordre alphabétique. On émet ensuite la lettre comme clé et le titre comme valeur.

```js
var map = function () {
  var compte = {};
  this.grades.forEach(function (g) {
    compte[g.grade] = (compte[g.grade] || 0) + 1;
  });
  var majoritaire = null;
  Object.keys(compte).sort().forEach(function (lettre) {
    if (majoritaire === null || compte[lettre] > compte[majoritaire]) majoritaire = lettre;
  });
  emit(majoritaire, { films: [this.title] });
};

var reduce = function (cle, valeurs) {
  var r = { films: [] };
  valeurs.forEach(function (v) { r.films = r.films.concat(v.films); });
  return r;
};

db.films.mapReduce(map, reduce, { out: "q13_grade" });
db.q13_grade.aggregate([
  { $project: { nb: { $size: "$value.films" }, exemples: { $slice: ["$value.films", 3] } } },
  { $sort: { _id: 1 } }
]);
```

```
[
  { _id: 'A', nb: 92, exemples: [ 'Une vie violente', 'Knives Out', 'Les Misérables' ] },
  { _id: 'B', nb: 61, exemples: [ 'Corporate', 'Le Grand Bain', "Faute d'amour" ] },
  { _id: 'C', nb: 39, exemples: [ 'Alice et le maire', 'Green Book : Sur les routes du sud', 'Star Wars : Les Derniers Jedi' ] },
  { _id: 'D', nb: 34, exemples: [ 'Chambre 212', 'Parasite', 'Dunkirk' ] },
  { _id: 'E', nb: 33, exemples: [ 'Vice', 'Martin Eden', 'Portrait de la jeune fille en feu' ] },
  { _id: 'F', nb: 19, exemples: [ 'Première année', 'Blade Runner 2049', 'Victoria' ] }
]
```

### Q14. Note moyenne par année

```js
var map = function () {
  var somme = 0;
  this.grades.forEach(function (g) { somme += g.note; });
  emit(this.year, { somme: somme, nb: this.grades.length });
};

var reduce = function (cle, valeurs) {
  var r = { somme: 0, nb: 0 };
  valeurs.forEach(function (v) { r.somme += v.somme; r.nb += v.nb; });
  return r;
};

var finalize = function (cle, v) {
  return Math.round(v.somme / v.nb * 100) / 100;
};

db.films.mapReduce(map, reduce, { out: "q14_moy_annee", finalize: finalize });
db.q14_moy_annee.find().sort({ _id: -1 });
```

```
[ { _id: 2019, value: 49.38 }, { _id: 2018, value: 46.91 }, { _id: 2017, value: 49.86 }, ... ]
```

### Q15. Réalisateurs dont la note moyenne est supérieure à 80

On reprend la Q8, mais `finalize` renvoie aussi le nombre de notes. Ensuite, on **filtre** la collection résultat avec `find`, car MapReduce calcule pour tout le monde et ne filtre pas lui-même.

```js
var map = function () {
  var somme = 0;
  this.grades.forEach(function (g) { somme += g.note; });
  emit(this.director.first_name + " " + this.director.last_name, { somme: somme, nb: this.grades.length });
};

var reduce = function (cle, valeurs) {
  var r = { somme: 0, nb: 0 };
  valeurs.forEach(function (v) { r.somme += v.somme; r.nb += v.nb; });
  return r;
};

var finalize = function (cle, v) {
  return { moyenne: Math.round(v.somme / v.nb * 100) / 100, nbNotes: v.nb };
};

db.films.mapReduce(map, reduce, { out: "q15_real", finalize: finalize });
db.q15_real.find({ "value.moyenne": { $gt: 80 } });
```

```
[ ]
```

**Aucun réalisateur** n'a une moyenne supérieure à 80 dans cette collection. Les meilleures moyennes sont :

```js
db.q15_real.find().sort({ "value.moyenne": -1 }).limit(5);
```

```
[
  { _id: 'William Wyler', value: { moyenne: 79.25, nbNotes: 4 } },
  { _id: 'Wolfgang Petersen', value: { moyenne: 75.25, nbNotes: 4 } },
  { _id: 'Mati Diop', value: { moyenne: 75, nbNotes: 4 } },
  { _id: 'Andrew Davis', value: { moyenne: 73.75, nbNotes: 4 } },
  { _id: 'Jean-Pierre Melville', value: { moyenne: 72.92, nbNotes: 12 } }
]
```

> La moyenne porte sur **toutes les notes de tous ses films**. Comme chaque film a 4 notes, c'est aussi la moyenne de ses moyennes par film.

---

## 4. Récapitulatif des schémas utilisés

| Ce qu'on veut | map émet | reduce | finalize |
|---|---|---|---|
| Compter | `(clé, 1)` | `Array.sum` | non |
| Compter des éléments uniques | `(élément, 1)` | `return 1`, puis compter les résultats | non |
| Moyenne | `(clé, { somme, nb })` | additionner somme et nb | `somme / nb` |
| Maximum | `(clé, { note, titres })` | garder le plus grand | non |
| Liste sans doublons | `(clé, { liste: [x] })` | fusionner et dédoublonner | non |
| Total global | `("total", valeur)` | `Array.sum` | non |

---

## 5. Équivalent avec le pipeline d'agrégation

Comme `mapReduce` est déprécié, voici par exemple la Q7 (note moyenne par genre) en agrégation :

```js
db.films.aggregate([
  { $unwind: "$grades" },
  { $group: { _id: "$genre", moyenne: { $avg: "$grades.note" } } },
  { $sort: { moyenne: -1 } }
]);
```

C'est plus court et plus rapide, mais le principe est le même : `$group` joue le rôle du couple map + reduce.

---

## 6. Conclusion

Ce TP m'a permis d'écrire des traitements MapReduce dans MongoDB : compter, faire des moyennes, trouver un maximum, construire des listes sans doublons. Le point essentiel est que **reduce peut être appelé plusieurs fois et sur ses propres résultats**. Il doit donc renvoyer une valeur de même forme que celle émise par map, et les calculs finaux (comme la moyenne) se font dans `finalize`. MapReduce est aujourd'hui remplacé par le pipeline d'agrégation dans MongoDB, mais il reste le modèle de base des traitements distribués (Hadoop, CouchDB).
