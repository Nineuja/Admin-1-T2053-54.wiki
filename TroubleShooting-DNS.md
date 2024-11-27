# - Cas 1
## Identification du problème
Ayant pingué www.google.com et www.woodytoys.lab (fig 1.1) depuis la machine du directeur, je constate que la résolution DNS ne se fait ni dans un domaine externe par le résolveur, ni dans le domaine interne.
Ensuite, un "dig www.google.com" (fig 1.2) et un "dig -x 192.168.0.3" (fig 1.3), ne renvoient pas la réponse attendue.

![Capture d’écran 2024-11-26 000332](https://github.com/user-attachments/assets/f5683a3a-90fd-4ef5-9361-390422d32994) fig 1.1

![dig google](https://github.com/user-attachments/assets/4b7f188a-851d-400d-8c73-1ad215ddd143) fig 1.2

![dig reverse](https://github.com/user-attachments/assets/ec5d1e60-0955-44e3-bbe5-949c954cf0ec) fig 1.3

## Collecte de symptômes
- Dans le "dig google.com" (fig 1.2) effectué par la machine du directeur, nous pouvons voir que le status est "refusé". Cela pourrait dire que la machine du directeur pourrait ne pas faire partie des ip pouvant faire une requête auprès du résolveur DNS.
- Dans le "dig -x 192.168.0.3" (fig 1.3) (dig pour vérifier la partie reverse DNS) effectué par la machine du directeur, nous pouvons voir qu'il y'a un message de warning disant que la récursion est requise mais pas possible dans ce cas. Ce qui laisserait entendre une mauvaise configuration du résolveur au niveau des requêtes récursives.
- J'ai effectué une trace wireshark fig(1.4) entre le pc Directeur et le switch au moment d'un ping www.google.com, pour être sûr, et nous pouvons confirmer que c'est bien le resolveur qui refuse les requêtes du pc Directeur. Nous pouvons en même temps dire que le DNS est bien lancé sur le port 53 grâce au port source de la trame affichée.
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

Voici une capture après le Patch des pings et d'un dig inverse après le patch des problèmes :

![ping google et woodytoys success](https://github.com/user-attachments/assets/e0254e16-7097-4651-a1f3-b6bbe3c581a0)

![dig inverse success](https://github.com/user-attachments/assets/f6e5f2b6-91b8-4572-a9af-73b6b456bf33)

