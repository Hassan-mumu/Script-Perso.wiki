### Fonctionnalités du programme

Le système de gestion d'inventaire est conçu pour automatiser et simplifier les tâches liées à la gestion des stocks. Voici les fonctionnalités principales du programme, définies selon les critères SMART :

1. **Importation et consolidation des fichiers CSV**
   - **Spécifique** : Le programme permet d'importer tous les fichiers CSV d'un dossier donné et de les consolider en un seul fichier.
   - **Mesurable** : Les fichiers consolidés doivent avoir un en-tête standard ("product,quantity,price,category") et être sauvegardés sous le nom `consolidated_inventory.csv`.
   - **Atteignable** : L'utilisateur peut fournir un chemin de dossier contenant les fichiers CSV à traiter.
   - **Pertinent** : Cette fonctionnalité assure une centralisation des données, facilitant leur gestion.
   - **Temporel** : Les fichiers sont consolidés immédiatement après l'exécution de la commande.

2. **Recherche de produits ou de catégories**
   - **Spécifique** : Permet de rechercher un produit ou une catégorie dans l'inventaire consolidé.
   - **Mesurable** : Retourne les lignes correspondantes sous forme de tableau.
   - **Atteignable** : L'utilisateur entre un terme de recherche via une commande.
   - **Pertinent** : Cette fonctionnalité aide à localiser rapidement des informations dans un inventaire potentiellement volumineux.
   - **Temporel** : Les résultats sont affichés immédiatement après l'exécution de la recherche.

3. **Génération de rapports**
   - **Spécifique** : Deux types de rapports peuvent être générés :
     - Par catégorie (quantité totale des produits par catégorie).
     - Produits en faible stock (quantité inférieure à un seuil défini).
   - **Mesurable** : Les rapports sont sauvegardés dans un dossier `reports` sous forme de fichiers CSV.
   - **Atteignable** : L'utilisateur peut préciser le type de rapport et les paramètres associés.
   - **Pertinent** : Ces rapports permettent une analyse rapide des stocks.
   - **Temporel** : Les rapports sont générés et sauvegardés immédiatement.

4. Video démo du programme : 
[demo inventory manager.zip](https://github.com/user-attachments/files/18140683/demo.inventory.manager.zip)
    - Démo du programme mis à jour, Type shell intercatif:

https://github.com/user-attachments/assets/ae8ae3d5-bbc5-47aa-b415-c0fe666aae52

