#Galera

##symptôme
1047 - WSREP has not yet prepared node for application use
ERROR 1047 (08501) Unknown Command
##sources : 
http://galeracluster.com/documentation-webpages/monitoringthecluster.html
http://galeracluster.com/documentation-webpages/quorumreset.html
##Diagnostiques:
Se loger sur les différents serveurs mysql:
###vérifier l’état des serveurs:
    SHOW GLOBAL STATUS LIKE 'wsrep_ready';
Doit retourner On sinon le cluster n’accepte aucune commande
###vérifier la connectivité des serveurs :
    SHOW GLOBAL STATUS LIKE 'wsrep_connected';
Doit retourner On sinon le node n’a pas de connectivité avec les autres éléments du cluster
###vérification de l'état du node : 
    SHOW GLOBAL STATUS LIKE 'wsrep_local_state_comment';
Si non opérationnel retournera Initialized
###Vérification de l’état du cluster :
    SHOW GLOBAL STATUS LIKE 'wsrep_cluster_status';
doit retourner « primary » sinon il faudra reseter le quorum
###vérifier le serveur le plus à jour :
    SHOW STATUS LIKE ‘wsrep_last_committed';
appliquée à chaque serveur permet de récupérer le dernier numéro de transaction effectué sur ce serveur (plus élevé est le plus recent) 
###Réinitialiser le quorum à partir du serveur le plus à jour :
    SET GLOBAL wsrep_provider_options='pc.bootstrap=YES’;
