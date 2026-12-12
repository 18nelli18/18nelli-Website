# Recycler son vieux smartphone en cyberdeck

<!-- date: 25/11/2026 -->
<!-- modified: 12/12/2026 -->

*Mercredi 25 novembre 2026*

Récemment, j’ai fais du tris dans des tiroirs que je n’avais pas fouiller depuis un bon bout de temps. Je suis tomber sur mon ancien téléphone portable, un samsung s21+. L’état était catastrophique, la vitre arrière cassée, l’écran partiellement dysfonctionnel etc.  Pour autant, le téléphone fonctionne, les composants interne ne sont pas si vieux, et j’avais à l’époque jailbreaker le système. Alors j’ai voulu lui donner une seconde vie!

Mon objectif est d’avoir un appareil qui propose un système linux complet (terminal et GUI), accessible via un ordinateur à distance ou par câble en hors ligne, avec quelques ressources dessus (petit model de LLM, archive de wikipedia, livre, musique etc).

### Configuration système

Dans un premier temps, j’ai flasher UN1CA, une version allégé de OneUI 8. Puis j’ai donné la main à Opus5.5 pour qu’il applique des taches d’optimisation, et d’installation du Linux. Globalement, on désactive la quasi totalité des services android, mise à part le wifi et ceux nécessaire au fonctionnement du téléphone, puis on installe Termux qui permet d’accéder à un terminal Linux. Beaucoup de paramétrage plus tard, tailscale d’activer, Debian 13 d’installer etc, et on arrive à un petit serveur Linux fonctionnel et stable, disponible même depuis l’extérieur !

![Capture_decran_2026-11-25_a_23.59.06.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-25_a_23.59.06.png)

## Prototypage du cyberdeck

### Planification

Voici un schéma qui explique à peut près ce que j’ai en tête

![Capture_decran_2026-11-26_a_00.11.16.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_00.11.16.png)

La partie supérieure contient l’écran. Je veux un bel écran avec un résolution agréable. Sur la partie inférieure, on aura le chassi du téléphone découpé (il ne rentre pas sinon), avec de préférence de la ventilation. Par dessus viendra se fixer un min clavier simple. On aura un port USB-C et un MicroSD.

La partie de l’écran sera peut être plus lourde que la partie clavier. Un pieds pour téléphone pourra retenir et ajuste l’écran

![Capture_decran_2026-11-26_a_08.47.24.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_08.47.24.png)

Je pense que je modéliserai la boite une fois que j’aurai tout mes composants en mains, plutôt que de s’arracher la tête à tout faire rentrer dans une boite trop petite.

### Conception d’un clavier.

Je souhaiterai intégré un clavier. J’aime bien le Keebdeck mais il est pas vraiment adapté à la taille de ma boîte et il n’est plus disponible.

![Capture_decran_2026-11-26_a_00.01.17.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_00.01.17.png)

J’ai donc conçu une première version de clavier USB-C basée sur la puce RP2040 :

![image.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image.png)

![image 1.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%201.png)

![image 2.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%202.png)

J’ai commandé 15.18\$ les 5 PCB chez JLC, donc environ 3euro la carte. J’ai payé 32,52euro pour les composant chez TME, assez pour en faire 3, et les diodes + boutons pour 23euro sur Aliexpress (assez pour en faire 3 aussi). Donc ça me reviens, à l’unité, à 21euro le clavier.

*Vendredi 11 décembre 2026*

Après 2 tentatives raté, j’ai réussi à assembler et faire fonctionner le clavier. J’ai flasher le firmware QMK avec le bon paramétrage de touches.

[MiniCyberKey\_qmk.uf2](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/MiniCyberKey_qmk.uf2)

![image 3.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%203.png)

![image 4.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%204.png)

![image 5.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%205.png)

### Ecran

*Vendredi 11 décembre 2026*

Maintenant que le clavier est fini, je passe à la dalle. J’ai envisagé d’acheter un écran déjà tout prêt, mais je me dit que ce serait mieux d’en recycler un provenant d’un autre appareil. J’ai trouvé un GPS TomTom chez moi, qui possède une dalle tactile résistive qui serait parfaite pour mon projet :

![image 6.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%206.png)

![image 7.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%207.png)

Etant donné qu’il n’existe aucune carte mère dispo pour convertir la nappe en HMDI, je vais devoir passer un peu de temps à reverse-engineerer tout ça.

