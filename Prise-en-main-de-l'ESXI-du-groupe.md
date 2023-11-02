> Rédigé par Julien Claerhout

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