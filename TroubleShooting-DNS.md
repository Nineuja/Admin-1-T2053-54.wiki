### Vandermeulen Arnaud 2TM1 25/11/2024

# Cas 1 
## Identification du problème
Ayant pingué www.google.com et www.woodytoys.lab (fig 1.1) depuis la machine du directeur pour vérifier le bon fonctionnement du résolveur et du SOA , je constate que la résolution DNS ne se fait ni dans un domaine externe par le résolveur, ni dans le domaine interne.
Ensuite, un "dig www.google.com" (fig 1.2) et un "dig -x 192.168.0.3" (fig 1.3), ne renvoient pas la réponse attendue.

![Capture d’écran 2024-11-26 000332](https://github.com/user-attachments/assets/f5683a3a-90fd-4ef5-9361-390422d32994) fig 1.1

![dig google](https://github.com/user-attachments/assets/4b7f188a-851d-400d-8c73-1ad215ddd143) fig 1.2

![dig reverse](https://github.com/user-attachments/assets/ec5d1e60-0955-44e3-bbe5-949c954cf0ec) fig 1.3

## Collecte de symptômes
- Dans le "dig google.com" (fig 1.2) effectué par la machine du directeur, nous pouvons voir que le status est "refusé". Cela pourrait dire que la machine du directeur pourrait ne pas faire partie des ip pouvant faire une requête auprès du résolveur DNS.
- Dans le "dig -x 192.168.0.3" (fig 1.3) (dig pour vérifier la partie reverse DNS) effectué par la machine du directeur, nous pouvons voir qu'il y'a un message de warning disant que la récursion est requise mais pas possible dans ce cas. Ce qui laisserait entendre une mauvaise configuration du résolveur au niveau des requêtes récursives.
- J'ai effectué une trace wireshark fig(1.4) entre le pc Directeur et le switch au moment d'un ping www.google.com, pour être sûr, et nous pouvons confirmer que c'est bien le resolveur qui refuse les requêtes du pc Directeur. Nous pouvons en même temps dire que le DNS est bien lancé sur le port 53 grâce au port source de la trame affichée (alors pas besoin de netstat -ntlpu).
- Nous allons ensuite directement dans le resolveur pour, premièrement vérifier que le fichier de configuration est bien à l'endroit par "défaut" (/etc/bind/). Ensuite allons dans le fichier de configuration du DNS (named.conf) (fig 1.5) et nous pouvons constater que les requêtes récursives sont activées mais que le subnet /24 autorisé à faire ces requêtes est le 192.168.1.0.
- Après correction du DNS interne, le DNS inverse ne fonctionnait pas. J'ai donc été vérifier dans le fichier de configuration du resolver et il manquait 2 forward only dans les zones du DNS fig(1.6).

![Wshark ping google](https://github.com/user-attachments/assets/99dc2621-587a-41be-b8f0-ab982d82d636) fig 1.4

![named conf](https://github.com/user-attachments/assets/46a94d49-74db-462e-b9a4-c22e721a42de) fig 1.5

![forward](https://github.com/user-attachments/assets/3f1a75cd-d1d0-4363-a2b5-8271547c4e3d) fig 1.6


## Description du problème
Le problème est que le resolveur est mal configuré, notre subnet est le 192.168.0.0/24 alors que le subnet whitelist dans les requêtes récursives est le 192.168.1.0/24.
Nous pouvons dès lors faire le lien entre le "dig www.google.com" et son status refusé, le "dig -x 192.168.0.3" et son message de  warning disant que la récursion est impossible et le fait que notre subnet n'étais pas admis dans les requêtes récursives.

Pour le reverse DNS le manque de forward only dans les zones présentes dans le fichier de configuration du resolver empechaient le bon fonctionnement du DNS inverse.

## Proposition de solution
Corriger le fichier "named.conf" de configuration en mettant le correct subnet dans le champ "allow-recursion" et relancer le service !
Mettre le "forward only" dans les zone du resolver ou il est en mode forwarder.
Et ne pas oublier d'incrémenter le numéro de série du fichier de configuration

Voici une capture après le Patch des pings et d'un dig inverse après le patch des problèmes :

![ping google et woodytoys success](https://github.com/user-attachments/assets/e0254e16-7097-4651-a1f3-b6bbe3c581a0)

![dig inverse success](https://github.com/user-attachments/assets/f6e5f2b6-91b8-4572-a9af-73b6b456bf33)

# Cas 2

## Identification du problème
Je lance un "ping www.google.com" et un "ping www.woodytoys.lab" (fig 2.1) afin d'établir si le service du resolver et du SOA fonctionnent. Le ping vers google est effectué avec succès mais pas le ping vers le domaine interne.

![ping problème 1](https://github.com/user-attachments/assets/8e141117-5376-48c7-a723-693ddbb32523)

## Collecte de symptômes
- J'effectue un "dig woodytoys.lab" (fig 2.2) depuis le poste du directeur, qui me renvoie un statut "NXDOMAIN" ce qui veut dire que le domaine n'existe pas et l'ip du SOA n'apparait pas non plus dans le dig. Je vais donc aller vérifier si le resolver renvoie bien la requête vers le SOA.
- Je regarde le fichier "named.conf" (fig 2.3) dans le dossier /etc/bind/ du resolver, je patch le manque de forward only dans les zones où le resolver est de type forwarder mais aucune autre erreur visible dans ce fichier de configuration.
- Pour vérifier au cas où, après le patch des forward only, j'ai effectué un "dig woodytoys.lab" qui m'a renvoyé un "servfail" au lieu du "NXDOMAIN précédent.
- Je lance donc une capture wireshark à l'entrée du SOA (fig 2.4). Sur celle-ci, nous pouvons voir qu'un dig www.woodytoys.lab effectué par le poste de direction à ce moment là, est redirigé par le résolveur au SOA mais que le SOA réponds au résolveur que son port ciblé (53) n'est pas accessible.
- Je lance donc un "netstat -nltpu" (fig 2.5) sur le SOA afin de vérifier que le processus est bien associé au bon port et à la bonne interface. Malheureusement, nous pouvons voir que le processus tourne bien sur le port 53 mais n'écoute uniquement sur l'interface 127.0.0.1, ce qui correspond à la boucle locale.
- Je vais maintenant regarder le fichier de configuration "named.conf" du SOA, j'effectue d'abord un "named-checkconf named.conf" (fig 2.6) dessus pour vérifier la syntaxe du fichier de configuration et la commande ne me retourne rien. J'enchaine en ouvrant le fichier de configuration (fig 2.7), c'est là que j'ai découvert que le SOA n'écoutait, effectivement, les requêtes uniquement sur l'interface correspondant à l'Ip 127.0.0.1.

![dig woodytoys 2](https://github.com/user-attachments/assets/edbe590d-85e2-4ae3-b8d6-0905f534510a) fig 2.2

![named conf 3](https://github.com/user-attachments/assets/6944694a-1c36-4b7e-bd45-3c99056a9780) fig 2.3

![wireshark resolv soa](https://github.com/user-attachments/assets/8a3dd209-1164-4a5c-a01e-8bed457d74bd) fig 2.4

![netstat nltpu](https://github.com/user-attachments/assets/19e9d1ed-b7a5-4c3c-af76-3af6936aa50a) fig 2.5

![named-checkconf 4](https://github.com/user-attachments/assets/344f9ac5-c84e-4f7a-ba64-484fc0da2971) fig 2.6

![named conf SOA 5](https://github.com/user-attachments/assets/61726f1c-7b32-43ef-b726-4b2e4a38eeec) fig 2.7

## Description du problème
Le fait que le SOA n'écoute pas les requêtes sur la bonne interface fait qu'il ne peut pas les traiter puisqu'il ne les reçoit pas. L'ip 127.0.0.1 correspondant à son local host.

## Proposition de solution
Je change donc l'intérieur du champs "listen-on", dans le fichier "named.conf" du SOA en "any" .
Finalement je peux effectuer un "ping www.woodytoys.lab" (fig 2.8) qui renverra bien une réponse positive. 

![Ping woodytoys succes 6](https://github.com/user-attachments/assets/7b1c90c6-af6d-4fd7-bab6-12f018cb71fc) fig 2.8

# Cas 3 

## Identification du problème 
J'effectue un ping vers www.google.com et vers www.woodytoys.lab (fig 3.1) depuis le poste de travail du directeur afin de vérifier la connectivité et la résolution dns vers le domaine google.com et vers notre domaine interne. Le ping vers google s'effectue sans problème mais le ping vers woodytoys.lab échoue.

![1-ping user](https://github.com/user-attachments/assets/bfab3c3d-96d0-450d-b366-2426db0b6860) fig 3.1

## Collecte de symptômes
- En premier je vais effectuer un "dig www.woodytoys.lab" (fig 3.2) depuis le poste de travail du directeur afin de potentiellement voir d'où viens le problème. Je constate que le dig me renvoie un statut "NXDOMAIN" et ne me renvoie pas l'ip du SOA. Je pense donc à une erreur dans la configuration du résolveur.
- Pour vérifier ça, j'effectue un "dig @192.168.0.3 www.woodytoys.lab" (fig 3.2), qui me renvoie une réponse correcte et sans erreur.
- Sur base de toutes ces infos, que le SOA fonctionne correctement, que nous pouvons effectuer un ping vers www.google.com et le fait que le dig www.woodytoys.lab me dis que le domaine n'existe pas. Je pense que ça doit être un problème de configuration de zone dans le résolveur vu qu'il écoute mes requêtes mais qu'il n'arrive pas à me rediriger vers le SOA qui fonctionne parfaitement.
- Je vais donc vérifier le fichier de configuration du résolveur (fig 3.3) au niveau de sa gestion de zone. Je constate directement qu'il ne prends pas en charge les zones internes de woodytoys.lab inverses et reverses.

![dig soa](https://github.com/user-attachments/assets/f166446d-da94-491a-a07f-9969f5efe0e3) fig 3.2

![2-init dig woody](https://github.com/user-attachments/assets/94791adb-d3e3-4665-92bc-75bb790f3653) fig 3.3

![3 conf resol avant](https://github.com/user-attachments/assets/749a67ad-9493-4d80-b490-3ba6bc8f8690) fig 3.4

## Description du problème
Il n'y avait pas de zone configurée pour la zone interne woodytoys.lab dans le fichier de configuration du résolveur. Le résolveur ne cherchais donc pas www.woodytoys.lab auprès du SOA interne mais sûrement dans internet. 

## Proposition de solution
Il suffit donc de rajouter une zone pour woodytoys.lab (fig 3.5) en type forward pour qu'il puisse renvoyer les requêtes internes vers notre SOA. (optionnellement la même chose pour le DNS inverse)

![4 conf resolv after](https://github.com/user-attachments/assets/257ba622-14a1-4f8c-a0dd-d2e3fa2a44a0) fig 3.5

![ping success](https://github.com/user-attachments/assets/0dc84f1c-6c07-49e0-b5d0-babca7667f2b) success ping depuis le poste directeur vers google et www.woodytoys.lab



