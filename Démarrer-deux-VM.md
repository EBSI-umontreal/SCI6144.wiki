# Instructions pour démarrer deux machines virtuelles en même temps

## Étapes
1. Démarrez VirtualBox.
2. Démarrez la première machine virtuelle en suivant les [instructions](https://github.com/EBSI-umontreal/SCI6144/wiki/D%C3%A9marrer-une-VM).
3. Sélectionnez la deuxième machine virtuelle que vous souhaitez démarrer, puis changer le port hôte de celle-ci : 
  * Ouvrez la configuration réseau avec la séquence de touches Ctrl-S ou en cliquant sur le bouton Configuration ;
  * Puis sélectionnez Réseau dans le menu de gauche ;
  * Cliquez sur Avancé, puis sur Redirection de ports, vous aurez la fenêtre suivante ;
![Modifier le port hôte](https://github.com/EBSI-umontreal/SCI6144/blob/main/images/modifier_port_hote.png)
  * Remplacer le « 80 » du port hôte par un autre, comme « 8080 ».
  * Cliquez sur « OK »
  * Cliquez de nouveau sur « OK ».
  * Démarrez la seconde ma chine virtuelle.

La seconde machine virtuelle sera accessible à l'URL "127.0.0.1:port hôte", exemple : 127.0.0.1:8080 .