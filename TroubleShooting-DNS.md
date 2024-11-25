# - Cas 1
## Identification du problème
Ayant pingué www.google.com et www.woodytoys.lab (fig 1.1) depuis la machine du directeur, je constate que le résolution DNS ne se fait ni dans un domaine externe par le résolveur, ni dans le domaine interne.
Ensuite, un "dig www.google.com" (fig 1.2) et un "dig -x 192.168.0.3" (fig 1.3), ne renvoient pas la réponse attendue.
## Collecte de symptômes
- Dans le "dig google.com" (fig 1.2) effectué par la machine du directeur, nous pouvons voir que le status est "refusé". Cela pourrait dire que la machine du directeur pourrait ne pas faire partie des ip pouvant faire une requête auprès du résolveur DNS.
- Dans le "dig -x 192.168.0.3" (fig 1.3) (dig pour vérifier la partie reverse DNS) effectué par la machine du directeur, nous pouvons voir qu'il y'a une message de warning disant que la récursion est requise mais pas possible dans ce cas. Ce qui laisserait entendre une mauvaise configuration du résolveur au niveau des requêtes récursives.
- J'ai effectué une trace wireshark fig(1.4) entre le pc Directeur et le switch au moment d'un ping www.google.com, pour être sûr, et nous pouvons confirmer que c'est bien le resolveur qui refuse les requêtes du pc Directeur. Nous pouvons en même temps dire que le DNS est bien lancé sur le port 53 grâce au port source de la trame affichée.
- Nous allons ensuite directement dans le resolveur pour, premièrement vérifier que le fichier de configuration est bien à l'endroit par "défaut" (etc/bind/) (fig 1.5). Ensuite allons dans le fichier de configuration du DNS (named.conf) et nous pouvons constater que (fig 1.6) les requêtes récursives sont activés mais que le subnet /24 autorisé à faire ces requêtes est le 192.168.1.0.
## Description du problème
Le problème est que le resolveur est mal configuré, notre subnet est le 192.168.0.0/24 alors que le subnet whitelist dans les requêtes récursives est le 192.168.1.0/24.
Nous pouvons dès lors faire le lien entre le "dig www.google.com" et son status refusé, le "dig -x 192.168.0.3" et son message de  warning disant que la récursion est impossible et le fait que notre subnet n'étais pas admis dans les requêtes récursives.
## Proposition de solution
Corriger le fichier "named.conf" de configuration en mettant le correct subnet dans le champ "allow-recursion" et relancer le service !
