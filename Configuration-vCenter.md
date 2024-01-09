> Rédigé le 31/12/2023

## Connectez vous sur la console vCenter avec vos identifiants labo  

> Celle-ci est joignable sur le FQDN vcenter.ephec-ti.labo.  
> Si la résolution DNS ne fonctionne pas, créez une entrée statique 172.31.91.100 dans votre fichier host.

<details>  
<summary>Création d'une entrée statique dans le fichier hosts.</summary>  

* Accédez au fichier "hosts" de votre machine. (Pour une machine windows redv dans ce repository "C:\Windows\System32\drivers\etc\")  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/c995fb49-0c07-4bb5-8534-e35d56105e48)  

* Modifiez le fichier "hosts".  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/db92c6fd-1bcf-4e8c-9296-d0c8b846df86)

</details>

Au moyen d'un navigateur web rendez-vous sur le [Vcenter](https://vcenter.ephec-ti.labo/)

<details>  
<summary>Si tout s'est bien déroulé vous atterrissez sur cette page</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/3a050f8c-afd6-4541-b348-6cf44b330c54)  

</details>

* Cliquez sur "Lancer vSphere client" et connectez vous avec vos identifiants labo. (Ceux utilisé pour se connecter au proxmox)

<details>  
<summary>Vous êtes maintenant sur le vSphere Client</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/33b5f2ce-904e-44a2-a4e5-026817167327)  

</details>

## Créez un cluster dans le Datacenter ‘Labo’ et ajoutez-y vos ESX  

<details>  
<summary>Cliquez sur l'icone "base de données" et cliquez sur "Labo"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/f8b53243-bf70-4558-830b-f8c5bd12c839)

</details>  

<details>  
<summary>Ensuite, cliquez sur "Actions" et puis sur "Nouveau cluster"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/aa3c426f-e205-46da-9aed-46567f055899)

</details>

<details>  
<summary>Donnez un nom au cluster et activer les options "vSphere DRS" et "vSphere HA"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/a12a0761-3a9d-4feb-9e2d-486acd0c8a67)

* Cliquez sur terminer et validé la configuration  

**HA (High Availability) :**  
Fonctionnalité activable sur un cluster. Cette fonctionnalité utilise de la technologie vMotion pour limiter l’impact de la panne ou de la mise en
maintenance d’un hôte en redémarrant ses machines virtuelles vers un autre hôte du cluster.

**DRS (Distributed Resource Scheduler) :**  
Fonctionnalité activable sur un cluster. Cette fonctionnalité utilise la technologie vMotion pour distribuer la charge sur les hôtes en
déplaçant proactivement les VMs des hôtes les plus chargés vers des hôtes moins sollicités.

_Notez que les performances de ces fonctionnalités (HA et DRS) sont hautement améliorées si tous les hôtes partagent le même espace de stockage. D'une part cela permet de récupérer les VM des hôtes en panne, d’autre part cela évite la nécessité d’un déplacement du stockage des VMs en cas de déplacement proactif._

</details>

<details>  
<summary>Votre cluster est maintenant créer dans le datacenter "Labo"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/14b8fa6a-d1ac-4147-a11a-f7077cd4e1f1)

</details>

<details>  
<summary>Il reste à ajouter des hôtes dans votre nouveau cluster</summary>  

* Dans votre cluster, rendez-vous sur l'onglet "démarrage rapide" et dans la section "Ajouter des hôtes", cliquez sur "Ajouter".  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/8d264896-dddd-4ad4-98d1-564b32b9f524)  

* Entrez les adresses ip, noms d'utilisateurs et mots de passe de vos hôtes.  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/96b70b00-2951-438c-bfc7-0251e67cd155)  

* Il vous sera peut être demander de vérifier manuellement les certificats sécurité.  
Si tel est le cas, cochez les cases des hôtes dont vous avez confiance.  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/9fc1a67f-8411-4712-a244-4b387a6c6d1f)

* Cliquez sur "suivant" et "terminer" pour en finir avec l'ajout des hôtes. 

* Vos hôtes apparaissent désormais dans votre cluster.  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/67d0c621-4e8a-493d-b1c3-a72122509511)  

</details>

## Activez le vMotion sur le VMKernel ‘Management Network’  

<details>  
<summary>Rendez-vous dans le menu "Configurer" de l'un de vos deux hôtes et cliquez sur "Adaptateurs VMKernel"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/22b24c16-2218-4f4f-8d04-f1d3cac41ee5)  

</details>

<details>  
<summary>Cliquez sur le menu hamburger de l'adaptateur vmk0(Management Network) et cliquez sur "Modifier"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/b362ee1a-d3d0-4d32-a1d1-c2f131179d05)

</details>

<details>  
<summary>Activez l'option "vMotion"</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/994b9c7b-590a-431f-b014-b8345e1b9fb6)  

vMotion est la technologie propriétaire de VMWare utilisée pour migrer une machine virtuelle d’un hôte à un autre dans le même datacenter virtuel. Elle permet de déplacer autant les ressources de calcul (CPU/RAM d’un hôte) que l’espace de stockage.
Une des grandes forces de cette technologie est qu’elle permet de déplacer des machines virtuelles pendant son fonctionnement sans interruption.
Les deux hôtes doivent cependant partager les mêmes configuration réseau (port group) et avoir la fonctionnalité vMotion activée sur au moins une de ses interfaces physique.

</details>

<details>  
<summary>Si l'option vMotion d'un hôte est grisée, effectuer ces étapes.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/c6c0bf55-9a63-43f0-843e-be693c6ac380)

* Rendez-vous sur l'ESXi Host Client de votre hôte, dans la section "Mise en réseau" --> "NIC VMKernel"

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/72c15fd6-7749-4b00-9b7b-96fb59d09f5c)

* Cliquez droit sur le VMKernel "vMotion" et supprimé le.

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/0a585097-c335-43a8-8904-37ea15b77fb3)

* **L'option vMotion ne devrait plus être grisée.**

</details>

_Faites la même chose pour votre second hôte._

## Validez qu'il est maintenant possible de migrer les VM d’un hôte à l’autre  

<details>  
<summary>Sélectionnez une de vos VM et cliquez sur "Actions" puis "Migrer"</summary>  

* L'on peut voir sur le screenshot ci dessous que la VM se trouve sur l'hôte 172.31.201.14

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/2662149b-7a67-4951-8de2-302c4f0fbe02)  

</details>

<details>  
<summary>Sélectionnez le type de migration</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/aabfedb9-e229-47ca-8232-01707d2bda0d)

</details>

<details>  
<summary>Sélectionnez l'hôte vers lequel migrer votre VM.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/49769075-2f69-45de-b9c3-7629ea1fbce3)

</details>

<details>  
<summary>---</summary>  



</details>