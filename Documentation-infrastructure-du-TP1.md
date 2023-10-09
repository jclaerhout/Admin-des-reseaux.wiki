> ### Délivrable attendu  

> A la fin de ce laboratoire, il est attendu que vous produisiez une documentation complète et précise de l’infrastructure déployée dans ce TP et des procédures nécessaires pour la déployer.  
> Cette documentation devra permettre à un potentiel futur collègue arrivant dans votre équipe de reproduire ces procédures sans autre ressource que votre document.  
> Vous devrez soumettre ce travail sur le devoir Moodle ad-hoc avant le prochain TP.  
> Documentez votre infrastructure ainsi que les étapes nécessaires pour la déployer.  
> Le document fourni doit permettre à un informaticien débutant de recréer la même infrastructure que vous sans autre ressource que votre document.  

# Ressources  
● [Une ISO d’installation de vmware ESXi 7](https://www.vmware.com/be/products/esxi-and-esx.html)  
● [l’ISO d’installation de centos](http://mirror.centos.org/centos/7/os/x86_64/) (iso netinstall)  

## 1. Installer un hyperviseur VMware ESXi dans une VM sur votre machine locale  

### Création de votre VM local 
<ins>Sur VMware :</ins>  
* File -> New Virtual Machine  
* Custom => **next**  
* Option : `Hardware` ESXI 7.0  => **next**  
* Option : `installer disc image file (iso)` sélectionner le chemin de votre iso ESXI 7.0 => **next**<details><summary>Screenshot</summary>![Screenshot_20](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/3f9e9bac-2f8f-4978-831c-65f721c9e213)</details>
* Choisissez un nom pour votre machine ainsi que sa destination sur votre machine => **next**  
* 2 coeurs => **next**  
* 4 GB => **next**  
> Acceptez toutes les options jusqu'à 'Specify Disk Capacity'  
* Choisissez 142 GB et laissez les autres options comme elles sont => **next**  
> Tout acceptez jusqu'au bouton **finish** et terminer l'installation.<details><summary>Screenshot de la config finale</summary>![Screenshot_24](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/19085420-d42e-4d89-96a1-905dea05dd0e)</details>

La machine va se lancer automatiquement et il va donc falloir installer ESXI.  
Il ne vous reste plus que quelques petites étapes à réaliser avant d'en finir avec cette installation : 
* Accepter la licence `EULA`  
* Choisir un disque pour l'installation.
    * Choisissez évidemment le disque de 142 GB que vous aviez créé précédemment.  
* Sélectionnez la disposition de clavier qui correspond à votre machine.  
* Choisissez un mot de passe pour l'utilisateur racine.  
* Valider la configuration en appuyant sur la touche `F11`. 
* Redémarrer la VM avec l'option  `Remove the installation media before rebooting`.  

Si tout s'est bien déroulé, après le redémarrage de la machine, vous devriez vous retrouver sur la page ci-dessous : 
 
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/04f638e2-f6dd-4638-80c9-2e5232141a3a)

Ce qui est souligné en rouge est l'adresse IPv4 à rentrer dans votre navigateur pour accéder à `ESXI Host Client`.  
Faites-le et passez au point suivant.  

## 2.  Installer sur l'hyperviseur du point 1 deux VMs centos 7 (ou autre).  
Il va falloir y installer les packages appropriés pour que : 
* La première puisse servir de client  
* La seconde puisse servir de serveur web  

<details>

### Connexion à ESXI Host Client
Une fois l'adresse IP entrée, il est possible que votre navigateur vous avertisse que le site n'est pas protéger. Mais pas d'inquiétude vous pouvez simplement continuer la procédure.  

Vous vous retrouver maintenant sur une page de connexion.  

* **Nom d'utilisateur** : root  
* **mot de passe** : votre mot de passe  

Une fois connecté, vous voila sur l'interface ESXI Host Client!<details><summary>Screenshot</summary>![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/0a60ffb2-fb99-40be-997b-f94b6795751e)</details>  

Maintenant, cliquez sur "stockage" ensuite sur "explorateur de banque de données"<details><summary>Screenshot</summary>![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/b56cfce8-67d6-464e-8852-2a94b0fc6aab)</details>

Cliquez ensuite sur "créer un répertoire". Appelez le repertoire "CentOS7" pour le reconnaitre par après.  
Sélectionnez votre répertoire et cliquez maintenant sur "télécharger". Maintenant, sélectionnez votre ISO de centOS7 qui se trouve sur votre machine locale.  
Après ces manipulations, votre explorateur de banque de données devrait ressembler au screenchot ci-dessous : <details><summary>Screenshot</summary>![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/21a52ad6-6231-46f9-8962-50dd0e21c5cb)</details>  

> Avant de pouvoir créer les VM, il va falloir ajouter un disque pour pouvoir les stocker.  
Pour cela rendez-vous sur VMware.  

En étant sur votre VM ESXI, cliquez dans le bandeau d'option de VMware sur "VM" et ensuite sur "settings"
<details><summary>Screenshot</summary>

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/a835323e-afe0-46a1-8f71-d24ddfb5b382)
</details>  

