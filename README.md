# 📘 TP06 - Cassandra (NoSQL Database)


* Name: *BELMESSAOUD YOUCEF SEDDIK*
* Module: Big Data
* TP: N°06 - Cassandra

---

# 📌 1. Introduction

Dans ce TP, nous avons utilisé Cassandra pour gérer une base de données contenant des livres et leurs emprunts dans une bibliothèque.

Objectifs :

* Créer une base de données
* Importer des données CSV
* Exécuter des requêtes
* Comprendre les limitations de Cassandra

---

# ⚙️ 2. Environnement

* OS: WINDOWS 11
* Docker
* Cassandra
* cqlsh

---

# 🚀 3. Lancement

```bash
docker run -d --name mon-cassandra -p 9042:9042 cassandra:latest
docker exec -it mon-cassandra cqlsh
```

---

# 🗄️ 4. Keyspace

```sql
CREATE KEYSPACE library_db
WITH REPLICATION = {
  'class': 'SimpleStrategy',
  'replication_factor': 1
};

USE library_db;
```

---

# 🧱 5. Tables

## Book

```sql
CREATE TABLE Book (
 id INT,
 title VARCHAR,
 author VARCHAR,
 publisher VARCHAR,
 isbn VARCHAR,
 publication_year INT,
 genre VARCHAR,
 pages INT,
 language VARCHAR,
 PRIMARY KEY (id)
);
```

## Borrow

```sql
CREATE TABLE Borrow (
 idbook INT,
 borrow_date DATE,
 return_date DATE,
 member_id INT,
 member_name VARCHAR,
 overdue_days INT,
 fine_amount DECIMAL,
 PRIMARY KEY (idbook, borrow_date)
);
```

---

# 📥 6. Import des données

```bash
docker cp books.csv mon-cassandra:/
docker cp borrows.csv mon-cassandra:/
```

```sql
COPY Book (id, title, author, publisher, isbn, publication_year, genre, pages, language)
FROM '/books.csv' WITH DELIMITER=',';

COPY Borrow (idbook, borrow_date, return_date, member_id, member_name, overdue_days, fine_amount)
FROM '/borrows.csv' WITH DELIMITER=',';
```

---

# 📊 7. Vérification

```sql
SELECT count(*) FROM Book;
SELECT count(*) FROM Borrow;
```

---

# 🔍 8. Requêtes CQL

## ✅ 1. Liste de tous les livres

```sql
SELECT * FROM Book LIMIT 10;
```

---

## ✅ 2. Liste des titres des livres

```sql
SELECT title FROM Book;
```

---

## ✅ 3. Titre et auteur pour un livre donné

```sql
SELECT title, author 
FROM Book 
WHERE id = 1001;
```

---

## ✅ 4. Dates et montants des amendes d'emprunt

```sql
SELECT borrow_date, fine_amount 
FROM Borrow 
WHERE idbook = 1001;
```

---

## ❌ 5. Livres de genre Science-Fiction (Erreur)

```sql
SELECT title 
FROM Book 
WHERE genre = 'Science-Fiction';
```

Erreur :

```
Cannot execute this query as it might involve data filtering
```

---

## ✅ Solution (Index)

```sql
CREATE INDEX ON Book (genre);

SELECT title 
FROM Book 
WHERE genre = 'Science-Fiction';
```

---

## ❌ 6. Livres publiés en 2020 (Erreur)

```sql
SELECT title 
FROM Book 
WHERE publication_year = 2020;
```

---

## ✅ Solution 1 (ALLOW FILTERING)

```sql
SELECT title 
FROM Book 
WHERE publication_year = 2020 
ALLOW FILTERING;
```

---

## ✅ Solution 2 (Index)

```sql
CREATE INDEX ON Book (publication_year);

SELECT title 
FROM Book 
WHERE publication_year = 2020;
```

---

## ⚠️ 7. Emprunts avec amendes ≥ 5.00

```sql
SELECT member_name, fine_amount 
FROM Borrow 
WHERE idbook = 1001 
AND fine_amount >= 5.00 
ALLOW FILTERING;
```

---

## ❌ 8. Amendes > 20.00 (Erreur grave)

```sql
SELECT member_name 
FROM Borrow 
WHERE fine_amount > 20.00 
ALLOW FILTERING;
```

Erreur :

```
READ_TOO_MANY_TOMBSTONES
```

---

## ⚠️ Solution temporaire

```sql
SELECT member_name 
FROM Borrow 
WHERE fine_amount > 20.00 
LIMIT 10 ALLOW FILTERING;
```

---

## ❌ 9. Count avec condition

```sql
SELECT count(*) 
FROM Borrow 
WHERE fine_amount > 20.00 
ALLOW FILTERING;
```

⚠️ Warning :

```
Aggregation query used without partition key
```

---

# 🧠 9. Analyse

Problèmes observés :

* Cassandra refuse les requêtes sans clé primaire
* ALLOW FILTERING est lent
* Les requêtes avec conditions (>, <) sont inefficaces
* COUNT(*) est coûteux

---

# 💡 10. Solution avancée (Redesign)

```sql
CREATE TABLE Borrow_by_fine (
 fine_amount DECIMAL,
 idbook INT,
 borrow_date DATE,
 member_name VARCHAR,
 PRIMARY KEY (fine_amount, idbook, borrow_date)
);
```

---

# 🏁 11. Conclusion

Ce TP montre que Cassandra nécessite :

* Un design basé sur les requêtes
* L’utilisation d’index avec prudence
* Éviter les requêtes globales

👉 Contrairement à SQL, Cassandra impose des contraintes mais offre une grande performance.

---
