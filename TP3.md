- [x] Mettre à jour le système d’exploitation
> sudo apt update
> Sudo apt upgrade -y
- [ ] Modifier le port d’écoute SSH par défaut. Cela vous amènera à modifier la configuration du serveur SSH : vous verrez que cela est similaire à ce que vous avez fait au premier semestre dans les TPs Admin I.
> Choisis de ne pas le faire
- [x] Créer un utilisateur avec des droits restreints : vous travaillerez au quotidien de préférence à partir de cet utilisateur (principe du moindre privilège). Notes :
> - [x] Ajoutez ce nouvel utilisateur au groupe “docker” pour vous faciliter la vie par la suite.
> - [x] Vérifiez bien que ce nouvel utilisateur peut se connecter en SSH avant d’effectuer l’étape suivante!
> - [ ] Désactiver l’accès SSH de l’utilisateur root
> > sudo nano /etc/ssh/sshd_config
> > PermitRootLogin no
> > sudo systemctl restart sshd
> - [x] Configurer le pare-feu : dans un premier temps, contentez-vous de laisser passer le traffic vers votre port SSH et vers les ports DNS. Nous rajouterons d’autres ports par après. Note : Le tutoriel OVH propose d’utiliser iptables, mais n’hésitez pas à lui préférez ufw, qui est nettement plus facile d’utilisation.
- [x] Utilisez nmap pour vérifier que votre pare-feu fonctionne et qu’il n’y a pas de ports non nécessaires encore accessibles.
netstat peut également vous être utile pour identifier des services qui tournent de manière superflues : une fois identifiés, si vous êtes sûr qu’ils sont inutiles, vous pouvez les éteindre.
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH. Vous rajouterez ultérieurement d’autres services au fur et à mesure de leur mise en place.  
Les deux dernières étapes listées dans le tutoriel ne seront pas réalisables car vous n’avez pas accès à l’interface de gestion OVH. Elles ne sont donc pas reprises ici.

2. Mise en place de l’authentification SSH par clé
En plus des contre-mesures proposées dans le tutoriel ci-dessus, nous vous demandons également de mettre en place l’authentification par clé pour SSH, et de désactiver l’authentification par mot de passe, afin de renforcer la sécurité. L’utilisation de clés SSH est fréquente dans le cadre de l’administration de serveurs, c’est donc une technique qu’il est important de maîtriser.

A nouveau, nous nous baserons sur la documentation OVH, en suivant leur tutoriel [Créer et utiliser des clés SSH](https://help.ovhcloud.com/csm/fr-dedicated-servers-creating-ssh-keys?id=kb_article_view&sysparm_article=KB0043385#ajouter-des-cles-ssh-a-votre-serveur). Vous pouvez vous arrêter avant l’étape impliquant la gestion de clés dans l’espace client, puisque vous n’avez pas accès à ce dernier.

3. Prise en main du VPS
Une fois l’accès à votre VPS sécurisé, vous pouvez commencer à l’utiliser.

Docker est normalement pré-installé sur le VPS : vérifiez-le par exemple en testant l’exemple “Hello World” du TP1.
Ensuite, essayez de déployer un site web statique dans un container Docker, et faites en sorte de que ce site web soit joignable publiquement, en utilisant l’adresse IP de votre VPS.