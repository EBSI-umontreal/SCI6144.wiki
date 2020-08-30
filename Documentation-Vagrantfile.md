# Configuration

Documentation pour le contenu des fichiers `Vagrantfile`.

## Objectifs

Pour faciliter la prise en main des logiciels nous uniformisons le maximum de paramètres de configuration.

## Réseau

La redirection de port est configurée pour utiliser l'adresse IP `127.0.0.1`.

Si un seul port est nécessaire, il serait opportun de rediriger vers le port 80.

Exemple : `config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1", id: "apache2"`

## Mémoire vive

Pour s'assurer d'avoir assez de mémoire vive, nous accordons 4 Go de RAM à la VM : `vb.memory = "4096"`