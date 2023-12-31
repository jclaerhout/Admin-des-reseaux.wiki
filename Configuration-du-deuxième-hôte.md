> Rédigé le 30/12/2023  

# Configuration du deuxième hôte  

Dans Proxmox, vous devriez trouver un deuxième hote esx.  
Celui-ci aura l’identifiant 4[GG]2 où GG est votre numéro de groupe.  
Par exemple si vous etes le groupe 21 votre esx sera l’esx 4212.

_Cette page contient la configuration de cet ESX_

***

## Avec la console proxmox  

<details>  
<summary>Connecter vous à la machine.</summary>  

* Pressez F2 et entrez vos credentials pour vous connecter.  

`Login` : **root**  
`Pwd` : **Test1234!**  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/93cc9574-17d9-42e3-940f-78e90ee69972)

</details>

<details>  
<summary>Changer le mot de passe.</summary>  

* Grace à l'option 'Configure password'.  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/d4fd7e43-749a-4dd2-bab7-8a9542cd8488)  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/c3a65e2f-58a6-46bf-b86c-a59af6fe6372)  

</details>  

<details>  
<summary>Changer l'adresse IP de l'ESX.</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/04737fdf-cace-457f-84c5-b696ff6899d8)  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/9e2bc9f4-6fd6-4213-9fca-b8c2e1152dbf)  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/b242fcaa-755f-44c7-9836-49b6929fc915)  

</details>

<details>  
<summary>Changez le nom d’hôte de l'ESX pour lui donner le nom de la VM.</summary>  

* Pour cela allez dans "Configure Management Network" -> "DNS Configuration"  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/48405ce5-ec6b-44a1-9139-75cefcc29b2f)  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/08968aa5-7551-4a03-8484-74a500db591f)  

</details>  

## Connectez vous sur le GUI de votre ESX et effectuez les configurations suivantes.  

<details>  
<summary>Créez un vSwitch VMs ayant comme uplink vmnic3.</summary>  

* Sur votre ESXi Host client, sélectionnez "Mise en réseau" et "Ajouter un commutateur virtuel standard".  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/f43e6126-ca70-46d0-a6ce-e9eb42200de3)  
* Nommez le vSwitch "VMs" et mettez l'uplink en "vmnic3".  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/4559083d-8207-4165-8c4d-fc20981061b1)  
* Si tout s'est bien passé, votre vSwitch apparait comme ceci : 
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/8d73b9a4-b590-454d-9c1d-c07fa7cdf21b)

</details>

<details>  
<summary>Créez un vSwitch SAN ayant comme uplink vmnic2.</summary>  

* Même étapes que le point précédent mais en nommant le vSwitch "SAN" et mettez l'uplink à "vmnic2".  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/d2873844-57e4-4072-9a59-c5c2501fb4d9)  

</details>  

<details>  
<summary>Créez un vSwitch vMotion ayant comme uplink vmnic1.</summary>  

* Même étapes que les deux points précédents mais en nommant le vSwitch "vMotion" et mettez l'uplink à "vmnic1".  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/9fe531ab-23ae-4131-98e8-0eb2166fb724)  

</details>

<details>  
<summary>Supprimez le Port Group VM Network.</summary>  

* Rendez-vous dans l'onglet "Groupes de ports" de la page "Mise en réseau"  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/6f124201-64f0-4e67-bc12-44c1f47bef79)  

* Cliquez droit sur le port group "VM Network" et cliquez sur supprimer.  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/9ad0662e-96a4-49cf-a18a-31c291bd848b)  

</details>

<details>  
<summary>Creéz un port group VMs sur le vSwitch VMs en lui attribuant le VLAN ID ad-hoc. (Pour nous "214")</summary>  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/d3714730-8cf4-498a-9701-05fc7a0b6ce0)  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/1addbb09-2c69-4a6b-af04-f1670c27651b)  

* Si tout s'est bien passé votre Port Group apparait comme ceci : 
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/51ddb1e3-1a37-48f5-8bac-75db4de13df9)

</details>

<details>  
<summary>Creéz un port group SAN sur le vSwitch SAN</summary>  

* Même étapes que pour le point précédent mais en nommant le Port Group "SAN" et en choisissant le vSwitch "SAN".  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/9fca133d-c4ea-4a53-bf37-b0ad5139f922)  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/0b11c907-c40d-4c72-9a13-bf2c9d808e7f)  

</details>

<details>  
<summary>Creéz un port group vMotion sur le vSwitch vMotion</summary>  

* Même étapes que pour le point précédent mais en nommant le Port Group "vMotion" et en choisissant le vSwitch "vMotion".  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/e931750f-7978-4282-9175-e18ffd5416e4)  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/ab8aa5a5-b8c2-4ca3-8822-6185f5197484)  

</details>

<details>  
<summary>Creéz un VMKernel dans le port group SAN avec l’IP ad-hoc. (Pour nous : 10.0.1.114)</summary>  

* Rendez-vous dans le menu "NIC VMKernel" de la page "Mise en réseau" et cliquez sur "Ajouter un NIC VMKernel"  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/47af4635-b473-475f-9fe3-8fae51e44115)  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/22c01bbf-1476-4a87-a669-6fdd15d96b9f)

</details>

<details>  
<summary>Créez un adaptateur de stockage iSCSI.</summary>  

* Rendez-vous dans l'onglet "Adapteurs" de la page "Stockage" et cliquez sur "ISCSI logiciel"  
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/e237eabf-4367-45d2-9c01-79908eb96578)  

&nbsp;&nbsp;&nbsp;&nbsp;▪ Activez l’authentification CHAP  
&nbsp;&nbsp;&nbsp;&nbsp;▪ Liez le VMKernel attaché au port group SAN  
&nbsp;&nbsp;&nbsp;&nbsp;▪ Introduisez l’IP ad-hoc(10.0.1.1) dan le champ ‘dynamic discovery’  

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/56b23bd4-8bd7-454f-bbab-605a089d5514)  

</details>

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

## Activez le vMotion sur le vmKernel ‘Management Network’  

## Validez que vous pouvez migrer vos VM d’un hote à l’autre  
