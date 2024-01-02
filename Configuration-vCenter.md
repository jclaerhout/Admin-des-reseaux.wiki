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

## Activez le vMotion sur le vmKernel ‘Management Network’  

## Validez que vous pouvez migrer vos VM d’un hote à l’autre  
