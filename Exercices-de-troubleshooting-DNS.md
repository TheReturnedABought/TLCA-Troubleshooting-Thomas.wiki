# Situation 1
## Identification du problème
L'utilisateur signale qu'il ne parvient pas à résoudre des noms de domaine. Lors de l'exécution de la commande ping google.com, l'erreur suivante s'affiche :ping: google.com: Temporary failure in name resolution

## Collecte des symptômes
* Aucune conectivité dns avec le monde exteriur.
![Screenshot 2024-11-27 110955](https://github.com/user-attachments/assets/fb53ff76-8d71-490e-ac30-580272bd4bcd)
* Apres avoir fait un dig vers google.com on voit que la recursion n'est pas disbonible. 
![Screenshot 2024-11-27 111413](https://github.com/user-attachments/assets/c47d780f-edbe-4a59-a6f2-d07b8b1ebcb5)
## Description du problème
L'erreur "Temporary failure in name resolution" est causée par un problème au niveau de la configuration DNS notament au niveaux de la recursion:
Le fichier /etc/named.conf est mal configuré.

![Screenshot 2024-11-27 111643](https://github.com/user-attachments/assets/127b9618-cbaa-4119-9edc-4e38712152dc)

Et en effet dans la configuration le mauvais reaseux a été indiquer. 

## Proposition de solution
Aller dans la configuration et reparée l'addresse du resseaux.
Et avec cette solution on voit que le ping fonctionne.

![Screenshot 2024-11-27 112153](https://github.com/user-attachments/assets/3effb68e-dd14-4ce2-a879-9aa94b8436b0)

# Situation 2


# Situation 3