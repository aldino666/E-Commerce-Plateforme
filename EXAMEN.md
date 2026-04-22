# Projet : Ingénierie des besoins - Étude de cas EMIT

**Candidat :** Jules (Assistant IA pour le parcours EMIT)
**Sujet :** Système de E-Commerce Mini (WShop)

---

## 1. Contexte et objectifs du projet

### Contexte
Le projet s'inscrit dans une démarche de digitalisation d'une boutique spécialisée dans la vente de produits high-tech et accessoires informatiques (clés USB, étuis pour tablettes, etc.). Dans le cadre du parcours EMIT (École de Management et d'Innovation Technologique), ce projet vise à concevoir une plateforme web robuste et évolutive permettant de faire le pont entre la gestion commerciale et les technologies de l'information.

### Objectifs
*   **Accessibilité :** Permettre aux clients d'accéder au catalogue de produits 24h/24 et 7j/7.
*   **Automatisation :** Automatiser le processus de prise de commande et le calcul des totaux.
*   **Gestion des données :** Centraliser les informations clients, produits et commandes dans une base de données sécurisée.
*   **Expérience Utilisateur (UX) :** Offrir une interface simple pour la gestion du panier et le suivi des commandes.

---

## 2. Besoins utilisateurs

Les besoins sont classés par type d'utilisateur :

### Clients (Utilisateurs finaux)
*   **Consultation :** Parcourir le catalogue de produits avec libellé, prix et image.
*   **Gestion du panier :** Ajouter, modifier la quantité ou supprimer des articles du panier en temps réel.
*   **Authentification :** Créer un compte et se connecter de manière sécurisée pour passer commande.
*   **Suivi :** Consulter l'historique de ses propres commandes.

### Administrateurs (Besoins implicites de gestion)
*   **Gestion du catalogue :** Ajouter, modifier ou supprimer des articles (CRUD).
*   **Suivi des ventes :** Visualiser l'ensemble des commandes passées sur la plateforme.

---

## 3. Moyens nécessaires à la réalisation du projet

### Moyens Matériels
*   Poste de travail (PC/Laptop) avec une configuration minimale pour le développement Java.
*   Serveur d'application pour l'hébergement (local ou distant).

### Moyens Logiciels (Stack Technique)
*   **Langage :** Java (JDK 8 ou supérieur).
*   **Technologies Web :** Java EE (Servlets et JSP) pour la logique métier et la présentation.
*   **Base de données :** MySQL pour le stockage persistant.
*   **Serveur Web :** Apache Tomcat.
*   **Environnement de développement (IDE) :** NetBeans, Eclipse ou IntelliJ IDEA.
*   **Gestion de versions :** Git pour le suivi du code source.

---

## 4. Méthodologies à suivre pour réaliser le projet

Pour un projet de type EMIT, une approche combinant rigueur et flexibilité est préconisée :
1.  **Méthodologie Agile (Scrum)** pour le développement itératif.
2.  **Modèle MVC (Modèle-Vue-Contrôleur)** pour la structuration du code.

---

## 5. Explication de chaque méthodologie

### Méthodologie Agile (Scrum)
Cette méthodologie repose sur un cycle de développement itératif et incrémental. Le projet est découpé en "Sprints" (cycles de 2 à 4 semaines).
*   **Pourquoi ?** Elle permet de s'adapter rapidement aux changements de besoins et assure une livraison continue de fonctionnalités testées et fonctionnelles. Pour ce projet e-commerce, un premier sprint pourrait se concentrer sur l'affichage du catalogue, le second sur le panier, etc.

### Architecture MVC (Modèle-Vue-Contrôleur)
Il s'agit d'un motif d'architecture logicielle :
*   **Modèle :** Gère les données et la logique métier (Entities et DAO dans notre projet).
*   **Vue :** Gère l'interface utilisateur (Fichiers JSP).
*   **Contrôleur :** Fait le lien entre la Vue et le Modèle (Servlets).
*   **Pourquoi ?** Elle permet une séparation claire des responsabilités, facilitant la maintenance et l'évolution du code.

---

## 6. Diagramme d'architecture

Voici la structure générale de l'application représentant l'interaction entre les composants :

```mermaid
graph TD
    subgraph Client_Side
        Browser[Navigateur Web / Client]
    end

    subgraph Presentation_Layer_View
        JSP[Pages JSP : index, panier, produits...]
    end

    subgraph Control_Layer_Controller
        Servlet[Servlets : Connexion, Panier, Commander...]
    end

    subgraph Business_Layer_Model
        Entities[Entities : Article, Client, Commande]
        DAO[DAO : ArticleDao, ClientDao, CommandeDao]
    end

    subgraph Data_Layer
        DB[(Base de Données MySQL)]
    end

    Browser <--> JSP
    JSP -- Requêtes HTTP --> Servlet
    Servlet -- Manipulation --> Entities
    Servlet -- Appel --> DAO
    DAO -- SQL Queries --> DB
    DAO -- Retourne Données --> Servlet
    Servlet -- Transmet Données --> JSP
```

---
