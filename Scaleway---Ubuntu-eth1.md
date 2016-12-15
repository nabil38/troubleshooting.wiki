#Use eth1 on C2M/C2L
C2M and C2L come with two 2.5Gbit/s interfaces. By default, all the traffic is routed through eth0.

Use eth1 for internal trafic, and eth0 for internet (and nbd connections).
###Route NBD connections through eth0
To prevent your nbd devices from being disconnected, we must explicitely route them through eth0.

Get the nbd server IP address:

    $> ps auxf | grep xnbd-client
    root      1830  0.0  0.0   1772    64 ?        S    09:01   0:00 @xnbd-client --blocksize 4096 --retry=900 10.1.133.45 4896 /dev/nbd0
    root      4265  0.0  0.0  12956   964 pts/0    S+   09:08   0:00          \_ grep --color=auto xnbd-client
Here, the nbd server is 10.1.133.45.

Show your default routes:

    $> ip route
    default via 10.1.169.92 dev eth0
    10.1.169.92/31 dev eth0  proto kernel  scope link  src 10.1.169.93
    10.1.169.94/31 dev eth1  proto kernel  scope link  src 10.1.169.95
The eth0 gateway is 10.1.169.92 (second line), the eth1 gateway is 10.1.169.94 (third line).

####Set start script 
     $> nano /etc/rc.local

####Route the nbd connection through eth0:
    ip route add 10.1.133.45/32 via 10.1.169.92
####Route all the internal traffic through eth1:
    ip route add 10.0.0.0/8 via 10.1.169.94
    ip route add 169.254.0.0/16 via 10.1.169.94

###Verification
To ensure your NBD connection is still valid, try to create a file:

    $> touch whatever
Since it should work, you can remove the file with rm whatever.

Check you can still reach the metadata API:

    $> curl http://169.254.42.42

    {"api": "api-metadata", "description": "Metadata API, just query http://169.254.42.42/conf or http://169.254.42.42/conf?format=json to get info about yourself"}

Ensure your are really using eth1 for internal traffic:

    $> ip route get 169.254.42.42
    169.254.42.42 via 10.1.169.94 dev eth1  src 10.1.169.95

    $> ip route get 10.0.1.2 # 10.0.1.2 is a random IP address in 10.0.0.0/8
    10.0.1.2 via 10.1.169.94 dev eth1  src 10.1.169.95

###Rancher server connection over eth1

    $> nano /etc/hosts
    10.2.67.23    rancher.titeya.com # 10.2.67.23 is the rancher server IP on Lan