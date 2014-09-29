Je ne sais pais si tout le monde connais git déjà donc voici quelques instructions utiles:

- Il faut pas faire un "fork" du projet, c'est pas nécessaire une fois que vous avez le droit de modifier le projet original

- Pour obtenir une copie du projet il faut avoir git installé (http://git-scm.com/book/en/Getting-Started-Installing-Git) dans votre système et configurer. Si une interface graphique vous intéressez, il faut installer github for windows: https://windows.github.com/

- Pour configurer il fault taper au git shell:
> git config --global user.name "YOUR NAME"
>
> git config --global user.email "YOUR EMAIL ADDRESS"

(utilisez les mêmes infos de votre compte github)

- Maintenant vous pouvez taper ça pour télécharger le projet:

> git clone https://github.com/Etiene/BMONS.git



- Donc vous pouvez modifier des fichier existants et ajouter des nouveaux fichiers comme vous voulez

- Pour enregistrer votre modifications il faut ajouter tous les fichiers que vous voulez enregistrer dans la modification avec le commande ``git add``. Puis taper ``git commit`` et enregistrer une message descriptive.

- Attention, ces modifications son gardés dans ton machine et pas encore envoyés au serveur github! 
Pour obtenir les dernières modifications que quelqu'un a mis sur git github il faut taper ça pour les rattraper:

> git pull

- Pour envoyer tes dernières commits il faut taper:

> git push