Bienvenue dans le projet domotique
Ce projet a été réalisé dans le cadre de la licence professionnelle AII.

Le but de ce projet a été de réaliser un arrosage automatique à l'aide de capteurs et d'une pompe un système détectant automatiquement l'humidité de la terre pour d'actionner la pompe et verser de l'eau si la terre est trop sèche. Nous avons également pour objectif d'accompagner cet arrosage automatique de multiple capteurs de qualité d'air, de Co2, etc...
Nous avons aussi a disposition des écran LCD afin d'afficher

On a également du récolter ces information et les stocker a l'aide d'un datalogger dans une carte mémoire ou sur un serveur distant.

La première étape a été de tester tous les capteurs afin de choisir les meilleurs pour notre projet. On a ensuite regardé de plus près quels sont les possibilités pour stocké les données obtenues a l'aide des capteurs.
Nous avons décidé d'utiliser Thingspeak ainsi qu'une carte WeMos D1 qui est équipée d'un module ESP8266 pour communiquer en WiFi.

Les capteurs, écrans et autre que nous avons testés sont:
   - [Afficheurs](https://github.com/NicolasGreaux/ProjetDomotique2016/wiki/Afficheurs)
- Ecran LCD 2 lignes 16 colonnes
- Ecran LCD Adafruit 128x64
- Bandeau de LEDs

   - [Capteurs](https://github.com/NicolasGreaux/ProjetDomotique2016/wiki/Capteurs)
- Capteur de Co2 Misir
- Capteur de Co2 OGM220
- Capteur de qualité d'air MICS-VZ-89
- Capteur de poussiere optique
- Capteur d'humidité de sol

   - [Cartes](https://github.com/NicolasGreaux/ProjetDomotique2016/wiki/Cartes)
- Carte Arduino UNO
- Carte WeMos D1
- Adapteur micro SD pour Arduino

Parmi tous ces modules, les plus interessants sont:

- Le capteur de Co2 Misir qui consomme moins de 10mA en fonctionnement.
- La carte WeMos qui permet de datalogger.


Ce projet a été réalisé par Nicolas GREAUX, Robin JAUFFRET et Bastien REYNIER.