Après une premier observation, on peut facilement identifier les pistes d’alim / de masse (en gros les plus epaisse). Les pistes 43 42 41 se rejoignent et sont reliées à un G1562. Les pistes 1 et 2 parte à larrière du FPC vers des pad + et -, surement pour le retro-éclairage de l’écran. Les pistes 50 49 48 et 47 partes elles aussi à l’arrière du FPC vers les pistes de la nappes de la dalle tactile. On a le VGH à 15V et le VGL à -10V, VDDA à 12V et VDDD à 2V2 . Ce document explique l’utilité des différentes alimentation d’un LCD : [Functions of AVDD STV VGL VCOM VGH](https://fr.scribd.com/document/922807252/Functions-of-AVDD-STV-VGL-VCOM-VGH-t-con-signals).

![image 8.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%208.png)

Pour faciliter la suite du RE, j’ai acheter une petite carte qui permet d’accéder au 50 pin du FPC sur des broches 2.54mm:

![image 9.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%209.png)

[https://fr.aliexpress.com/item/1005005292813240.html?gps-id=pcDetailTopMoreOtherSeller&_t=gps-id%3ApcDetailTopMoreOtherSeller%2Cscm-url%3A1007.40050.354490.0%2Cpvid%3A6dd8c25a-d0bd-4bf2-9e73-1917548f9a01%2Ctpp_buckets%3A668%232846%238114%231999&pdp_ext_f=%7B%22order%22%3A%221323%22%2C%22eval%22%3A%221%22%2C%22sceneId%22%3A%2230050%22%2C%22fromPage%22%3A%22recommend%22%7D](https://fr.aliexpress.com/item/1005005292813240.html?gps-id=pcDetailTopMoreOtherSeller&_t=gps-id%3ApcDetailTopMoreOtherSeller%2Cscm-url%3A1007.40050.354490.0%2Cpvid%3A6dd8c25a-d0bd-4bf2-9e73-1917548f9a01%2Ctpp_buckets%3A668%232846%238114%231999&pdp_ext_f=%7B%22order%22%3A%221323%22%2C%22eval%22%3A%221%22%2C%22sceneId%22%3A%2230050%22%2C%22fromPage%22%3A%22recommend%22%7D)

#### Fonctionnement d’un LCD

- **Codage RGB**

Il reste 26 fils non déterminés. Parmi eux, il y a probablement 24 fils lié à la couleurs :

Sur un écran RGB 24bit, on a une grille de pixel, avec pour chaque pixel une valeur de 8bit par couleur (8bit pour le rouge, 8bit pour le vert et 8 pour le bleu). Pour qu’une image soit affiché, un contrôleur envoi successivement les valeurs de pixels sur la nappe, 24 bits par 24 bits. Un pixel est écrit par front montant d’horloge, d’ou la nécessité d’une clock (qu’on devra identifié dans nos 26 fils restants). Le balayage se fait de gauche à droite et de haut en bas. Pour connaitre la position du pixel balayé, le circuit intègre 2 compteurs `h_cnt`  la colonne et `v_cnt` la ligne. Notre dalle fait 800 × 480 pixels donc 384 000 pixel à écrire pour chaque images. Si on veut afficher de la vidéo à 60 fps, on doit écrire 60 × 384 000 = 23 040 000 de pixel chaque seconde.

- **Blanking**

En réalité, l’horloge n’écrit pas en continu des pixels à chaque coups. À la fin d’une ligne (800 coups d’horloge), on ajoute un temps mort (le blanking), historiquement lié au écran à tube, ou l’image était dessiné par un faisceau, et qu’il fallait un temps pour que ce faisceau s’éteigne pour revenir à la ligne et se rallumer. Pour indiquer si le coup afficher ou non un pixel on utilise DE qui vaut 1 pour afficher et 0 pendant les temps morts. Pour indiquer qu’un retour à la ligne est produit on utilise HS. Idem pour les changement d’image (passage de la dernière ligne à ligne du bas), on a un temps mort et VS pour indiqué le changement. Dans les faits, un écran peut se passer de VS/HS et déduire le changement d’image grâce à la durée de DE (DE court = changement de ligne, DE long = changement d’image).

Vu qu’on a 26 fils restants, dont probablement 24 pour les couleurs, les 2 dernière seront surement pour la DCLOCK qui cadence l’écriture et pour DE.

Les blanking sont standardisé et des valeurs habituelles pour une dalle 800 x 480 sont 256 et 45.

- **Vitesse de clock**

Maintenant qu’on connais les délais supplémentaire engendré par le blanking, on peut calculer la vitesse nécéssaire de l’horloge pour afficher à 60 fps:

Ligne verticale : 800 + 256 = 1056 coup d’horloges  
Longueur d'une image : 480 + 22 + 10 + 13 = 525 lignes  
Nombre de coups total : 1056 x 525 = 554 400 coups d’horloges par images  
Vitesse de clock nécessaire en 60fps :  554 400 x 60 images/s = 33 264 000 Hz, soit 33,264 MHz.

- **Signaux**

On a donc

| `DCLK` | L’horloge : un pixel par période (≈ 30 ns) |
| --- | --- |
| `DE` | Data Enable : vaut 1 quand le pixel présenté doit être affiché. |
| `HS`  (inutile en dalle DE) | Impulsion de synchro horizontale, une par ligne. |
| `VS` (inutile en dalle DE) | Impulsion de synchro verticale, une par image. |
| `R, G, B` | Les 24 bits de couleur du pixel. |

Pour qu’une donnée lue soit stable (qu’on ne lise par une valeurs en cours de changement etc), on défini DCLK comme l’inverse de la clock interne du circuit. Grâce à ça, un bit de pixel est générer sur le front montant de la clock interne, et DLCK ne le lit qu’a la moité de la durée, pile au milieu :

![image 10.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%2010.png)

### Connectivité

J’ai commandé ce hub très basique sur Aliexpress. Je vais voir s’il est possible de le demonter pour l’intégrer au cyberdeck.

![image 11.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/image%2011.png)
