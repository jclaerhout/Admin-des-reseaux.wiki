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