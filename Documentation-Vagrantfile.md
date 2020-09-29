# Configuration

Documentation pour le contenu des fichiers `Vagrantfile`.

## Objectifs

Pour faciliter la prise en main des logiciels nous uniformisons le maximum de paramètres de configuration.

## Chois du système d'exploitation

Les VM utilisent toutes la « box » ubuntu-20.04 de Bento.

`config.vm.box = "bento/ubuntu-20.04"` 

## Nommage des VM

Nommer les VM selon la convention suivante `SIGLE-Nom du logiciel` avec le paramètre suivant :

`config.vm.provider "virtualbox" do |v|
   v.name = "SIGLE-Nom du logiciel"
 end`

Exemple pour le logiciel Odoo : 

`config.vm.provider "virtualbox" do |v|
   v.name = "SCI6144-Odoo"
 end`

## Partage de fichiers

Il faut désactiver le partage de fichiers par défaut de Vagrant.

`config.vm.synced_folder ".", "/vagrant", disabled: true`

Dans certains cas, il est utile de copier des fichiers de l'hôte vers la VM au moment de la création de celle-ci.

`config.vm.provision "file", source: "C:/vm/vtiger/sources/", destination: "/tmp/"`

**Attention : ce répertoire et les fichiers qu'il contient ne seront pas synchronisé lors des démarrage subséquent.**

## Réseau

La redirection de port est configurée pour utiliser l'adresse IP `127.0.0.1`.

Si un seul port est nécessaire, il serait opportun de rediriger vers le port 80.

Exemple : `config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1", id: "apache2"`

## Mémoire vive

Pour s'assurer d'avoir assez de mémoire vive, nous accordons 4 Go de RAM à la VM : `vb.memory = "4096"`