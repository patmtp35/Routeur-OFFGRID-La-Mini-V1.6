# La Maxi sous ESPHome : routeur solaire off-grid 48 V, deux sorties triac

Adaptation de [`../la-mini.yaml`](../la-mini.yaml) à la carte **maxi**, un routeur développé par l'équipe du Réseautonome et publié dans le dépôt [SeByDocKy/routeur_solaire](https://github.com/SeByDocKy/routeur_solaire) (PCB `routeur_wemos_Maxi_v1.1c`, fichiers dans `hardware/maxi/maxi.zip`, branche `v1.6`). La régulation est la même que sur la mini : composant `offsrmini` (PID sur le courant batterie), téléchargé depuis ce dépôt. Ce qui change : la tension est fixe à 48 V et la carte a une **deuxième sortie triac**, avec bascule automatique selon la température.

> [!WARNING]
> **Premier essai réussi sur une carte maxi réelle, mais les essais continuent.** Le 13/12/2026, un utilisateur de la maxi (batterie LiFePO4 48 V) a compilé une version dérivée de ce fichier, l'a flashée sur sa carte et a réussi à router de l'énergie. Le YAML a été écrit d'après le fichier PCB de la v1.1c (netlist, nomenclature) et le firmware de Seby ; la révision de carte que tu possèdes peut différer, et une grande partie reste à confirmer (voir « Pas encore confirmé »). Premier flash : ampoule ou radiateur en banc d'essai, jamais la batterie réelle d'abord, et « Routeur activation » reste sur OFF jusqu'à la calibration. Les retours d'essai (compilation, mesures, bascule) sont les bienvenus dans les issues du dépôt.

## Matériel (lu dans le PCB v1.1c)

| Fonction | Broche ESP32 | Détail |
|---|---|---|
| Triac 1 | GPIO27 | transistor 2N2222A, MOC3021, BTA41-600B |
| Triac 2 | GPIO13 | même montage ; net `TRIAC2` du PCB |
| Passage par zéro | GPIO33 | pont de diodes SF14 et 4N25 ; commun aux deux triacs |
| Pince Hall (signal / référence) | GPIO32 / GPIO34 | connecteur `PinceDC` (3,3 V, GND) |
| Tension batterie | GPIO36 | diviseur **fixe** R1 20 kΩ, R2 1 kΩ, zener 3,3 V (D4) |
| DS18B20 | GPIO23 | rappel 1 kΩ vers 3,3 V |
| I2C (écran) | GPIO21 / GPIO22 | connecteur J4 ; GPIO16 est aussi sur J4, libre |
| Relais statique | GPIO19 | SSR D3808HK 8 A, via 2N2222A |
| PZEM-004T (option) | TX GPIO17, RX GPIO18 | RX par diode Schottky, rappel 10 kΩ |
| Potentiomètre | GPIO35 | non utilisé |
| Pince AC | GPIO39 | la broche n'est reliée à rien d'autre sur ce PCB : a priori non câblée |

Ce sont les mêmes broches que le firmware Arduino de Seby (`src/src.ino`), et les mêmes que la mini pour les fonctions communes.

## Ce qui change par rapport à la mini