Cliquez sur "Add" ensuite sur "Hard Disk".  
Cliquez ensuite sur "next" jusqu'à l'option "Specify disk capacity". Vous pouvez donner 50 GB au disque.  
Acceptez le reste jusqu'au bouton finish. Cela créera le disque.  
Pour finir d'installer le disque, il faut redémarrer la VM.  

> Il est maintenant temps de créer les VM!  
> On va utiliser des images pour ce point cela simplifiera les choses.

<details>
<summary>Création des VM</summary>  

* Revenez sur l'onglet "Machines virtuelles" et cliquez sur "Créer/enregistre une machine virtuelle"

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/4965dee4-8df0-4f7d-b04f-09cb8d1cc498)

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/26fbd147-e5d1-4181-bc45-62a825c935c6)

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/d9f078a2-acfa-4c63-90e5-b365cdb6466f)

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/554871b2-bfe9-405b-9348-0a1121f05d30)

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/a5d9de1d-b4e4-4fbd-a106-aaa8e7ae4df6)

![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/82ac0d66-574f-42a2-b872-416f6146fa75)

Cliquez sur terminer et votre VM se créera!

</details>  
Il faut évidemment reproduire cette étape deux fois. Une fois pour la VM client et une fois pour la VM server.
Maintenant il ne reste plus qu'a mettre les VM sous tension lancer l'installation de CentOS7.

</details>  

## 3. Configurez le vswitch de votre hyperviseur afin d’avoir deux ports groups (VLANs)  

<details>
<summary>Ajouter 2 adaptateurs réseaux <b>port group 1</b> et <b>port group 2</b></summary>
    
   <img src="https://github.com/jclaerhout/Admin-des-reseaux/assets/93404848/2a863050-be8e-4cde-b42f-ddd3ff9f09fb" width="10000">

</details>

## 4. Créez une troisième machine virtuelle qui servira de routeur entre ces deux ports groups  

Créer la machine virtuelle (voir point 1 du wiki).

Sur le Router:

* Editer "/etc/sysctl.conf"
ajouter la ligne si elle nexiste pas ou mettre la valeur à <b>1</b>.

```
net.ipv4.ip_forward = 1
``` 
* executer le fichier avec la commande:
```
sysctl -p /etc/sysctl.conf
```
* redémarer le service:
```
service network restart
```


## 5. Déplacez votre client dans un des port group  
<details>
<summary>Assigner le port group 1</summary>
 Dans les <b>paramètres</b> de la machine client:

* <details>
    <summary><i>"Adaptateur réseau 1" &rarr; "Port group 1"</i></summary><br>
    
    <img src="https://github.com/jclaerhout/Admin-des-reseaux/assets/93404848/41abeb13-812a-4990-bc24-4c85ad79b939" width="600">
  
     <img src="https://github.com/jclaerhout/Admin-des-reseaux/assets/93404848/2854f77f-4379-454d-88c8-1d71f306dcbc" width="600">

</details>
</details>



<Details>
    <summary>Paramétrer "nmtui" du client</summary>
Dans la <b>console</b> de la machine client:  

* Ecrire "nmtui"
   
* <details>
     <summary>Dans le pop up: <i>"modifier une connection" &rarr;"ens192"&rarr; "Modifier..."</i></summary><br>

     ![Enregistrement 2023-10-09 123832_1](https://github.com/jclaerhout/Admin-des-reseaux/assets/93404848/58798add-80d5-4e1c-b152-16e7018293f1)

   </details>
    
* Sous <i>"CONFIGURATION IPv4":</i>

     * <details>
         <summary>changer l'IPv4, la passerelle et le serveur dns</i></summary><br>
        
         <img src="https://github.com/jclaerhout/Admin-des-reseaux/assets/93404848/a786b876-dc89-4a6c-aa92-29c7bc3bb41f" width="600">

       </details>
</Details>


    
## 6. Déplacez votre serveur web dans l’autre port group  
<details>
<summary>Assigner le port group 2</summary>
 
* <details>
    <summary><i>"Adaptateur réseau 1" &rarr; "Port group <b>2</b>"</i></summary><br>

    Attention, choisir le 2 est important.
    
    <img src="https://github.com/jclaerhout/Admin-des-reseaux/assets/93404848/f037754b-a094-45d1-ab67-c06aad96d5b1" width="600">

    <img src="https://github.com/jclaerhout/Admin-des-reseaux/assets/93404848/c34f85ce-68db-43c3-9b0f-b9a98a9dc22c" width="600">

</details>
</details>


## 7. Assurez vous que vous pouvez afficher la page web du serveur depuis le client  



## 8. Documentez votre infrastructure (cf. ci-dessous)  


