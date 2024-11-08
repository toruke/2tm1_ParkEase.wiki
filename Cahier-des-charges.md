Voici le texte corrigé sans modification du contenu, seulement les corrections orthographiques :

---

# 2tm1_ParkEase  
Cahier des charges  
_________________________________________________________________________________  
## 1. Présentation du client :  

M. Stationneur est gérant d’un parking à plusieurs étages. **Dû** à la densité du trafic dans la zone et à la gestion manuelle de la logistique, des erreurs humaines sont fréquentes et **entraînent** des irrégularités dans la comptabilité.  
_________________________________________________________________________________  

## 2. Présentation du projet :  

Ce projet vise à simplifier la gestion du parking et éviter les erreurs en centralisant les opérations via un système numérique. Le client souhaite aussi avoir une vue d’ensemble des places disponibles **au biais** d’un affichage dynamique.  

_________________________________________________________________________________  

## 3. Objectif du client  

L’objectif du client est de simplifier la retranscription des plaques, le calcul des paiements mais également de vérifier combien de places sont libres.  
Permettre de suivre en temps réel les voitures qui entrent et sortent du parking.  
De générer facilement les paiements, et d’avoir une vue claire sur les places disponibles.  
Générer un rapport simple à la fin de la journée pour savoir combien ce dernier a gagné et combien de voitures sont passées.  
_________________________________________________________________________________  

## 4. Profil des utilisateurs :  

M. Stationneur et les employés du parking. Ils ont besoin d’un système simple et intuitif.  
_________________________________________________________________________________  

## 5. Fonctionnalités :  

**L'exécution du programme ainsi que tous les affichages se font via l'invite de commande Windows.**  

Les fonctionnalités sont :  

- Le suivi des places : L'ajout d'un paramètre lors de l'exécution du programme affichera le nombre de places restantes.  

- La gestion des entrées et sorties : L'ajout et le retrait de véhicule du parking se fait via un paramètre "--management" lors de l'exécution du programme. Celui-ci prend deux **valeurs** : l'état du véhicule ("in", "out") et la plaque du véhicule concerné. Le programme confirme l'action par un message.  

- Le calcul et la gestion des paiements : À la sortie d'un véhicule, le programme calcule automatiquement le prix à payer par le client du parking en fonction des tarifs liés aux tickets unitaires ou aux abonnements annuels. Le résultat s'affiche en euro et le programme demande ensuite le mode de **paiement** utilisé. Un message de confirmation sera affiché par la suite.  

- Gestion des abonnements : Permet aux personnes disposant d'un abonnement d'une durée déterminée d'accéder au parking sans frais supplémentaires lors de la sortie. Le programme vérifiera automatiquement si un utilisateur possède un abonnement actif et affiche un message de confirmation.  

- Rapports détaillés : Avoir des statistiques sur l’occupation du parking et en déduire les heures de pointe ainsi que le nombre de véhicules qui passent par jour. L'ajout d'un paramètre au programme lancera le **calcul** du rapport et l'affichage du résultat.  

- Des alertes automatiques : Recevoir un avertissement lors de l'ajout d'un véhicule quand le parking est presque plein.  
_________________________________________________________________________________  

## 6. Exigences non fonctionnelles :  

- Interface claire et intuitive du système.  
- Formation de base pour apprendre aux prestataires l’utilisation du système et support technique au démarrage.  
- Sécurité des données sensibles conforme au RGPD.  
_________________________________________________________________________________  

## 7. Contraintes :  

- Le système doit fonctionner sur un seul ordinateur hors connexion avec des sauvegardes sur un disque dur local.  
- Conformité au RGPD en ce qui concerne la sécurité des données sensibles.  
- Budget entre 15 000 et 20 000 euros.  
- Le système doit être opérationnel dans un délai de 4 à 5 mois.  
_________________________________________________________________________________  

## 8. Gestion du projet :  

Deux réunions par semaine pour faire le point sur l’avancement. Récapitulatif des étapes validées et à venir.  
_________________________________________________________________________________

## 9. Minimum Viable Product (MVP) :  

Le MVP devra inclure les fonctionnalités suivantes :  
- Gestion des entrées/sorties via l'invite de commandes. Le programme prendra en paramètre la plaque de la voiture et si elle rentre ou sort du parking.  
- Suivi des places disponibles. L'affichage sera un texte court dans l'invite de commandes qui confirme la plaque du véhicule et son état (entré/sorti). Il sera aussi précisé une mise à jour du nombre de places libres.  

_________________________________________________________________________________  