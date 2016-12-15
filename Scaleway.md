# Réseau 
Réseau interne entre rancher server et rancher agent
- eth0: Wan
- eth1: Lan

## Routage vers eth1
####Lister les routes et passerelles:
    ip route
####Résultat
    default via 10.1.74.22 dev eth0
    10.1.74.22/31 dev eth0  proto kernel  scope link  src 10.1.74.23
    10.1.74.24/31 dev eth1  proto kernel  scope link  src 10.1.74.25
    172.17.0.0/16 dev docker0  proto kernel  scope link  src 172.17.0.1
####Ajout des règles de routage au démarrage
    nano /etc/rc.local
