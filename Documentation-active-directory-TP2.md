# Configuration de l’accès au laboratoire  

Dans le cadre des travaux pratiques du cours d'Administration des réseaux, on travail sur un datacenter TI. Ce datacenter est composé d’un ensemble de serveurs sur lesquels tournent des hyperviseurs.  
Cela va permettre la création de machines et de réseaux virtuels de manière souple, sur les serveurs physiques.
L’accès au datacenter est bien évidemment protégé, et pour y accéder, il faut passer par un VPN OpenVPN.  

Pour cela, vous aurez besoin :  

* D’un [client OpenVPN](https://openvpn.net/client/)  
* D’un [fichier de configuration OpenVPN](https://ephec-my.sharepoint.com/:f:/g/personal/he202145_students_ephec_be/ErQnemklCXFPj9Ri3tga1jgBKRe8--oIxmbPMICWI2MrLA?e=TrSg3e)  
* De credentials vous donnant accès à l’OpenVPN et aux hyperviseurs (fournis par les profs).  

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
<summary> • "F2" pour configurer le système et connectez vous avec `login`: root et `pwd`: Test1234! (credentials à changer au plus vite!).</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/c783792b-ffc1-4f2e-8407-cb473041356a)  

</details>  

* Sélectionnez "Configure management network" (flèches directionnelles pour naviguer et entrée pour sélectionner)  

* Sélectionnez "IPv4 configuration"  

<details>
<summary> • Entrez l'IP "ESX1 mgmt IP" de votre groupe avec un masque /24 et la gateway .254.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/b6f4c872-5bde-489b-b90a-c9154bc0f285)  

</details> 

Une fois cela réalisé, activez votre VPN et entrez l'adresse "ESX1 mgmt IP" de votre machine dans un navigateur.  
<details>
<summary>Vous arrivez sur la page de connection ESXI Host client. Connectez vous avec les mêmes credentials que ci-dessus.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/8f967cb9-5113-4cb4-8c71-eb460068920c)  

</details> 

## Configuration réseau de l’ESXi  

Pour que votre machine virtuelle possèdent le bon VLAN ID, il faut que vous configuriez correctement le Port Group correspondant dans votre ESXi :

<details>
<summary> Dans la configuration réseau de l’ESXi, cherchez le Port Group VMs. Son ID est pardéfaut 250. Remplacez cet ID par l’ID de VLAN qui vous a été attribué.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/7ee68e7e-83be-42d4-be4f-e24087c73cdc)

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/7209bb2d-fb7d-4219-a301-f3dddb84e1e9)  

(Mettez évidemment votre VLAN ID et pas 214)
</details> 

<details>
<summary> Allez dans l’onglet “VMkernel NICs” et configurez le VMKernel attaché au PortGroupe SAN avec l’adresse IP de la colonne “ESX1 SAN IP”.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/ea00993a-30c4-4315-9f08-5ed4fb77bf58)  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/b964953f-f75d-4d42-a16a-e45497b96575)

(Encore une fois, mettez votre adresse)
</details>  

## Configuration du stockage distant  

Pour pouvoir créer des VMs, il faut un espace de stockage (datastore) pour stocker. On va utiliser un SAN distant.  
Votre ESXi y accèdera via le protocole iSCSI.

Pour configurer le datastore dédié à votre groupe :

<details>
<summary> Allez dans le menu “Stockage” de votre ESXi, et dans l’onglet “adaptateurs”. Vous y trouverez un adaptateur iSCSI. Cliquez sur "Configurer ISCSI".</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/25fc5291-52e8-4116-a20b-b5d6c8e99ddd)

</details> 

<details>
<summary> Changer l'option “CHAP authentication" pour utiliser CHAP. Votre `login` est l’ID de votre groupe et le `pwd` est superIscsiSecret.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/d6bae0f2-7e7f-483d-8ac3-852474007973)

</details>

<details>
<summary> Ajoutez un “dynamic discovery” pour qu’il pointe sur l’adresse IP correspondant au TrueNAS. Il s’agit de l’IP .1 du subnet de votre ESXi SAN IP. Dans mon cas, c'est "10.0.1.1".</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/670f2f85-48a9-4432-bd47-51e871ea1a93)

Si cette étape s'est bien déroulée, des cibles statiques devraient apparaître.  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/67a9442f-e891-4444-9e5b-c10e6208b3d6)

Et ceci apparaîtra dans l'onglet Stockage -> périphérique  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/5e0c4d93-7cb8-4a6a-852b-3487990358c2)

</details>

<details>
<summary> Créez ensuite un nouveau datastore (en plus du datastore ISO existant) sur l’espace de stockage du TrueNas.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/7cd0243c-bfa0-435d-9af3-31bc47f4437d)

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/1f0daaf6-29cd-434e-9f00-89c1b4493806)

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/95766a5e-2f08-4608-8354-8d689be058bf)

Ensuite acceptez les options par défaut.

</details>

Une fois toutes ces étapes réalisées, vous êtes normalement en mesure de passer à la suite du labo : la création de VMs.  

# 2. Installation d'un serveur Windows Server  

## Installer un serveur Windows sur une VM  

### Installation de la VM

