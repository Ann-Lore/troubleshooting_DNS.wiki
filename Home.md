Schoonyans Ann-Lore 2TL2

# Troubleshooting-dns-1
### Identification du problème

Lorsque que le client veut faire un ping avec un nom de domaine pleinement qualifié qui est soit externe ou interne au réseau, il a une erreur avec l’adresse donnée

![ping](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/ping_img1.png)

### Collecte des symptômes

Lors d’un ping de la direction vers google, on obtient l’erreur suivante, cela a pour but de montrer qu’on arrive pas atteindre ce FQDN. 

![ping](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/ping_img2.png)

Lors de ce ping, toujours de la direction vers google, sur Wireshark, on constate que la requête DNS a été refusée ce qui signifie que la requête est bien arrivée au résolveur mais qu’il refuse de répondre.

![wireshark](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/wireshark_img3.png)

Lors d’un dig avec l’adresse de résolveur vers le nom de domaine complet de google, son statut est refusé et il ne répond pas à la requête donc on ne reçoit pas l’adresse IP que l’on recherchait.

![dig](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/dig_img4.png)

Lorsqu’on regarde dans le fichier de configuration du résolveur ( named.conf ), on observe que le réseau spécifié dans le allow-recursion pose problème parce que ce n’est pas le réseau de woodytoys.lab.

![config résolveur](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/conf_resolv_img5.png)

### Description du problème 

L’erreur se trouve dans la configuration du résolveur, lors de la déclaration des IP pouvant faire des requêtes récursives, on met la loopback qu’ici ne pose pas de problème, par contre l’adresse du réseau (192.168.1.0/24) précisée n’est pas celle du réseau interne où l’on travaille. Lorsqu’on envoie alors une requête vers le résolveur avec comme adresse de réseau 192.168.0.0/24, le résolveur a l’obligation de rejeter la demande, de ce fait on n’obtient aucune adresse de sa part.

### Proposition de solution 

Pour résoudre ce problème, il faut uniquement changer dans la configuration du résolveur le réseau pour lequel il accepte les requêtes récursives, c’est-à-dire remplacer le 192.168.1.0 par 192.168.0.0.

![config résolveur corrigé](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/conf_resolv_corr_img6.png)

Après cette modification, on voit que le problème est résolu, lorsqu’on réalise un ping en externe ou dans le réseau interne, on constate que des paquets sont bien transmis sans perte.

![ping réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/ping_reussi_img7.png)

![ping réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/ping_reussi_img8.png)

Lors d’un dig, on voit que le status est bien NOERROR et que l’on obtient bien l’adresse pour contacter [www.google.com](http://www.google.com/).

![dig réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/dig_reussi_img9.png)

Sur Wireshark, on voit bien aussi que le problème a bien été résolu et qu’on a une réponse.

![wireshark réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex1/wireshark_reussi_img10.png)

# Troubleshooting-dns-2

### Identification du problème

Lorsqu’on réalise un ping vers un nom de domaine complet interne au réseau, il y a un problème avec celui-ci mais cela fonctionne bien avec un en réseau externe.

![ping](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/ping_im1.png)

### Collecte des symptômes

Lors d’un ping de la direction vers www.woodytoys.lab, on obtient une erreur, on peut en déduire que la résolution ne se fait pas correctement.

![ping](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/ping_im2.png)

Lors de ce ping, dans Wireshark, on voit qu’on reçoit bien une réponse du résolveur mais en disant qu’il ne trouve pas le nom de domaine demandé. 

![wireshark](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/wireshark_img3.png)

Lors de la commande dig, on voit que le statut est NXDOMAIN donc il ne trouve pas le nom de domaine complet, et on obtient pas l’adresse IP souhaitée.

![dig](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/dig_img4.png)

Lorsqu’on va voir dans la configuration du SOA ( named.conf ), on se rend compte qu’il n’écoute que les requêtes locales sur sa machine (loopback).

![config soa](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/conf_soa_img5.png)

### Description du problème
 
Dans la configuration du SOA ( named.conf ), celui-ci n’écoute que les requêtes locales sur sa machine ce qui signifie que lorsqu’on lui demande une information à partir d’une autre machine, il ne l’écoute pas et donc on ne reçoit pas de réponse.

### Proposition de solution 

Afin de résoudre le problème, on permet au SOA d’écouter toutes les interfaces ou on peut aussi limiter les interfaces à celles qui sont vraiment nécessaires si besoin.

![config soa corrigé](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/conf_soa_corr_img6.png)


Pour vérifier que cela règle le problème, on essaye de faire un ping vers un nom de domaine, on peut aussi faire un dig pour s’assurer que l’erreur ne s’affiche plus. Enfin, on sait voir dans Wireshark qu’on a bien ce qu’on s’attendait comme adresse IP. Avec le ping, on voit que des paquets sont bien transmis sans perte et le dig affiche bien la réponse à la requête demandée.

![ping réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/ping_reussi_im7.png)

![dig réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/dig_reussi_img8.png)

![wireshark réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex2/wireshark_reussi_img9.png)

# Troubleshooting-dns-3

### Identification du problème

Lors d’un ping, on constate que l’on sait correctement atteindre le réseau externe mais cela apporte une erreur lors de l’appel d’un nom de domaine pleinement qualifié dans le réseau interne.

![ping](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/ping_img1.png)

### Collecte des symptômes

Quand on regarde ce que donne le ping de la machine de direction avec le FQDN de woodytoys.lab, celui-ci dit qu’il ne sait pas le joindre donc il y a un problème de résolution.

![ping](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/ping_img2.png)

Sur Wireshark pendant ce ping, on voit que le résolveur reçoit bien la requête mais qu’il ne trouve pas l’adresse spécifiée.

![wireshark](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/wireshark_img3.png)

En réalisant un dig du résolveur vers [www.woodytoys.lab](http://www.woodytoys.lab/), on obtient pas la réponse à notre demande et il nous informe que le statut est en NXDOMAIN, ce qui signifie que le nom de domaine n’a pas été trouvé.

![dig](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/dig_img4.png)

Lorsqu’on va voir dans la configuration du résolveur, on voit qu’il effectue les requêtes via le serveur racine en demandant au DNS public qui lui ne connait pas les zones internes du réseau.

![config résolveur](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/conf_resolv_img5.png)

### Description du problème 

L’erreur est dans la configuration du résolveur ( named.conf ) parce que les zones internes comme woodytoys.lab n’existe pas dans le DNS public et qu’il cherche à partir de là vu qu’il n’y a que ça qui a été configuré. 

### Proposition de solution 

Afin de résoudre ce problème, il faut spécifié au résolveur que pour la zone woodytoys.lab et la zone inverse, il ne doit pas faire les requêtes récursives mais transférer ces requêtes au SOA.

![config résolveur corrigé](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/conf_resolv_corr_img6.png)

Cela règle bien le problème car lors d’un ping, les paquets sont bien transmis sans perte, le dig donne bien l’adresse demandée et n’émet pas d’erreur. Dans Wireshark, on a aussi bien obtenu la réponse à la requête effectuée.  

![ping réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/ping_reussi_img7.png)

![dig réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/dig_reussi_img8.png)

![dig réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/dig_reussi_img9.png)

![wireshark réussi](https://github.com/Ann-Lore/troubleshooting_DNS/blob/main/ex3/wireshark_img10.png)