- **Tension fixe, sans jumper.** Le diviseur est 20 kΩ / 1 kΩ, rapport 21, ce qui correspond à la position 48 V de la mini. L'ADC (limité à environ 3,1 V) mesure jusqu'à environ 65 V. `battery_voltage` est à `"48"` ; les seuils de départ d'`offsr` sont ceux de Seby pour le 48 V (53,0 / 55,6 / 55,8 V), à adapter à ta batterie (une LiFePO4 qui plafonne vers 54,9 V : 53,0 / 54,5 / 54,7 V).
- **Deux sorties.** Voir plus bas.
- **Écran.** Le PCB ne dit pas quel écran est monté. `oled_model` vaut `"SSD1306 128x64"` ; mets `"SSD1306 64x48"` pour le petit shield de la mini (0,66"). Si l'image est à l'envers, `oled_rotation: "180°"`. Avec le petit écran 64x48, mets aussi `oled_small: "true"` : l'affichage passe en 4 pages de 4 s en grands chiffres (1 température, sortie active et barre de puissance ; 2 production du jour ; 3 production du mois ; 4 tension et courant batterie). Mise en page reprise d'un essai réel sur une maxi ; non éprouvée sur d'autres écrans. La page principale montre la température et la sortie active, une barre d'injection (vide = rien, pleine = pleine puissance) et la production du jour et du mois ; une page de contrôle (tension, courant, source, routage) passe 3 s sur 9. La production demande le PZEM (voir plus bas) : sans lui l'écran affiche « -- ». Les repères du jour et du mois sont pris à la première mesure de chaque nouvelle date, donc le calcul tient aussi si le routeur est coupé la nuit ; le compteur d'énergie est celui du PZEM (conservé même hors tension, d'après sa fiche, non vérifié). Un capteur « DS18B20 lectures ratées » compte les lectures perdues de la sonde, pour savoir si un défaut est masqué par les filtres.
- **Carte.** `board: esp32dev` (le PCB porte un module « Wemos ESP32S », pas un D1 mini32).
- **Retirés** par rapport à la mini : le jumper et la table 12 / 24 / 48 V, la réécriture des seuils au changement de tension (la tension est fixe).

Tout le reste est identique : sources de mesure (autonome, SmartShunt BLE, SmartShunt via Home Assistant), calibration, sécurités, entités. Voir le [README principal](../README.md) pour la calibration, le fonctionnement du PID et les réglages.

## Batterie 24 V sur la maxi

À 24 V, le diviseur 20 kΩ / 1 kΩ ne ramène que 24 / 21 ≈ **1,1 V** sur l'ADC, qui mesure jusqu'à 3,1 V : la mesure perd en résolution. Pour retrouver le rapport de la position 24 V de la mini :

1. remplacer physiquement **R2 (1 kΩ) par 2,2 kΩ** sur la carte ;
2. dans `la-maxi.yaml`, mettre `vbat_r_low_k: "2.2"` et `battery_voltage: "24"` (seuils de départ 27,0 / 27,6 / 28,0 V) ;
3. recompiler, puis recalibrer la tension au multimètre (« Tension : correction »).

Si tu laisses R2 à 1 kΩ en 24 V, la tension lue reste juste (le gain est calculé avec 1 kΩ), mais avec une marge de lecture réduite d'environ moitié. Si tu changes R2 sans changer `vbat_r_low_k`, la tension affichée est fausse d'un facteur d'environ 2. Pour un 12 V, la même logique (R2 4,7 kΩ, valeur de la position 12 V de la mini) n'est pas vérifiée sur la maxi.

> [!CAUTION]
> Les seuils de tension (comme tous les réglages) sont **enregistrés dans la flash** et survivent à une mise à jour OTA. Changer `battery_voltage` dans le YAML ne réécrit pas des seuils déjà mémorisés : après un changement de tension, vérifie les trois seuils dans l'interface (Tension de démarrage, Tension seuil déchargée, Tension seuil chargée) et mets « Routeur activation » sur OFF le temps de contrôler.

## Deux sorties

Le sélecteur **« Sorties : mode »** a quatre positions :

| Mode | Effet |
|---|---|
| Sortie 1 seule (défaut) | Tout passe par le triac 1 (GPIO27). Position pour tester le triac 1 seul. |
| Auto : température | Sortie 1 jusqu'à **« Sortie 2 : température de bascule »** (47 °C par défaut), puis sortie 2 jusqu'à ce que la température retombe sous **« Sortie 1 : température de retour »** (45 °C par défaut). Même logique que le firmware de Seby. |
| Auto : température + thermostat (PZEM) | Comme ci-dessus, **et** bascule sur la sortie 2 quand le thermostat du ballon coupe (voir plus bas). Demande le PZEM. |
| Sortie 2 seule | Tout passe par le triac 2 (GPIO13). Position pour tester le triac 2 seul. |

Le capteur « Sortie active » indique 1 ou 2, l'écran affiche `S1` ou `S2` devant le pourcentage de sortie. La température est celle du DS18B20 : il doit donc être placé dans le ballon (ou sur ce qui mesure le « seuil » de bascule), pas ailleurs. La même sonde sert à la coupure « Surchauffe ».

La sonde passe par deux filtres : une lecture ratée (bruit sur le câble, sonde clone) est ignorée et la dernière valeur est gardée ; sans lecture valable pendant 5 min, la valeur redevient vide et l'aiguillage repasse sur la sortie 1. Si la température disparaît quand même : câble court et loin des fils 230 V, ferrite à clipser près de la carte, 100 Ω en série sur la ligne data, ou rappel porté à 4,7 kΩ (1 kΩ sur le PCB). Non éprouvé sur une carte réelle.

Points à connaître :

- **Un seul PID.** Le niveau calculé par `offsr` (0 à 100 %) est envoyé tel quel à la sortie active ; l'autre est à 0. Si les deux charges n'ont pas la même puissance, le comportement du PID n'est pas le même sur l'une et sur l'autre (voir « PID : multiplicateur »).
- **Garder « retour » sous « bascule »** : sinon la sortie bascule en boucle.
- **Pas repris du firmware de Seby** : les brides de puissance par sortie et la commande automatique du relais statique par température.
- **Au redémarrage**, la sortie active repart sur la sortie 1 (le mode choisi, lui, est mémorisé). Si la sonde de température est absente ou en panne, le routeur revient sur la sortie 1.
- Le curseur « Puissance manuelle » (banc d'essai, avec « Routeur gel de la régulation » en ON) passe aussi par l'aiguillage : il agit sur la sortie active.

## Par rapport au firmware d'origine de Seby (v1.6, Arduino)

La maxi est livrée avec le firmware Arduino de Seby, qui a **sa propre régulation** (pas le PID `offsr`). Passer à `la-maxi.yaml` change donc la régulation, pas seulement la plateforme : les réglages ne se transposent pas, il faut recalibrer et régler les seuils.

- **Broches** : celles du firmware (`src/src.ino`) sont identiques à celles du PCB et à celles de `la-maxi.yaml`.
- **Valeurs par défaut de Seby** : démarrage de la régulation 54,2 V, bascule sortie 2 à 47 °C, retour sortie 1 à 45 °C, routeur inactif au démarrage. Les seuils d'`offsr` de `la-maxi.yaml` (53,0 / 55,6 / 55,8 V) sont ceux de Seby pour le 48 V ; à régler selon ta batterie (plomb, gel, LiFePO4) et son nombre d'éléments.
- **Calibrations** (zéro et coefficient de pince, coefficient de tension) : exprimées en unités brutes de l'ADC du firmware Arduino, **non transposables**. Il faut recalibrer (« Tension : correction », zéro et gain de la pince).
- **Bascule par le thermostat** : avec l'option `Pzem04t` et les deux sorties activées, le firmware passe sur la sortie 2 quand la puissance mesurée par le PZEM tombe sous 5 W alors que le gradateur 1 est commandé, puis revient sur la sortie 1 après un délai, en plus de la bascule par température. `la-maxi.yaml` la reprend avec le mode « Auto : température + thermostat (PZEM) », mais avec ses propres délais (3 s de coupure détectée, nouvel essai sur la sortie 1 après 40 s) et le seuil de 2 W d'`offsr` au lieu de 5 W.

## Marche forcée programmée

Un plancher de puissance pendant une plage horaire par jour, pour compléter l'apport en hiver. **Elle prend l'énergie dans la batterie** : ce n'est pas un surplus.

| Réglage | Rôle |
|---|---|
| Marche forcée : activée | Interrupteur général. Éteint par défaut, mémorisé après un redémarrage. |
| Marche forcée : début (h) / fin (h) | En heures décimales (6,5 = 6 h 30), par pas de 15 min. Une fin avant le début = plage qui passe minuit. Début = fin : jamais. |
| Marche forcée : puissance (%) | Niveau minimal envoyé au triac. Si `offsr` demande plus, c'est lui qui gagne. |
| Marche forcée : sortie | « Aiguillage actuel » (ne change pas le choix des sorties), « Sortie 1 » ou « Sortie 2 ». |
| Marche forcée : tension mini (V) | 52 V par défaut. Sous cette tension la marche forcée s'arrête ; elle ne reprend qu'à +0,5 V. |

Elle s'arrête aussi à la surchauffe, si « Routeur activation » est éteint, et tant que l'heure n'est pas synchronisée (pas de marche forcée à une heure fausse). Le capteur « Marche forcée en cours » indique l'état. Les 52 V par défaut visent une LiFePO4 16S : à régler selon ta batterie. Non éprouvée sur une carte réelle.

## Relais statique et PZEM

- **Relais statique** : un simple interrupteur « Relais statique » (GPIO19), toujours à OFF au démarrage. Aucune logique automatique.
- **PZEM-004T v3 (AC, puissance du ballon)** : non utilisé par défaut. Pour l'activer :
  1. décommenter les blocs `uart` et `modbus`, le capteur `pzemac` et le capteur `power_s1` dans `la-maxi.yaml` (GPIO17 en TX, GPIO18 en RX, 9600 bauds) ;
  2. ajouter `power_id: power_s1` dans `offsrmini` : `offsr` détecte alors la coupure du thermostat (puissance sous 2 W alors que la sortie est commandée), remet la sortie à son niveau de redémarrage (réglage « output_restart ») et allume « Thermostat coupé » ;
  3. choisir le mode « Auto : température + thermostat (PZEM) ».
  4. pour la production du jour et du mois : décommenter aussi le bloc `energy:` du capteur `pzemac`. Elle compte l'énergie vue par le PZEM, donc celle de la sortie 1 seulement (tore sur la sortie 1) ; ce qui part sur la sortie 2 n'est pas compté.

  **Montage attendu : le tore du PZEM est sur la sortie 1**, comme dans le montage de Seby. Il ne mesure rien quand la sortie 2 travaille ; `power_s1` renvoie alors « pas de mesure » (NaN) pour qu'`offsr` ne prenne pas ce 0 W pour une coupure du thermostat. Même chose pendant 5 s après un changement de sortie. Si ton tore est sur une phase commune aux deux triacs, ce capteur n'est pas nécessaire. Câblage non vérifié sur une carte réelle.
  **Résiduelle de quelques watts** : `offsr` considère le thermostat coupé quand la puissance passe sous 2 W (seuil fixe dans le composant). Une fuite du triac ou du réseau RC peut faire osciller la mesure autour de ce seuil. La substitution `pzem_zone_morte_w` (8 W par défaut, `0` pour la désactiver) renvoie 0 W sous ce seuil à `offsr`, qui ne voit alors plus la résiduelle. Le réglage « Sortie redémarrage thermostat » (`output_restart`, 40 % par défaut) fixe le niveau imposé pendant l'attente du thermostat. Non éprouvé sur une carte réelle.
- **Ce PZEM est un PZEM AC** (charge du ballon). Il ne mesure pas la batterie et ne remplace pas le SmartShunt. La mesure de la batterie se choisit avec « Source de mesure » (pince + diviseur, SmartShunt BLE ou SmartShunt via Home Assistant).

## Installation

1. Copier [`la-maxi.yaml`](la-maxi.yaml) dans ESPHome. Le composant `offsrmini` est téléchargé depuis ce dépôt à la compilation (voir `external_components`, `offsrmini_ref`), exactement comme pour la mini.
2. Renseigner `wifi_ssid` et `wifi_password` (et le SmartShunt si besoin) ; **ne publie jamais le fichier rempli**.
3. Premier flash par USB, puis banc d'essai avec une ampoule sur **chaque** sortie, l'une après l'autre (« Sortie 1 seule », puis « Sortie 2 seule »).
4. Calibrer (tension, zéro et gain de la pince, sens) comme dans le [README principal](../README.md), puis seulement activer « Routeur activation ».
5. Passer le sélecteur en « Auto » une fois les deux sorties vérifiées.

## Confirmé et pas encore confirmé

Confirmé (13/12/2026, une maxi, version dérivée de ce fichier avec les réglages de son propriétaire) : la compilation, le démarrage et le routage de l'énergie vers la charge. Les erreurs de validation trouvées au premier essai (bus `modbus` du PZEM, broche de zéro-croisement partagée) sont corrigées dans ce dépôt.

Pas encore confirmé :
- Les mesures de tension et de courant et leur calibration.
- La bascule entre les deux sorties (seuils, absence de coupure ou d'à-coup à la bascule, comportement du PID juste après), par température comme par thermostat.
- Le modèle d'écran et la page d'affichage (température, barre d'injection, production), le PZEM, le relais statique.
- Une batterie 24 V avec R2 changée.
- Les seuils de tension pour une batterie LiFePO4 (valeurs 48 V d'origine de Seby).
- La révision de la carte : la v1.1c a été lue, pas forcément celle qui sera utilisée.

## Sources

- Matériel (équipe du Réseautonome) : `hardware/maxi/maxi.zip` (PCB et nomenclature v1.1c) et firmware `src/settings.h`, `src/src.ino`, `src/regulation.cpp` (code de SeByDocKy) du dépôt [SeByDocKy/routeur_solaire](https://github.com/SeByDocKy/routeur_solaire), branche `v1.6`.
- Composant `offsrmini` : voir le [README principal](../README.md).
