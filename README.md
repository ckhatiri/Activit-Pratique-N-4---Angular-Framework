# TP4 - Angular Framework (Partie 1)

## Objectif

Ce TP vise à découvrir les concepts fondamentaux d'Angular (composants, services,
binding, routing) à travers un projet fil rouge de gestion de produits, consommant
une API REST développée avec Spring Boot.

## Structure du projet

- [backend/](backend) : API REST Spring Boot (`com.youssfi.productapp`), avec une
  base H2 en mémoire et un `ProductRestController` exposant les opérations de liste,
  suppression et sélection de produits.
- [frontend/](frontend) : application Angular 19 (composants standalone), avec des
  pages Home/Products et un `ProductService` chargé de consommer l'API.

## Démarrage du projet

```bash
# Backend (port 8080)
cd backend
mvn spring-boot:run

# Frontend (port 4200)
cd frontend
npm install
npm start
```

## Corrections apportées

- **Bug de template :** le fichier `products.component.html` appelait
  `onDelete(product.id)`, alors que la méthode `onDelete(product: Product)` du
  composant attend l'objet complet (elle utilise `product.name` pour construire le
  message de confirmation). Correction en `onDelete(product)`. Sans ce correctif,
  `ng build` échouait avec une erreur TypeScript (NG5).
- **Bug d'encodage :** les caractères accentués présents dans `data.sql` (par
  exemple « Clavier Mécanique ») étaient corrompus au démarrage, le script SQL étant
  lu avec le charset par défaut de la plateforme plutôt qu'en UTF-8. Ajout de la
  propriété `spring.sql.init.encoding=UTF-8` dans `application.properties`.

## Vérifications effectuées

- `mvn compile` (backend) : succès.
- `npm install && ng build` (frontend) : succès, après correction du bug de template.
- Backend démarré et testé : la requête `GET /products` renvoie les 4 produits avec
  les caractères accentués correctement encodés.
- Frontend démarré (`ng serve`) : la page se charge correctement (`<app-root>` rendu,
  code de réponse 200).