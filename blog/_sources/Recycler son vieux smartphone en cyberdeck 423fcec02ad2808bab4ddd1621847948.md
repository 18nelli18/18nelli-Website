# Recycler son vieux smartphone en cyberdeck

<!-- date: 25/11/2026 -->
<!-- modified: 26/11/2026 -->

*Mercredi 25 novembre 2026*

Récemment, j’ai fais du tris dans des tiroirs que je n’avais pas fouiller depuis un bon bout de temps. Je suis tomber sur mon ancien téléphone portable, un samsung s21+. L’état était catastrophique, la vitre arrière cassée, l’écran partiellement dysfonctionnel etc.  Pour autant, le téléphone fonctionne, les composants interne ne sont pas si vieux, et j’avais à l’époque jailbreaker le système. Alors j’ai voulu lui donner une seconde vie!

Mon objectif est d’avoir un appareil qui propose un système linux complet (terminal et GUI), accessible via un ordinateur à distance ou par câble en hors ligne, avec quelques ressources dessus (petit model de LLM, archive de wikipedia, livre, musique etc).

### Configuration système

Dans un premier temps, j’ai flasher UN1CA, une version allégé de OneUI 8. Puis j’ai donné la main à Opus5.5 pour qu’il applique des taches d’optimisation, et d’installation du Linux. Globalement, on désactive la quasi totalité des services android, mise à part le wifi et ceux nécessaire au fonctionnement du téléphone, puis on installe Termux qui permet d’accéder à un terminal Linux. Beaucoup de paramétrage plus tard, tailscale d’activer, Debian 13 d’installer etc, et on arrive à un petit serveur linux fonctionnel et stable, disponible même depuis l’extérieur !

![Capture_decran_2026-11-25_a_23.59.06.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-25_a_23.59.06.png)

## Prototypage

### Planification

Voici un schéma qui explique à peut près ce que j’ai en tête

![Capture_decran_2026-11-26_a_00.11.16.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_00.11.16.png)

La partie supérieure contient l’écran. Je veux un bel écran avec un résolution agréable. Sur la partie inférieure, on aura le chassi du téléphone découpé (il ne rentre pas sinon), avec de préférence de la ventilation. Par dessus viendra se fixer un min clavier simple. On aura un port USB-C et un MicroSD.

La partie de l’écran sera peut être plus lourde que la partie clavier. Un pieds pour téléphone pourra retenir et ajuste l’écran

![Capture_decran_2026-11-26_a_08.47.24.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_08.47.24.png)

### Conception d’un clavier.

Je souhaiterai intégré dans le cyberdeck un clavier.  J’aime bien le Keebdeck mais il est pas vraiment adapté à la taille de ma boîte et il n’est plus disponible.

![Capture_decran_2026-11-26_a_00.01.17.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_00.01.17.png)

J’ai donc conçu une premiere version de clavier USB-C basée sur la puce RP2030.

![Capture_decran_2026-11-26_a_00.02.49.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_00.02.49.png)

![Capture_decran_2026-11-26_a_00.02.36.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_00.02.36.png)

![Capture_decran_2026-11-26_a_00.07.44.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_00.07.44.png)

Il reste énormément de place et la conception va évoluer pour correspondre au vraie contrainte de ma boite.

### Branchement du systeme

### Ecran

![Capture_decran_2026-11-26_a_08.56.31.png](Recycler%20son%20vieux%20smartphone%20en%20cyberdeck/Capture_decran_2026-11-26_a_08.56.31.png)
