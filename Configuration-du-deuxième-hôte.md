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

o Créez un vSwitch VMs ayant comme uplink vmnic3  
o Créez un vSwitch SAN ayant comme uplink vmnic2  
o Créez un vSwitch vMotion ayant comme uplink vmnic1  
o Supprimez le Port Group VM Network  
o Creéz un port group VMs sur le vSwitch VMs en lui attribuant le VLAN ID ad-hoc  
o Creéz un port group SAN sur le vSwitch SAN  
o Creéz un port group vMotion sur le vSwitch vMotion  
o Creéz un VMKernel dans le port group SAN avec l’IP ad-hoc  
o Créez un adaptateur de stockage iSCSI  
&nbsp;&nbsp;&nbsp;&nbsp;▪ Activez l’authentification CHAP  
&nbsp;&nbsp;&nbsp;&nbsp;▪ Liez le VMKernel attaché au port group SAN  
&nbsp;&nbsp;&nbsp;&nbsp;▪ Introduisez l’IP ad-hoc dan le champ ‘dynamic discovery’  

## Connectez vous sur la console vCenter avec vos identifiants labo  

> Celle-ci est joignable sur le FQDN vcenter.ephec-ti.labo. Si la résolution DNS ne fonctionne pas, créez une entrée statique 172.31.91.100 dans votre fichier host.

## Créez un cluster dans le Datacenter ‘Labo’ et ajoutez-y vos ESX  

## Activez le vMotion sur le vmKernel ‘Management Network’  

## Validez que vous pouvez migrer vos VM d’un hote à l’autre  
