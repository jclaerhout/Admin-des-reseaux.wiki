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

<details>  

### Création de votre VM local 
<ins>Sur VMware :</ins>  
* File -> New Virtual Machine  
* Custom => **next**  
* Option : `Hardware` ESXI 7.0  => **next**  
* Option : `installer disc image file (iso)` sélectionner le chemin de votre iso ESXI 7.0 => **next**  
* Choisissez un nom pour votre machine ainsi que sa destination sur votre machine => **next**  
* 2 coeurs => **next**  
* 4 GB => **next**  
> Acceptez toutes les options jusqu'à 'Specify Disk Capacity'  
* Choisissez 142 GB et laissez les autres options comme elles sont => **next**  
> Tout acceptez jusqu'au bouton **finish** et terminer l'installation

La machine va se lancer automatiquement et il va donc falloir installer ESXI.  
Il vous reste plus que quelques petites étapes a réaliser avant d'en finir avec cette installation : 
* Accepter la license `EULA`  
* Choisir un disque pour l'installation.
    * Choisissez évidemment le disque de 142 GB qui vous avez créer précédemment.  
* Sélectionnez la disposition de clavier qui correspond à votre machine.  
* Choisissez un mot de passe pour l'utilisateur racine.  
* Valider la configuration en appuyant sur la touche `F11`. 
* Redémarrer la VM avec l'option  `Remove the installation media before rebooting`.  

Si tout s'est bien déroulé, après le reboot de la machine, vous devrez vous retrouver sur la page ci-dessous : 
 
![image](https://github.com/jclaerhout/Admin-des-reseaux/assets/115146900/04f638e2-f6dd-4638-80c9-2e5232141a3a)

Ce qui est souligné en rouge est l'adresse IPv4 à rentrer dans votre navigateur pour accéder à `ESXI Host Client`.  
Faite le et passez au point suivant.

### Ajout d'un 'Hard Disk' pour stocker les VM.  

Se rendre dans les réglages de votre VM :  
* Dans le bandeau de VMware selectionner **VM** et ensuite **settings**

<ins>Rendez-vous maintenant sur un navigateur web :</ins>  
Allez à l'adresse IPv4 fournit par votre machine virtuelle pour pouvoir accéder à `ESXI Host Client`. Pour vous y connecter, vous allez devoir renseigner votre nom d'utilisateur (root) et votre mot de passe définit plus tôt.  

</details>

## 2.  Installer sur cet hyperviseur deux VMs centos 7 (ou autre). Installez les packages appropriés pour que : 
* La première puisse servir de client  
* La seconde puisse servir de serveur web  

<details>

<ins>Sur `ESXI Host Client`</ins>
Installer deux VM CentOS7

</details>  

## 3. Configurez le vswitch de votre hyperviseur afin d’avoir deux ports groups (VLANs)  



## 4. Créez une troisième machine virtuelle qui servira de routeur entre ces deux ports groups  



## 5. Déplacez votre client dans un des port group  
<details>
<summary>Choisir le "port group 1" dans le paramètre "Adaptateur réseau 1" de la machine client</summary><br>
    **insérer image**
</details>



## 6. Déplacez votre serveur web dans l’autre port group  



## 7. Assurez vous que vous pouvez afficher la page web du serveur depuis le client  



## 8. Documentez votre infrastructure (cf. ci-dessous)  