<details>
<summary>Rendez-vous sur l'onglet "machines virtuelles" et cliquez sur "créer une machine virtuelle".</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/b36c7f54-3aab-4e66-8d2f-494b215b2043)

</details>

<details>
<summary>Sélectionnez "créer une machine virtuelle" et puis sur suivant.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/23c19f5e-7e65-4407-97ac-d7a4c048eff9)

</details>  

<details>
<summary>Choisissez un nom pour votre VM est paramétrez les autres options comme sur le screenshot de ce point.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/13b26b3a-b846-42cb-80e8-b95f430556ef)

</details>  

<details>
<summary>Sélectionnez la banque de données créé auparavant (ici datastore14).</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/1e0da064-7259-4761-9b22-39f18ed5f806)

</details>  

<details>
<summary>Entrez les configurations de la VM => 2 cœurs, 2048Mo de RAM , 50Go de ROM et choisissez dans "provisionnement du disque" l’option " A provisionnement dynamique".</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/2969a227-932e-496c-8beb-7daeb6e59229)

</details>

<details>
<summary>Dans "lecteur de CD/DVD 1" choisissez "Fichier ISO banque de données" puis "parcourir" pour indiquer l’emplacement de l’ISO (disponible dans le datastore ISO (fichier SERVER_EVAL_x64FRE_en-us.iso) + "SELECTIONNER".</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/b07ab72a-8dd9-48a1-a00b-863342874ceb)  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/a9b35f9a-247b-4e1c-afc7-cef8df47ed47)  

</details>  

Vous avez maintenant un recap de la configuration de la VM. Il reste plus qu'a cliquez sur terminer!

### Installation de Windows Server sur la VM  

<details>
<summary>Vous devriez maintenant voir apparaître votre VM "Windows_serveur" dans l'onglet "Machines virtuelles".</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/15f0cc29-09ee-4724-851b-f33f2d8613f0)

</details>  

<details>
<summary>Sélectionnez la VM et cliquez sur "Mettre sous tension".</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/f67fec5b-78cb-4c5c-b0b7-26fcb03a0e39)

</details>  

<details>
<summary>Patientez jusqu'à l'apparition du menu "Boot manager". Sélectionnez "EFI VMware Virtual SATA CDROM DRIVE" et appuyez sur n'importe quelle touche pour confirmer.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/4ff16483-adca-4759-87af-5cf74f8e1158)

</details>  

Ensuite entrez les paramètres de langues et de clavier qui vous convienne et cliquez sur "Install now".  

<details>
<summary>choisissez la version Standard de Windows Server avec l’option “Desktop Experience”.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/0ec0f117-f5ff-4345-878a-272a185d9830)  

Pour pouvoir bénéficier d’une interface graphique dans le cadre du labo.  

</details>  

<details>
<summary>Acceptez la licence et choisissez le type d'installation "custom". Installez l'OS sur le disque crée auparavant.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/32dbf498-1421-48d7-81d2-d0e8e4b73a23)  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/021ecf2b-2285-48df-827e-c9b817d45a24)

</details>  

***

### Installer les VMWare Tools  

Dans ESXI host client, rendez-vous sur votre VM. Cliquez sur "Actions" puis "SE invité" et pour finir "Installer VMware Tools".  
  
<details>
<summary>Dans l'explorateur de votre Windows server, un "DVD Drive (D:) Vmware" est apparu. Cliquez dessus et lancez "setup64.exe"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/cd5feab9-d1d2-4839-93b7-9180a2be54e6)

</details>  

Choisissez les options par défaut et redémarrer le serveur.  

<details>
<summary>Vérifiez que VMware tools est correctement installé en checkant sur l'ESXI Host Client</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/cd299335-0505-402f-9b7f-eb307474c702)

</details>  

### Changer le nom du server  

<details>
<summary>Rendez-vous sur le server manager et dans l'onglet Local server.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/5bad016d-75df-4457-b09a-c0b64b42192a)

</details>  

<details>
<summary>Cliquez sur le nom de la machine et ensuite sur "Change".</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/1ee835e9-3249-4524-bfdb-972091e98bf2)

</details>  

Donnez lui un nom, redémarrer la machine et vérifiez que les changement ont bien étaient appliqués.  

### Configurer le bon fuseau horaire  

<details>
<summary>Suivez les étapes sur les screenshot.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/9cbdd159-848b-4425-9a3a-876eb3436881)  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/57537ae9-48f1-4cc6-b111-837235df6657)

</details>  

Il est possible qu'après avoir mis le bon fuseau horaire, l'heure ne soit toujours pas correcte. Il faut alors la changer manuellement en cliquant sur "change date and time".  

### Configurer le serveur avec un adressage IP statique  

<details>
<summary>Cliquez sur le texte à droite de Ethernet()</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/71329c36-00d4-48ea-8e53-ea9526e2fcb6)

</details>  

Double cliquez sur Ethernet0 et ensuite sur propriétés.  

<details>
<summary>Double cliquez sur "Internet Protocol Version 4"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/a8648092-d92b-41ea-bb99-11423541d2a8)

</details>  

<details>
<summary>Entrez l'adresse IP de votre choix dans le subnet de votre VM.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/808b0bac-7fbc-4aec-9de9-c80121eae0ee)

</details>  
