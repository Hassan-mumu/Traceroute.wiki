## **En tant qu'utilisateur :**

### **1. User Story : Exécution du traceroute**  
Je veux exécuter un traceroute vers une cible (par exemple, une adresse IP ou un domaine),  
Afin de pouvoir obtenir les adresses IP des sauts sur le chemin jusqu'à la cible.

#### Critères d'acceptation :
- L'utilisateur peut entrer une adresse IP ou un nom de domaine comme cible.
- Le programme exécute le traceroute à l'aide de la commande système appropriée (`traceroute` ou `tracert`).
- Les adresses IP des sauts sont extraites et affichées dans le terminal si l'option `--progressive` est activée.

---

### **2. User Story : Envoi des résultats au serveur**
Je veux envoyer les résultats du traceroute à un serveur distant,  
Afin que les résultats puissent être enregistrés et traités par le serveur.

#### Critères d'acceptation :
- L'utilisateur peut spécifier l'adresse IP et le port du serveur.
- Le programme établit une connexion au serveur et envoie les résultats du traceroute, un saut à la fois.
- Le programme ferme la connexion après l'envoi complet des résultats.

---

### **3. User Story : Enregistrement local des résultats**
Je veux enregistrer les résultats du traceroute dans un fichier local,  
Afin de pouvoir conserver une copie des résultats pour une analyse ultérieure.

#### Critères d'acceptation :
- L'utilisateur peut spécifier un fichier de sortie via l'option `-o` ou `--output-file`.
- Les résultats du traceroute sont enregistrés dans le fichier spécifié, chaque adresse IP étant sur une ligne séparée.

---

### **4. User Story : Affichage progressif des résultats**
Je veux voir les résultats du traceroute s'afficher en temps réel pendant l'exécution,  
Afin de suivre le chemin des paquets à mesure qu'ils traversent les différents sauts.

#### Critères d'acceptation :
- L'utilisateur peut activer l'option `--progressive` pour afficher les résultats au fur et à mesure de l'exécution du traceroute.
- Chaque adresse IP est affichée immédiatement après son extraction.

---

### **5. User Story : Interface en ligne de commande (CLI) pour le client**
Je veux pouvoir configurer le client via une interface en ligne de commande (CLI),  
Afin de spécifier la cible, le serveur, le port, et d'autres options comme l'enregistrement local ou l'affichage progressif.

#### Critères d'acceptation :
- L'utilisateur peut spécifier la cible (adresse IP ou domaine) en argument.
- L'utilisateur peut spécifier l'adresse IP du serveur, le port et un fichier de sortie via des options de ligne de commande.
- Le programme affiche un message d'erreur si des arguments obligatoires sont manquants ou mal spécifiés.

---

## **En tant qu'administrateur du serveur** 

### **1. User Story : Démarrage du serveur**
 
Je veux démarrer un serveur qui écoute les connexions entrantes sur un port spécifié,  
Afin de recevoir et d'enregistrer les résultats du traceroute envoyés par les clients.

#### Critères d'acceptation :
- Le serveur écoute sur un port spécifié (par défaut 12345).
- Le serveur accepte les connexions entrantes d'un ou plusieurs clients.
- Le serveur enregistre les résultats reçus dans un fichier local spécifié par l'administrateur.
- Le serveur continue à accepter des connexions jusqu'à ce qu'il soit arrêté manuellement (par exemple, avec `Ctrl+C`).

---

### **2. User Story : Gestion des connexions client-serveur**
Je veux que le serveur gère correctement les connexions des clients,  
Afin que les résultats du traceroute puissent être reçus et enregistrés sans perte de données.

#### Critères d'acceptation :
- Le serveur peut accepter plusieurs connexions, chaque client envoyant ses résultats séparément.
- Les données envoyées par chaque client sont reçues et enregistrées dans l'ordre.
- Le serveur ferme correctement la connexion après avoir reçu les résultats du client.

---

### **3. User Story : Gestion des erreurs du serveur**
Je veux que le serveur gère les erreurs de manière appropriée,  
Afin d'éviter les plantages et de fournir des messages d'erreur utiles à l'utilisateur.

#### Critères d'acceptation :
- Si une erreur se produit lors de la connexion ou de la réception des données, un message d'erreur est affiché.
- Si le serveur est arrêté manuellement (par exemple, avec `Ctrl+C`), un message d'arrêt propre est affiché.
- Si un client envoie des données invalides ou ne se connecte pas correctement, le serveur gère l'erreur sans interrompre le fonctionnement global.

---

## **En tant qu'utilisateur ou administrateur**  

### **User Story : Test et validation du programme**
Je veux pouvoir tester le programme dans un environnement local,  
Afin de m'assurer que le serveur et le client fonctionnent correctement avant de les déployer.

#### Critères d'acceptation :
- Le programme peut être testé localement en exécutant à la fois le serveur et le client sur la même machine.
- Le client peut envoyer des résultats au serveur en utilisant `127.0.0.1` comme adresse du serveur.
- Les résultats du traceroute sont correctement envoyés, enregistrés et affichés.

---

## Conclusion

Ces **user stories** couvrent les principales fonctionnalités de mon programme, du point de vue des utilisateurs et des administrateurs. Elles permettent de s'assurer que toutes les étapes du programme sont bien définies, de l'exécution du traceroute à l'enregistrement des résultats et à la gestion des connexions client-serveur. Ces stories peuvent également servir de base pour des tests fonctionnels et des améliorations futures du programme.