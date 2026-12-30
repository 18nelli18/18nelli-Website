# Décoder des images de l’espace !

<!-- date: 28/12/2026 -->
<!-- modified: 30/12/2026 -->

Lien git du projet :  [https://github.com/18nelli18/APTDecode](https://github.com/18nelli18/APTDecode)

*Lundi 28 décembre 2026*

J’ai 3h de route en voiture a occuper et j’ai voulu faire un mini projet qui me change un peu de ce que je fais d’habitude, sans utiliser l’IA pour vérifier si je suis finito ou pas.

J’ai commencé par lire les fiches wikipedia du APT. Puis j’ai trouvé le pdf ***Users Guide Building Receive Stations March (2009)***, qui résume sur une centaine de page des systèmes utilisé par les satellites pour transmettre leurs images à la terres, dont le APT, ainsi que quelque principe utile pour tous ceux qui souhaite les recevoir et les décodé.

### Contexte

Le système APT à été conçu pour transmettre des images capable d’être reçu facilement sur des équipements peu couteux. Il est utilisé pour la première fois dans l’espace par le satellite TIROS-8 envoyé en orbite en 1963, chargé d’envoyé des images visibles et infrarouge de la terre pour valider l’utilisation de l’APT dans la transmission d’image météorologique :

![image.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espace%20%21/image.png)

Sa mission s’est terminé en 1964, quelques mois après son lancement car la camera APT se dégradais, et à été définitivement désactivé en 1967 😔. On peut toujours consulter sur **[ce site](https://www.n2yo.com/?s=716&live=1)** sa position en temps réel et son orbite.

![image 1.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espace%20%21/image%201.png)

![image 2.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espace%20%21/image%202.png)

La partie “radio”, capté le signal avec une antenne etc, à l’aire super interessante et peut être que je m’y pencherai une autre fois, mais étant donné que je suis sur l’A87 bloqué dans la place du coffre entre une valise et un sac à dos, je vais me tenir à la partie traitement numérique du signal.

J’ai récupérer sur ce [repo git](https://github.com/0jk6/noaa-apt-decoder) un fichier APT qui sera le signal à traiter pour ce projet :

[noaa3.wav](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espace%20%21/noaa3.wav)

En passant le signal dans un décoder APT, on obtient le résultat que je cherche à reproduire:

![image 3.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espace%20%21/image%203.png)

### Caractéristique

Voici une explication d’une frame APT

![image 4.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espace%20%21/image%204.png)

Un signal APT module en amplitude une porteuse à 2400Hz. Un signal transmet 2 images chacune sur un canal, choisi par le satellite. Chaque ligne de l’image totale transmise (canal 1 et 2) dure 0.5 sec donc 0.25 seconde par image. Chaque segments de 0.25 secondes contient un signal de synchronisation, un espace vide (complètement noir ou complètement blanc) marqué toute les minute par un trait de couleurs opposée (traits blanc si vide noir, trait noir si vide blanc), les pixels de l’image du canal choisi, et des info de télémétrie (chaque info prends 8 lignes) comme les signaux WEDGE, des capteurs de température, le numéro du canal etc. Une frame contient 128 lignes au total.

![image 5.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espace%20%21/image%205.png)

### Processus de traitement du signal

1. **Démodulation et conversion numériques**

La première étape est d’obtenir un signal numérique propre et lisible. Le signal est modulé en amplitude sur une porteuse à 2400Hz, donc la première chose à faire est d’isoler uniquement les variation d’amplitude, qui contiennent les données de l’images. Dans un second temps, on doit convertir ces variation d’amplitude (donnée analogiques), en valeurs numériques.

1. **Traitements numériques**

Une fois des valeurs numériques discrètes obtenues, on doit pouvoir segmenté nos différents trames pour afficher de manière cohérente notre image, en reconnaissance le début de chaque lignes dans notre signal numérique.

### Code

Voici une première version de décodage du signal :

```python
#APTDecode
#
# Ce programme est conçu pour décoder les signaux APT (Automatic Picture Transmission) émis par les satellites météorologiques NOAA. 
# Il prend en entrée un fichier audio contenant le signal APT et produit une image correspondante.

import wave
import numpy as np # Traitement numérique du signal
import matplotlib.pyplot as plt

# Etape 1 : Lecture du fichier audio
sig = wave.open('noaa3.wav','rb')
frame_rate = sig.getframerate()
print("Nombre de canaux audio : ", sig.getnchannels())
print("Fréquence d'échantillonnage : ", sig.getframerate())
print("Nombre d'échantillons : ", sig.getnframes())
print("Taille (en octets) d'un échantillons ", sig.getsampwidth())

sig_tab = np.frombuffer(sig.readframes(sig.getnframes()), dtype=np.int16).astype(float) # tab des échantillons en float

# Etape 2 : Démodulation du signal APT
abs_sig_tab = np.abs(sig_tab) # Valeur absolue du signal APT
#weight = [0.2,0.2,0.2,0.2,0.2] 
weight = [0.5,0.5]
demodulated_signal = np.convolve(abs_sig_tab, weight, mode='same') 

# Etape 3 : Traitement numérique du signal 
#   On sait que chaque ligne de l'image apt est composée de 2080 pixels
#   Le satellite envoie une ligne toutes les 0.5 seconde, soit 2 lignes par seconde, ou 4160 pixels par seconde.
#   Ici la freq d'échantillonnage est à 11025 Hz, c'est à dire que pour 1 seconde on à 11025 échantillons. 
#   Donc on sait qu'un pixel est représenté par 11025/4160 = 2.65 échantillons.

pixel_size = frame_rate / 4160  # durée d'un pixel en échantillons
nb_pixels = len(demodulated_signal) / pixel_size # combien de pixel on a dans notre signal

pixels_indices = np.arange(nb_pixels) # on crée un tableau allant de 0 à notre nombre de pixel
pixels_positions= pixels_indices * pixel_size # 0; 2,65; 5,30 etc.

cases = pixels_positions.astype(int) # la case 2,65 n'existe pas dans un tableau, donc on prends l'entier inférieur
pixels_tab=demodulated_signal[cases]


# Etape 4 : on coupe le ruban tous les 2080 pixels et on empile les lignes
    # On retire les lignes incomplètes
nb_lignes = len(pixels_tab) // 2080 
pixels_tab = pixels_tab[:nb_lignes * 2080] 

image = pixels_tab.reshape(nb_lignes, 2080) # reshape crée à partir d'une grande ligne, un decoupage de ligne d'une taille spécifiée

# Etape 5 : affichage
bas, haut = np.percentile(image, [1, 99]) # on ignore les valeurs extrêmes
plt.imsave("image.png", image, cmap="gray", vmin=bas, vmax=haut)
plt.imshow(image, cmap="gray", vmin=bas, vmax=haut)
plt.show()
```

Et voici le résultat sur noaa3.wav:

![image 6.png](D%C3%A9coder%20des%20images%20de%20l%E2%80%99espace%20%21/image%206.png)

On voit avec ce premier résultat les faiblesses du code. Le début d’une ligne de l’image correspond au début de l’échantillon du signal, sans tenir compte de la synchronisation, ce qui crée un décalage pour chaque ligne. Malgré tout, pour un premier essai je suis content je trouve ça cool!

Savoir que des satellites remplis de composants, de technologie de l’époques et d’histoire erre dans l’espace me rends un peu triste. Aussi je suis un peu dégouté de ne pas avoir fait ce projet plus tôt. J’aurai pu tenter de me faire un petit setup radio amateur pour capter des vraies trames APT, plutot que de travailler uniquement sur des wav archivés.

Par la suite je pourrais améliorer un peu le tout en implémentant la synchronisation pour corriger les décalages, ajouter du traitement d’image pour augmenter les détails, et changer la methode de démodulation en utilisant la transformée d’Hilbert plutôt que la moyenne glissante ( qui cause de léger damier sur l’image)

Pourquoi pas creuser le LRPT, successeur du APT qui permet d’obtenir des images plus nettes et en couleurs. Ça serait beaucoup plus difficile étant donné que la modulation n’est plus en AM mais en QPSK (modulation numérique) donc ça pourrai me prendre pas mal de jours voir de mois jsp. On verra si j’ai la déter…..

*Mardi 29 décembre*

J’ai ajouté à mon code la synchronisation de l’image !  J’ai essayé d’expliquer le fonctionnement en commentaire.
