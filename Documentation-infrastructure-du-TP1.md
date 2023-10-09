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

Laisser l'installation se faire en fournissant un mot de passe pour l'utilisateur racine.  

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



## 6. Déplacez votre serveur web dans l’autre port group  



## 7. Assurez vous que vous pouvez afficher la page web du serveur depuis le client  



## 8. Documentez votre infrastructure (cf. ci-dessous)  


