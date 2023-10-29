# Configuration de l’accès au laboratoire  

Dans le cadre des travaux pratiques du cours d'Administration des réseaux, on travail sur un datacenter TI. Ce datacenter est composé d’un ensemble de serveurs sur lesquels tournent des hyperviseurs.  
Cela va permettre la création de machines et de réseaux virtuels de manière souple, sur les serveurs physiques.
L’accès au datacenter est bien évidemment protégé, et pour y accéder, il faut passer par un VPN OpenVPN.  

Pour cela, vous aurez besoin :  

* d’un [client OpenVPN](https://openvpn.net/client/)  
* d’un [fichier de configuration OpenVPN](https://ephec-my.sharepoint.com/:u:/g/personal/he202145_students_ephec_be/EXebnADNkxZLq6-2Q1A2LU0BmKtKlCXM7T1EZZhBZaNRcQ?e=fZLrfH)  
* de credentials Active Directory vous donnant accès à l’OpenVPN et aux hyperviseurs (fournis par les profs).  

### Étape 1 : Installation d’un client OpenVPN  
Installer le client OpenVPN sur votre machine personnelle. Vous pouvez le trouver en cliquant sur le lien dans la liste à puces ci-dessus.  

### Étape 2 : Configuration de la connexion OpenVPN vers le labo  
La configuration se fait simplement en chargeant le fichier de configuration dans le client. Ce fichier se trouve également dans la liste à puces ci-dessus.  

Le client demandera des credentials au moment de la connexion :  
`Login` : votre matricule EPHEC  
`Pwd`   : récupérez le auprès de votre professeur.  

### Étape 3 : Tester votre accès VPN au labo  
Pour tester votre accès rendez-vous à l’adresse https://172.31.201.50/, et vérifier que vous avez accès à un écran de login Proxmox. Si c'est le cas, votre accés VPN est bien configuré!  

# 1. Prise en main de l'ESXi du groupe  
## Accès à l'ESXi  

Avec votre navigateur web, vous devez vous connecter à [l'hyperviseur du laboratoire](https://hyp-01.lssystem.be) grâce à vos identifiant labo fournis par les profs.  

Vous arrivez sur un hyperviseur Proxmox. Il vous faudra trouver dans l’interface une VM ESXi dont l’identifiant est 4[GG]1, avec [GG] l’identifiant de votre groupe. Ce dernier est disponible sur le tableur “nommage et adressage” disponible au format PDF sur Moodle.  
Connectez vous sur votre VM avec la console et changez la configuration IP.  

<details>
<summary> • "F2" pour configurer le système et connectez vous avec `login`: root et `pwd`: Test1234! (credentials à changer au plus vite!)</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/c783792b-ffc1-4f2e-8407-cb473041356a)  

</details>  

* Sélectionnez "Configure management network" (flèches directionnelles pour naviguer et entrée pour sélectionner)  

* Sélectionnez "IPv4 configuration"  

<details>
<summary> • Entrez l'IP "ESX1 mgmt IP" de votre groupe avec un masque /24 et la gateway .254</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/b6f4c872-5bde-489b-b90a-c9154bc0f285)  

</details> 

Une fois cela réalisé, activez votre VPN et entrez l'adresse "ESX1 mgmt IP" de votre machine dans un navigateur.  
<details>
<summary> Vous arrivez sur la page de connection ESXI Host client. Connectez vous avec les mêmes credentials que ci-dessus.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/8f967cb9-5113-4cb4-8c71-eb460068920c)  

</details> 

## Configuration réseau de l’ESXi  

