# Détails Complets du Projet : WShop (Mini E-Commerce)

Ce document fournit une vue d'ensemble technique et fonctionnelle du projet WShop.

---

## 1. Stack Technique (Technologies utilisées)

### Backend (Serveur)
*   **Langage :** Java (JEE - Java Enterprise Edition).
*   **Contrôleurs :** Servlets Java pour la gestion des requêtes HTTP et de la logique de contrôle.
*   **Accès aux données :** JDBC (Java Database Connectivity) avec le pattern **DAO (Data Access Object)** pour séparer la logique métier de la base de données.
*   **Gestion de session :** Utilisation de `HttpSession` pour stocker le panier et les informations du client connecté.

### Frontend (Interface Utilisateur)
*   **Vues :** JSP (JavaServer Pages) pour la génération de pages HTML dynamiques.
*   **Style :** CSS pour la mise en page.
*   **Scripts :** JavaScript pour les interactions côté client.

### Base de Données
*   **Système :** MySQL.
*   **Nom de la base :** `wshopdb`.
*   **Tables principales :**
    *   `article` : Stocke les produits (libellé, prix, image, quantité en stock).
    *   `client` : Informations sur les utilisateurs (login, mot de passe, nom, prénom).
    *   `commande` : En-têtes des commandes (id, login client, date, prix total, état).
    *   `ligne_commande` : Détails de chaque commande (id commande, id article, quantité).

---

## 2. Architecture du Projet

L'application suit l'architecture **MVC (Modèle-Vue-Contrôleur)** :

*   **Modèle (`src/java/entities` & `src/java/dao`) :**
    *   Les classes Java simples (Entities) représentent les objets du domaine.
    *   Les classes DAO gèrent les requêtes SQL (SELECT, INSERT, UPDATE, DELETE).
*   **Vue (`web/`) :**
    *   Fichiers JSP qui affichent les données au client.
*   **Contrôleur (`src/java/servlets`) :**
    *   Les Servlets reçoivent les données des formulaires, appellent les DAO et redirigent vers les vues appropriées.

---

## 3. Flux de Données (Data Flows)

### A. Processus d'Authentification
1.  L'utilisateur saisit son login/mdp sur `index.jsp`.
2.  La requête est envoyée à `ConnexionServlet`.
3.  Le Servlet appelle `ClientDao.findByAuthentification()`.
4.  Si le client existe, il est stocké en session (`session.setAttribute("client", c)`).
5.  Redirection vers l'accueil.

### B. Gestion du Panier
1.  L'utilisateur clique sur "Ajouter au panier" dans `produits.jsp`.
2.  `PanierServlet` reçoit l'ID de l'article et l'opération (`add`).
3.  L'objet `Panier` (stocké en session) est mis à jour (ajout d'une `LignePanier`).
4.  Redirection vers la page d'origine.

### C. Passage de Commande
1.  L'utilisateur valide son panier via `panier.jsp`.
2.  `CommanderServlet` vérifie si l'utilisateur est connecté.
3.  Création d'une nouvelle entrée dans la table `commande` via `CommandeDao`.
4.  Pour chaque article du panier, une ligne est insérée dans `ligne_commande` via `LigneCommandeDao`.
5.  Le panier est vidé et l'utilisateur est redirigé vers `mescommandes.jsp`.

---

## 4. Structure des Dossiers

*   `src/java/` : Code source Java.
    *   `admin/` : Servlets de gestion pour l'administrateur (Ajout/Suppression d'articles, validation de commandes).
    *   `dao/` : Logique d'accès à la base de données.
    *   `entities/` : Classes POJO (Plain Old Java Objects).
    *   `panier/` : Logique métier spécifique au panier d'achat.
    *   `servlets/` : Contrôleurs pour les utilisateurs standards.
*   `web/` : Ressources web.
    *   `Admin/` : Pages d'administration.
    *   `WEB-INF/` : Configuration (web.xml) et bibliothèques.
    *   `css/`, `js/`, `images/` : Assets statiques.

---

## 5. Fonctionnalités Clés
*   **Catalogue Dynamique :** Affichage des produits depuis la base de données.
*   **Panier Persistant :** Conservation des articles durant la navigation.
*   **Espace Client :** Historique des commandes personnelles.
*   **Back-Office :** Gestion complète du stock et des clients par un administrateur.
