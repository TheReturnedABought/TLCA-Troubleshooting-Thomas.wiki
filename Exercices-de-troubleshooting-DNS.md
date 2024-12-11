# Avant propos
j'ai vue que il manque le forward only pour ces situations et je l'ai pas pris en compte pour la correction de ces réseaux.
# Situation 1
## Identification du problème
J'ai commencer le dhcp avec la comande `dhcpd`, le resolver et le soa avec `named`
Lors de l'exécution de la commande ping(client) google.com, l'erreur suivante s'affiche :ping: google.com: Temporary failure in name resolution

## Collecte des symptômes
* On voit ici sur wireshark(entre le client et le switch) que les requetes ont été refusé
![Screenshot 2024-12-03 173523](https://github.com/user-attachments/assets/ae8600d8-d558-40e9-8a62-7ece8d31fd92)
### Analyse:
Protocole DNS
Requêtes DNS :

* Plusieurs requêtes DNS sont envoyées depuis une machine locale (192.168.0.10) vers un serveur DNS (192.168.0.2).
* Ces requêtes concernent différents domaines :
* www.google.com
* www.woodytoys.lab
* Chaque requête reçoit une réponse indiquant un échec (Refused) pour A (adresse IPv4) et AAAA (adresse IPv6).
* Cela signifie que le serveur DNS interrogé refuse de résoudre ces noms de domaine. Cela peut indiquer :
* Une mauvaise configuration du serveur DNS.
* Des restrictions de résolution sur certains noms de domaine.
* Un serveur DNS local qui ne peut pas transmettre la requête à un serveur en amont.
<br />
Requêtes multiples similaires :

Les requêtes répétées indiquent que le client tente de résoudre les noms plusieurs fois malgré les échecs. Cela peut être dû à une absence de réponse initiale ou à une mauvaise configuration du cache DNS local.
<br />
Problèmes identifiés :
* Le problème principal semble être lié au serveur DNS refusant les requêtes. Cela pourrait être :
* Une configuration incorrecte du serveur DNS.
* Une absence d'accès à un DNS en amont.
* Des restrictions dans la configuration de zones ou des règles ACL.
<br />
Apres avoir fait un dig(client) vers google.com on voit que la recursion n'est pas disbonible. 
![Screenshot 2024-11-27 111413](https://github.com/user-attachments/assets/c47d780f-edbe-4a59-a6f2-d07b8b1ebcb5)

## Description du problème
L'erreur "Temporary failure in name resolution" est causée par un problème au niveau de la configuration DNS notament au niveaux de la recursion:
Le fichier /etc/named.conf est mal configuré.

![Screenshot 2024-11-27 111643](https://github.com/user-attachments/assets/127b9618-cbaa-4119-9edc-4e38712152dc)

Et en effet dans la configuration le mauvais reaseux a été indiquer. 

## Proposition de solution
Aller dans la configuration et reparée l'addresse du resseaux. (en changant 192.168.1.0 en 192.168.0.0 dans la configuration du recursion).
Et avec cette solution on voit que le ping fonctionne.

![Screenshot 2024-11-27 112153](https://github.com/user-attachments/assets/3effb68e-dd14-4ce2-a879-9aa94b8436b0)

# Situation 2
## Identification du problème
J'ai commencer le dhcp avec la comande `dhcpd`, le resolver et le soa avec `named`
Lors de l'exécution de la commande ping(client) google.com ca fontionne mais lors de l'exectution de la commande ping(client) www.woodytoys.lab  L'erreur : ping: www.woodytoys.lab: Name or service not known.

![Screenshot 2024-11-27 113352](https://github.com/user-attachments/assets/3b4b67d1-bfa4-440d-8161-c80b5fbd5944)
![Screenshot 2024-11-27 113331](https://github.com/user-attachments/assets/87c3cdb2-36a9-47cf-8cdd-7394554a8fd8)
Wireshark:
![Screenshot 2024-12-03 175312](https://github.com/user-attachments/assets/68bfc728-b4b1-4932-9be6-192516c114ef)
### Analyse:
Échec de la résolution DNS :

* L'échec des requêtes DNS répétées pour www.woodytoys.lab suggère que :
* Le domaine n'est pas correctement configuré dans la zone DNS.
* Le résolveur local ne trouve pas le serveur DNS faisant autorité pour woodytoys.lab.
* Il existe un problème de configuration sur le client ou le serveur.
<br />
ICMP « Destination inaccessible » :

Ces messages surviennent généralement lorsqu'un paquet est envoyé à un port fermé sur une machine distante.
Il peut être lié à l'échec du DNS si le client tente de communiquer sur un port qui n'est pas ouvert.
Cause potentielle :

* Mauvaise configuration des paramètres DNS ou enregistrements manquants pour woodytoys.lab.
L'hôte 192.168.0.3 peut ne pas être configuré pour traiter les requêtes provenant de 192.168.0.2, ce qui provoque des erreurs ICMP.

## Collecte des symptômes
* Lorsque nous utilisons la commande dig pour effectuer une requête DNS (du client ou du résolveur) afin d’obtenir des informations sur le domaine www.woodytoys.lab, la réponse indique que le nom de domaine n’existe pas (NXDOMAIN ou "No such name"). Cependant, lorsque nous utilisons la commande dig sur le SOA nous recevons une réponse valide. Cela signifie que la zone DNS woodytoys.lab est bien configurée et existe dans le serveur DNS. Ceci nous indique que c'est pas un probleme de zone mais de ecoute de port.
![Screenshot 2024-11-27 123206](https://github.com/user-attachments/assets/90ef29b4-473b-4c7c-947d-f9cd583b4359)
![Screenshot 2024-11-27 125857](https://github.com/user-attachments/assets/f9af9525-908e-4d1f-9f28-9ccceae42936)
![Screenshot 2024-11-27 131303](https://github.com/user-attachments/assets/8735cdd8-83c0-4f17-9de3-5f6c7a9a6b8d)

## Description du problème
Le Soa a pas été correctement configurée car elle ecoute pas sur la bonne addresse.

![Screenshot 2024-11-27 121644](https://github.com/user-attachments/assets/9ed9d8c7-7f3a-4e5c-b726-d7d7c3574b32)

## Proposition de solution
Changer le "listen-on {127.0.0.1;}"  en "listen-on {any;}".
Et avec cette solution on voit que le ping(client) et le dig(resolver) fonctionne.

![Screenshot 2024-11-27 121924](https://github.com/user-attachments/assets/631e516d-888a-4487-a767-62a589e2d86d)
![Screenshot 2024-11-27 123458](https://github.com/user-attachments/assets/248d71a0-d8c8-4efa-8612-b7bde1549ceb)

# Situation 3
## Identification du problème
J'ai commencer le dhcp avec la comande `dhcpd`, le resolver et le soa avec `named`
Lors de l'exécution de la commande ping google.com ca fontionne mais lors de l'exectution de la commande ping www.woodytoys.lab  L'erreur : ping: www.woodytoys.lab: Name or service not known. L'erreur avec ping www.woodytoys.lab indique que le serveur DNS ne résout pas ce domaine local.

![Screenshot 2024-11-27 123854](https://github.com/user-attachments/assets/86e33356-8bfc-459f-a4e4-43cbfd0e47c9)
![Screenshot 2024-11-27 123837](https://github.com/user-attachments/assets/2ab5ff5b-8c6e-4cb5-a40d-e8ec46d6f561)

## Collecte des symptômes
* Lorsque on fait un dig(client et resolver) pour avoir le serveur de www.woodytoys.lab on ne trouve pas le nom de domain mais le dig sur le soa fonctionne. Ceci nos indiques que le resolver ne forward pas les requetes vers le soa.
![Screenshot 2024-11-27 124046](https://github.com/user-attachments/assets/e8494e9f-62fb-454d-812c-3ca6695ed30e)
![Screenshot 2024-11-27 131828](https://github.com/user-attachments/assets/d48fc228-667d-4cea-9c76-c285b83f3079)
![Screenshot 2024-12-03 184631](https://github.com/user-attachments/assets/82f7656c-5719-4321-912e-04d82b338e0b)
Wireshark:
![Screenshot 2024-12-03 183813](https://github.com/user-attachments/assets/3ae1dc09-7ff5-445d-9d82-227b874ff20a)
### Analyse:
Requêtes DNS :

* La machine 192.168.0.2 envoie plusieurs requêtes DNS vers différents serveurs DNS (par exemple, 199.7.91.13 et 199.7.83.42) pour résoudre le domaine woodytoys.lab.
* Les réponses montrent :
Plusieurs enregistrements DNS négatifs (No such name), indiquant que le domaine woodytoys.lab n'existe pas.
* Les serveurs DNS consultés retournent des informations supplémentaires comme des enregistrements NSEC, qui indiquent l'absence de noms de domaine dans une plage donnée. 
<br />
Interprétation des réponses DNS :

* Ces réponses suggèrent que le domaine woodytoys.lab n'est pas configuré dans la zone DNS interrogée.
* Les requêtes répétées et les réponses similaires indiquent que le client persiste à résoudre un domaine inexistant, ce qui pourrait être lié à :
* Une erreur de configuration locale (mauvais domaine saisi).
* Une absence de configuration DNS pour woodytoys.lab.
<br />
Problèmes identifiés :

* Le problème majeur ici est que le domaine woodytoys.lab n'existe pas dans les serveurs DNS interrogés.
<br />

Cela peut indiquer :

* Une absence de configuration DNS correcte pour le domaine woodytoys.lab.
* Une configuration incorrecte de la machine cliente (tentative de résolution d'un domaine erroné).

## Description du problème
Le resolver ne foward pas les requetes vers le soa. Il est pas indiqué dans la confirguration que la zone woodytoys.lab se trouve dans le Soa.

![Screenshot 2024-11-27 125037](https://github.com/user-attachments/assets/9cc21bad-dc38-4a79-a343-806dfded67c6)


## Proposition de solution 
Ajouter:
* ![Screenshot 2024-12-03 190037](https://github.com/user-attachments/assets/2d88ddab-7449-4b97-bbe1-2152ed4959f5)
* Ceci manque dans la configuration du resolver pour que il forward bien la requete. comme on voit si on l'ajoute ca nous permet de ping(client) www.woodytoys.lab.
* ![Screenshot 2024-11-27 132953](https://github.com/user-attachments/assets/c6197cee-f3e1-4f9a-bd52-be0fe86643d1)
