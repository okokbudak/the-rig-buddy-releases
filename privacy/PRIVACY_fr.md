# The Rig Buddy – Politique de confidentialité

Version 1.0 · en vigueur depuis le 18 décembre 2026 · [English](../PRIVACY.md) · [Türkçe](PRIVACY_tr.md)

The Rig Buddy est développé par Orhan Kökbudak (« nous »). Cette politique explique ce que l'application The Rig Buddy pour Windows et l'application mobile font des données. Le texte turc est l'original ; celui-ci et les autres sont des traductions.

## En bref

- Il n'y a ni comptes, ni mesure d'audience, ni publicité, ni pistage.
- **Nous ne recevons aucune donnée personnelle des applications.** Rien sur vous, votre ordinateur ou vos jeux ne nous est envoyé.
- Vos données restent sur votre propre ordinateur et sur les appareils mobiles que vous appairez avec lui sur votre propre réseau.
- L'application Windows ne se connecte à internet que pour deux choses : ses mises à jour (depuis GitHub) et, pendant que vous écoutez une radio internet dans le jeu, le titre de la chanson de cette station.

## Ce qui reste sur votre ordinateur

L'application Windows conserve sur votre PC, dans `%APPDATA%\The Rig Buddy` :

- **Réglages :** les dossiers des jeux, le dossier des cartes, la langue, le thème, le démarrage avec Windows, les boutons du volant que vous avez choisis.
- **Appareils appairés :** un identifiant aléatoire pour chaque appareil mobile appairé, et la date de son appairage et de sa dernière connexion. Ni nom d'appareil, ni numéro de téléphone, ni identifiant matériel.
- **Acceptation de la licence :** la version du contrat de licence que vous avez acceptée et sa date.
- **Journal :** ce que l'application a fait, avec les erreurs ; il contient l'adresse sur le réseau local (comme 192.168.1.20) d'un appareil qui a demandé l'appairage.
- **Cartes et caches** créés à partir de votre jeu installé.

Pour afficher vos données sur la tablette, l'application **lit** les fichiers du jeu et vos sauvegardes (nom du profil, entreprise, argent, camion, remorques, missions, etc.). Elle ne les modifie jamais et ne les envoie nulle part, sauf aux appareils que vous avez appairés.

## Ce qui reste sur votre appareil mobile

L'application mobile conserve l'adresse du PC, son identifiant d'appareil aléatoire, ses réglages (langue, thème, unités, préférence d'itinéraire, ordre du menu), la version de la licence que vous avez acceptée et sa date, ainsi que les cartes téléchargées depuis votre PC. L'application elle-même ne se connecte pas à internet : ses cartes et données viennent de votre PC. Elle ne demande que les autorisations réseau nécessaires pour joindre votre PC sur le réseau local.

## Votre réseau local

Tant qu'elle fonctionne, l'application Windows répond sur votre réseau local : sur les ports TCP 62840 et 62843 et sur le port UDP 62846, où elle donne le nom du PC à une application mobile qui le cherche. Un nouvel appareil mobile ne peut l'utiliser qu'après que vous l'avez autorisé dans l'application Windows. Les données entre votre PC et vos appareils appairés circulent **uniquement sur votre réseau local et ne sont pas chiffrées** ; utilisez donc The Rig Buddy uniquement sur des réseaux de confiance, comme votre réseau domestique, et ne redirigez pas ces ports vers internet. Vous pouvez supprimer tous les appairages dans l'application Windows à tout moment.

## Ce qui part sur internet, et qui le voit

- **Mises à jour.** L'application Windows vérifie sur GitHub s'il existe une nouvelle version et la télécharge depuis GitHub. GitHub, Inc. voit votre adresse IP et des données techniques de la requête (comme le user agent de l'application), selon la [Déclaration de confidentialité de GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Il en va de même lorsque vous ouvrez la page de téléchargement.
- **Titres des chansons à la radio.** Lorsque vous écoutez une radio internet dans le jeu, l'application Windows se connecte au flux de cette station pour lire la chanson en cours. La station (que vous avez choisie dans le jeu) voit votre adresse IP, selon sa propre politique.

Nous ne voyons ni ne recevons rien de tout cela.

## Base juridique et vos droits

Comme nous ne recevons aucune donnée personnelle des applications, nous ne traitons pas vos données personnelles en tant que responsable du traitement au sens de la loi turque n° 6698 sur la protection des données personnelles (KVKK) ou du Règlement général sur la protection des données (RGPD) lorsque vous les utilisez ; les données ci-dessus sont traitées sur vos propres appareils, sous votre contrôle. GitHub et les stations de radio traitent les données qu'ils voient en tant que responsables indépendants.

Si vous nous contactez (par exemple par une issue sur la page de téléchargement), nous voyons ce que vous y écrivez et votre compte GitHub, et nous ne l'utilisons que pour vous répondre. Ne publiez pas de données personnelles dans une issue publique. Vous pouvez nous demander ce que nous détenons sur vous, en demander la rectification ou l'effacement et déposer une réclamation auprès de votre autorité de protection des données.

## Supprimer vos données

- **Windows :** désinstallez The Rig Buddy, puis supprimez le dossier `%APPDATA%\The Rig Buddy`. Dans l'application, « Oublier les appairages » supprime tous les appareils appairés.
- **Mobile :** désinstallez l'application ou effacez son stockage dans les réglages d'Android.

## Enfants

The Rig Buddy est un outil pour les jeux de simulation de camions et ne s'adresse pas aux enfants. Il ne collecte de données auprès de personne.

## Modifications

Si cette politique change, sa version et sa date changent ici et la modification est décrite sur la page de téléchargement.

## Contact

Via la page de téléchargement : <https://github.com/okokbudak/the-rig-buddy-releases> (Issues).
