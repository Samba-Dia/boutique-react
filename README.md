# Mini-boutique React

Une petite boutique en ligne réalisée avec React et TypeScript. On peut
chercher un produit, filtrer par catégorie et gérer son panier.

## Démarrer le projet

    npm install
    npm run dev

## Fonctionnalités

- Catalogue de six produits avec leurs prix en F CFA
- Recherche par nom et filtre par catégorie
- Ajout et retrait d'articles dans le panier
- Total et nombre d'articles mis à jour automatiquement

## De TypeScript à React

**Les appels d'affichage.** Dans l'atelier 1, j'appelais afficherPanier()
7 fois et afficherCatalogue() 2 fois, en plus des deux écouteurs de filtres.
Dans l'atelier 2, je ne les appelle plus : React réaffiche la page quand
un état change.

**Les fichiers identiques.** types.ts, catalogue.ts, outils.ts et panier.ts
sont repris sans modification, car ils ne touchent pas à la page.
