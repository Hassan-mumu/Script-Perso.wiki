### Rapport sur l’utilisation des outils d’IA

Pour le développement de ce programme, les outils suivants ont été utilisés :

1. **ChatGPT**
   - **Utilisation** :
     - Génération d'idées pour structurer les modules (`csv_manager` et `inventory_manager`):
        https://github.com/Hassan-mumu/Script-Perso/commit/dd6ad55ea527b33068002c3a71d5567d043fa443
     - Relecture et validation des concepts clés pour garantir une architecture propre.
     - Introduction de tests pour les classes `csv_manager` et `inventory_manager`:
        https://github.com/Hassan-mumu/Script-Perso/commit/866ab40b2a4a9a46e3f256a9e1e3782324ff9509
     - Assistance dans la rédaction des docstrings pour certaines fonctions.
        https://github.com/Hassan-mumu/Script-Perso/commit/16f1479e6a1e3a4782e1dbb3194fd84081926be5
   - **Exemple** : Lorsque j’avais des doutes sur la gestion des exceptions pour les fichiers CSV invalides, ChatGPT a proposé une stratégie pour lever des erreurs spécifiques et afficher des messages clairs.

3. **PyCharm Pro**
   - **Utilisation** :
     - Débogage du code pour identifier les problèmes de performance.
     - Intégration avec les outils d’analyse de qualité de code.

**Expérience** :
- **Points positifs** :
  - Les suggestions de code ont été précises et adaptées au contexte.
  - Les docstrings générées par ChatGPT ont permis de documenter efficacement le projet.
- **Points négatifs** :
  - Certaines suggestions étaient redondantes ou inutilisables sans modifications importantes.
  - ChatGPT, bien que très utile, n’était pas toujours précis pour des cas très spécifiques (par exemple, des configurations avancées de Pandas).

Généralement, l'IA à grandement facilité ma compréhension du programme et son appropriation me permettant d'adapter mes besoins pour accomplir la tache qui m'a été demandé. Par exemple:
- **tester les cas où il n'y avait pas de fichier sans devoir supprimer les fichier csv de ma structure:**
  - introduction du module @patch pour simuler des erreurs
  - introduction du module tempfile pour faire des test sur un dossier temporaire