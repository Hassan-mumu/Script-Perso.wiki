### Rapport sur l’utilisation des outils d’IA

Pour le développement de ce programme, les outils suivants ont été utilisés :

1. **ChatGPT**
   - **Utilisation** :
     - Génération d'idées pour structurer les modules (`csv_manager` et `inventory_manager`):
        
        - prompt utilisé:
                
          ![image](https://github.com/user-attachments/assets/68f627de-3e99-4def-880d-efb970de3523)
        
        Par la suite j'ai pu obtenir ça :
        https://github.com/Hassan-mumu/Script-Perso/commit/dd6ad55ea527b33068002c3a71d5567d043fa443

     - Relecture et validation des concepts clés pour garantir une architecture propre.

       structure sur laquelle je me suis basé, proposé par chatgpt:  
            ![image](https://github.com/user-attachments/assets/fadb84d6-8d09-448e-9ff8-2e5503c22720)

     - Introduction de tests pour les classes `csv_manager` et `inventory_manager`:
        https://github.com/Hassan-mumu/Script-Perso/commit/866ab40b2a4a9a46e3f256a9e1e3782324ff9509
     - Assistance dans la rédaction des docstrings pour certaines fonctions.
        https://github.com/Hassan-mumu/Script-Perso/commit/16f1479e6a1e3a4782e1dbb3194fd84081926be5
    - rédaction du README.md :
       - prompt utilisé :
  
        ![image](https://github.com/user-attachments/assets/e20d5def-a307-4423-b757-290ec16ed7fc)

       - https://github.com/Hassan-mumu/Script-Perso/commit/70084499dfae016b4fb6cfd5a0d6cd6ffa89ab28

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
- **Comment faire des tests sur un programme qui fonctionne en ligne de commande :**
  - revision du projet pour permettre au module `argparse` d'etre utiliser et de permettres au test unitaire de fonctionné
    - prompt utilisé :
    
         ![image](https://github.com/user-attachments/assets/f2623bef-c07f-4bd3-a11a-e467fc3f1701)

    - réponse proposé :
         
         ![image](https://github.com/user-attachments/assets/0c5517ba-c00e-4a4c-8964-af7bb9421531)

    - au final j'ai juste mis toute la gestion en ligne de commande dans le fichier `main.py` et le problème s'est résolu quand j'ai introduit argparse 
- **tester les cas où il n'y avait pas de fichier sans devoir supprimer les fichier csv de ma structure:**
  - introduction du module @patch pour simuler des erreurs
  - introduction du module `tempfile` pour faire des test sur un dossier temporaire