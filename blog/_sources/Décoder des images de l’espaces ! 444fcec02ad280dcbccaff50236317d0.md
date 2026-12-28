# Décoder des images de l’espaces !

<!-- date: 28/12/2026 -->
<!-- modified: 28/12/2026 -->

*Lundi 28 décembre 2026*

J’ai 3h de route en voiture a occuper et j’ai voulu faire un mini projet qui me change un peu de ce que je fais d’habitude.

J’ai commencé par lire les fiches wikipedia du APT. Puis j’ai trouvé le pdf ***Users Guide Building Receive Stations March (2009)***, qui résume sur une centaine de page des systèmes utilisé par les satellites pour transmettre leurs images à la terres, dont le APT, ainsi que quelque principe utile pour tous ceux qui souhaite les recevoir et les décodé.

### Contexte

Le système APT à été conçu pour transmettre des images capable d’être reçu facilement sur des équipements peu couteux. Il est utilisé pour la première fois dans l’espace par le satellite TIROS-8 envoyé en orbite en 1963, chargé d’envoyé des images visibles et infrarouge de la terre pour valider l’utilisation de l’APT dans la transmission d’image météorologique :

![image.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espaces%20%21/image.png)

Sa mission s’est terminé en 1964, quelques mois après son lancement car la camera infrarouge se dégradais, et à été définitivement désactivé en 1967 😔. On peut toujours consulter sur **[ce site](https://www.n2yo.com/?s=716&live=1)** sa position en temps réel et son orbite.

![image 1.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espaces%20%21/image%201.png)

![image 2.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espaces%20%21/image%202.png)

La partie “radio”, capté le signal avec une antenne etc, à l’aire super interessante et peut être que je m’y pencherai une autre fois, mais étant donné que je suis sur l’A87 bloqué dans la place du coffre entre une valise et un sac à dos, je vais me tenir à la partie traitement numérique du signal.

J’ai récupérer sur ce [repo git](https://github.com/0jk6/noaa-apt-decoder) un fichier APT qui sera le signal à traiter pour ce projet :

[noaa3.wav](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espaces%20%21/noaa3.wav)

En passant le signal dans un décoder APT, on obtient le résultat que je cherche à reproduire:

![image 3.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espaces%20%21/image%203.png)

### Caractéristique

Voici une explication d’une frame APT

![image 4.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espaces%20%21/image%204.png)

Un signal APT est modulé en amplitude par une porteuse à 2400Hz. Un signal transmet 2 images chacune sur un canal, choisi par le satellite. Chaque ligne de l’image totale transmise (canal 1 et 2) dure 0.5 sec donc 0.25 seconde par image. Chaque segments de 0.25 secondes contient un signal de synchronisation, un espace vide (complètement noir ou complètement blanc) marqué toute les minute par un trait de couleurs opposée (traits blanc si vide noir, trait noir si vide blanc), les pixels de l’image du canal choisi, et des info de télémétrie (chaque info prends 8 lignes) comme les signaux WEDGE, des capteurs de température, le numéro du canal etc. Une frame contient 128 lignes au total.

![image 5.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espaces%20%21/image%205.png)

### Processus de traitement du signal

1. **Démodulation et conversion numériques**

La première étape est d’obtenir un signal numérique propre et lisible. Le signal est modulé en amplitude sur une porteuse à 2400Hz, donc la première chose à faire est d’isoler uniquement les variation d’amplitude, qui contiennent les données de l’images. Dans un second temps, on doit convertir ces variation d’amplitude (donnée analogiques), en valeurs numériques.

1. **Traitements numériques**

Une fois des valeurs numériques discrètes obtenues, on doit pouvoir segmenté nos différents trames pour afficher de manière cohérente notre image, en reconnaissance le début de chaque lignes dans notre signal numérique.

### Code
