# La Mini sous ESPHome : routeur solaire off-grid 12 V, 24 V ou 48 V

Reprise sous [ESPHome](https://esphome.io) du matériel de « la mini » (carte PCB V1.0b ; la mini et la maxi ont été développées par l'équipe du Réseautonome et sont publiées dans le dépôt [SeByDocKy/routeur_solaire](https://github.com/SeByDocKy/routeur_solaire)). Le routeur détourne le surplus solaire d'un pack de batteries (12 V, 24 V ou 48 V, au choix par le jumper de la carte et la variable `battery_voltage`, à la compilation) vers une résistance (radiateur, ballon) via le triac de la carte.

La régulation est le composant `offsr` de SeByDocKy ([myESPhome](https://github.com/SeByDocKy/myESPhome)) : PID sur le courant net de la batterie, avec une consigne différente selon la tension (charge, absorption, floating).

> **Carte maxi (48 V, deux sorties triac)** : voir [maxi/](maxi/README.md) (`maxi/la-maxi.yaml`). Premier essai réussi sur une carte réelle le 13/12/2026 (routage) ; le reste est à confirmer, voir le README de `maxi/`.

> L'ancien firmware Arduino de Seby (v1.6) est toujours là, avec ses deux correctifs (perte des paramètres, blocage sur la voie 2 en mode 2 sorties) : [patch-firmware-seby-v1.6/](patch-firmware-seby-v1.6/README.md).

## Matériel visé

| Élément | Détail |
|---|---|
| Carte | PCB mini V1.0b, ESP32 Wemos D1 mini32, triac BTA41-600B + MOC3021S, détection de passage par zéro (MB10S + EL357N) |
| Courant batterie | Pince Hall HSTS016L 20 A (2,5 V ± 0,625 V pour ± 20 A), montée sur le + du pool, avant le busbar |
| Tension batterie | Diviseur de la carte sur GPIO36 |
| Écran | OLED 0,66" 64x48 (shield Wemos), I2C 0x3C |
| Sonde | DS18B20 sur GPIO23 |
| Non utilisé | PZEM, sortie 2, relais, potentiomètre, pince AC |

Broches (identiques au firmware d'origine) : triac GPIO27, passage par zéro GPIO33, pince GPIO32, référence pince GPIO34, tension GPIO36, DS18B20 GPIO23, I2C GPIO21/GPIO22. Elles se changent dans les `substitutions` de `la-mini.yaml`.

## Fichiers

| Fichier | Rôle |
|---|---|
| `la-mini.yaml` | Configuration ESPHome complète. Tout se règle dans les `substitutions` en haut. Pas de `!secret`. |
| `components/offsrmini/` | Téléchargé par ESPHome depuis ce dépôt (`external_components`, branche ou étiquette réglée par `offsrmini_ref`). Copie du composant `offsr` de Seby adaptée au 12 V, au 24 V et au 48 V (option `battery_voltage`). Les modifications sont listées dans [`MODIFICATIONS.md`](components/offsrmini/MODIFICATIONS.md), le diff exact est dans `offsrmini-vs-upstream.diff`. |
| `prepare-offsr.sh` | Recrée `components/offsrmini` à partir de la dernière version de Seby, avec les mêmes modifications. Facultatif. |
| `maxi/` | Version pour la carte maxi (48 V fixe, deux sorties triac avec bascule par température ou par coupure du thermostat) : `la-maxi.yaml` et son README. |
| `docs/` | Capture de la page de l'appareil dans Home Assistant pendant le banc du 26/10/2026 (preuve de concept). |

Le code de `offsrmini` est de SeByDocKy (commit `12fb7b5` de myESPhome, 25/10/2026) : le dépôt amont est sous licence MIT depuis le 28/10/2026 (texte dans `components/offsrmini/LICENSE`, à conserver avec toute copie). La logique de régulation n'est pas modifiée.

## Installation

1. **Rien à copier pour le composant** : ESPHome télécharge `components/offsrmini` depuis ce dépôt à la compilation (`external_components` de `la-mini.yaml`, accès internet nécessaire). Il cohabite avec un `components/offsr` existant sans y toucher. `offsrmini_ref` (dans les `substitutions`) choisit la branche ou l'étiquette ; `main` donne la dernière version publiée. Pour figer une version, crée une étiquette sur GitHub et mets-la dans `offsrmini_ref`.
   Hors ligne, ou pour modifier le composant : copie le dossier `components/offsrmini` à côté de `la-mini.yaml` (par exemple `/config/esphome/components/`) et remplace la source par `type: local, path: components` (exemple en commentaire dans le YAML).
   Pour recréer le composant depuis la dernière version de Seby, ou avec d'autres valeurs de départ : `./prepare-offsr.sh` (bash : Git Bash, WSL ou le terminal de Home Assistant), par exemple
   `V24_START=27.0 V24_CHARGED=28.0 V24_DISCH=27.6 OUT_MIN=0.0 SP_CHARGE=15.0 ./prepare-offsr.sh`
2. **Renseigner le YAML** : `wifi_ssid` et `wifi_password`, et pour le SmartShunt en BLE `smartshunt_mac` et `smartshunt_bindkey` (VictronConnect, Produit, Infos, clé de chiffrement). Pour le mode via Home Assistant, `ha_voltage_entity` et `ha_current_entity`.
3. **Compiler et flasher** (ESPHome Builder ou `esphome run`). Le premier flash se fait par USB.

Ne publie jamais le YAML rempli avec tes vrais identifiants.

## 12 V, 24 V ou 48 V

La carte a un **jumper** qui choisit la résistance basse de son diviseur de tension : 12 V, 24 V ou 48 V. La variable **`battery_voltage`** de `la-mini.yaml` (`"12"`, `"24"` ou `"48"`) **doit être la même valeur que la position de ce jumper**. Elle se règle **à la compilation** : il n'y a pas de sélecteur dans l'interface, changer de tension demande de déplacer le jumper, de changer la variable et de recompiler. Elle règle deux choses.

- **Mesure autonome** : le gain du diviseur est calculé d'après le schéma de la carte V1.0b (R haute 20 kΩ ; R basse 4,7 kΩ pour le 12 V, 2,2 kΩ pour le 24 V, 1 kΩ pour le 48 V), soit un rapport d'environ 5,3 en 12 V, 10,1 en 24 V et 21 en 48 V. Les valeurs sont dans les `substitutions` (`vbat_r_high_k`, `vbat_r_low_12_k`, `vbat_r_low_24_k`, `vbat_r_low_48_k`).
- **Seuils de départ d'`offsr`** (démarrage / déchargée / chargée) : 12 → 13,2 / 13,8 / 14,0 V (**valeurs supposées**, gel ou plomb, à valider avec ta batterie) ; 24 → 27,0 / 27,6 / 28,0 V ; 48 → 53,0 / 55,6 / 55,8 V (valeurs d'origine de Seby, pas calculées pour une LiFePO4). Elles sont dans les `substitutions` (`v12_*`, `v24_*`, `v48_*`) et reprennent les défauts du composant `offsrmini`. Les trois curseurs de seuils acceptent 10 à 64 V quelle que soit la tension choisie : rien n'empêche de saisir 53 V sur une batterie 24 V.

> [!CAUTION]
> **Les réglages sont enregistrés dans la flash de la carte et survivent à une mise à jour OTA.** Seuils de tension, consignes de courant, Kp/Ki/Kd, multiplicateur, sorties min et max, et interrupteurs (dont « Routeur activation ») sont restaurés au redémarrage. Une carte réglée en 48 V (démarrage 53,0 V) qui garderait ces seuils sur un pool 24 V ne démarrerait jamais : la tension reste sous le seuil de démarrage et la sortie est forcée à 0.
>
> **Pour éviter ça, le firmware retient la dernière valeur de `battery_voltage` appliquée (variable `applied_nominal_v`, en flash).** Au démarrage, si la valeur compilée est différente, il **réécrit les trois seuils** par ceux de la nouvelle tension, une seule fois, mais ne touche ni aux consignes de courant ni aux autres réglages. Après un changement de tension : mettre « Routeur activation » sur OFF, vérifier les seuils, les consignes de courant et le multiplicateur, contrôler la tension affichée au multimètre, puis seulement réactiver.
>
> **Mise à jour d'une carte qui tourne déjà avec une ancienne version** (y compris celle qui avait le sélecteur 12 / 24 / 48 V dans l'interface) : au premier démarrage de ce firmware, `applied_nominal_v` vaut 0, donc les trois seuils sont **réécrits** par ceux de `battery_voltage`. Note tes seuils avant la mise à jour. L'entité « Batterie : tension nominale » de l'ancienne version disparaît de l'interface.

La mesure ne couvre qu'environ 16 V en position 12 V, 31 V en position 24 V et 65 V en position 48 V (entrée ADC limitée à ~3,1 V). Si `battery_voltage` et le jumper ne correspondent pas, la tension locale affichée est fausse (jusqu'à un facteur ~4 entre 12 V et 48 V) : la sécurité « source perdue » ne le détecte pas. Avec la source « SmartShunt », la tension locale n'est pas utilisée par la régulation, mais les bornes et les seuils le sont toujours.

## Sources de mesure

Le sélecteur **Source de mesure** choisit ce que voit `offsr` :

| Source | Tension | Courant |
|---|---|---|
| Autonome (pince + diviseur) | Diviseur de la carte | Pince HSTS016L |
| SmartShunt BLE | Annonces Victron en Bluetooth | Annonces Victron en Bluetooth |
| SmartShunt via HA | Entité HA | Entité HA |

Pour le mode HA, prends les entités du **SmartShunt**, pas celles d'un MPPT : le « courant batterie » d'un MPPT n'est pas le courant net de la batterie.

## Sécurité intégrée

- **Source perdue** (BLE coupé, HA absent, diviseur débranché, tension < 5 V) : la tension envoyée à `offsr` passe à 0 V, ce qui force la sortie à 0. Un simple `timeout` ne suffit pas : `offsr` ne recalcule que sur un nouveau courant et resterait figé sur sa dernière sortie, voire produirait `NaN`.
- **Courant perdu** : 0 A est envoyé, sous la consigne, donc `offsr` réduit la charge.
- **Surchauffe** : si le DS18B20 dépasse `Température max` (80 °C par défaut), le routage est désactivé et le curseur manuel remis à 0.
- **Après un premier flash**, `Routeur activation` est OFF.
- **Pas de redémarrage de l'ESP quand HA est absent** (`api: reboot_timeout: 0s`).

En mode gel de la régulation (`Routeur gel de la régulation` ON), `offsr` n'écrit plus la sortie : plus aucune de ces protections, sauf la surchauffe.

## Calibration

Les valeurs de départ sont des estimations, pas des mesures. Les réglages sont mémorisés en flash : changer une substitution plus tard n'écrase pas une valeur déjà mémorisée.

| Réglage | Méthode |
|---|---|
| Tension : correction (x) | **Le moins de la batterie doit être relié à la masse de la carte** (alimentation de la carte isolée, par exemple un module 230 V → 5 V isolé ; pas d'USB branché en même temps). Sans cela, le diviseur n'a pas de référence et la tension locale est fausse et instable (30 à 32 V lus pour 53,5 V réels). Ensuite, comparer « Tension batterie locale » à un multimètre. Nouvelle correction = correction × V multimètre / V affichée. Le gain du diviseur est déjà calculé d'après le jumper ; ce facteur ne corrige que les écarts restants (départ : 1,000). |
| Pince : zéro (A) | Aucun courant dans le câble (charges et chargeurs coupés) : régler pour lire 0,00 A. Refaire à chaud, le zéro dérive. |
| Pince : gain (A/V) | Valeur constructeur : 32 A/V (20 A / 0,625 V). Comparer au courant d'un SmartShunt ou d'une pince ampèremétrique : nouveau gain = gain × I réel / I affiché. |
| Pince : sens inversé | À activer si la batterie charge et que « Courant batterie local » est négatif. `offsr` attend courant > 0 = charge. |

La pince sature vers ± 19 A (la sortie dépasse 3,1 V, limite de l'ADC de l'ESP32) : sans alerte, la mesure est alors fausse. Garde donc la consigne de charge à 15 A ou moins avec cette pince, et vérifie que l'entrée GPIO34 de ta carte est protégée si plus de 20 A peuvent traverser la pince.

## Réglages de la régulation

Seuils de départ pour un pool **gel 24 V** : démarrage 27,0 V, « déchargée » 27,6 V, « chargée » 28,0 V ; consigne de charge 15 A, absorption 5 A, floating 0 A ; `output_min` 0.

Règle pour « Tension seuil chargée » : **l'absorption la plus basse de tes chargeurs moins 0,2 V**, relevée par grand froid. Au-dessus de ce seuil, le routeur vise 0 A de courant net et détourne tout le courant de charge. Un seuil trop bas empêche le pool de finir son absorption, ce qui use vite un gel. Un chargeur à compensation de température monte d'environ 36 mV par °C sur un pack gel 24 V : un garage à 5 °C au lieu de 25 °C ajoute environ 0,7 V.

Le PID part de Kp 4, Ki 0, Kd 0 (valeurs de Seby). En mode incrémental, la sortie varie à chaque seconde de `0,001 × Kp × multiplicateur × erreur` (erreur = courant − consigne) : 0,0072 par seconde pour 1,8 A d'erreur. Le sélecteur « PID : multiplicateur (x) » (10 / 1 / 0,1 / 0,01, défaut 1) multiplie Kp, Ki et Kd : à utiliser si la régulation oscille ou réagit trop lentement. Avec un radiateur de 1000 W derrière un onduleur-chargeur dont la réaction prend 10 s ou plus, **le défaut 1 oscille (période d'environ 40 s) et 0,1 est stable** (voir « Ce qui est vérifié »). Pars de 0,1 si le courant de la batterie répond avec du retard à la charge du routeur. `output_min` à 0 est nécessaire avec un triac : avec la valeur d'origine de 0,18, la sortie ne descendrait jamais sous 18 %.

## Entités principales

- Réglages : source de mesure, calibration (correction de tension, gain et zéro pince, sens), température max, consignes de courant (charge, absorption, floating), seuils de tension (démarrage, déchargée, chargée), Kp/Ki/Kd, multiplicateur PID (10 / 1 / 0,1 / 0,01, défaut 1), sortie min/max.
- Commandes : Routeur activation, gel de la régulation, mode PID complet, sens inversé, **Puissance manuelle** (curseur 0–100 %, pour tester le triac avec le gel de la régulation activé).
- Mesures : tension et courant locaux, SmartShunt BLE, tension et courant utilisés par `offsr`, courant lissé, sortie, consigne, erreur, température, ADC bruts (diagnostic).
- Écran : 2 pages alternées toutes les 3 s (tension, courant, sortie, état du routage ; source, consigne, température).

## Premier essai

1. Banc, **pas sur la vraie batterie** : ampoule ou radiateur bain d'huile comme charge.
2. `Routeur activation` OFF, source « Autonome », calibration complète.
3. Triac : `Routeur gel de la régulation` ON, monter doucement `Puissance manuelle`, la remettre à 0 ensuite.
4. Régulation : `Routeur gel de la régulation` OFF, vérifier le sens du courant, puis `Routeur activation` ON.
5. Ne passer sur la batterie réelle qu'après avoir vérifié que la sortie tombe à 0 quand la source est coupée.

## Preuve de concept

![La Mini Boissezon dans Home Assistant, banc du 26/10/2026](docs/poc-home-assistant-2026-10-26.png)

Page de l'appareil « La Mini Boissezon » dans Home Assistant (intégration ESPHome, API sans chiffrement) pendant le banc du 26/10/2026 : batterie LiFePO4 48 V, SmartShunt en BLE, ampoule à filament de 50 W sur la sortie triac, flag `battery_voltage: "48"`. L'adresse MAC est masquée sur la capture.

- Toutes les entités de la carte remontent dans HA : contrôles (puissance manuelle), capteurs, configuration (consignes, seuils, PID, calibration, source de mesure) et diagnostic.
- Source « SmartShunt BLE », « Routeur activation » ON, « Pince : sens inversé » ON. Les seuils de tension sont réglés pour cette LiFePO4 (54,7 V chargée, 54,5 V déchargée) au lieu de ceux de Seby.
- Relevé dans HA à 10:02, juste après la capture : source 53,70 V et 20,1 A, consigne de charge 15 A, erreur +5,2 A, sortie à 0,850 (la valeur de « Sortie max »). L'erreur dépasse ce qu'une ampoule de 50 W peut absorber, donc la sortie est collée au maximum : c'est la chaîne SmartShunt, `offsrmini`, triac, charge qui fonctionne de bout en bout, pas un équilibre de régulation.
- La tension locale du diviseur est fausse tant que le moins de la batterie n'est pas relié à la masse de la carte ; sans effet, la source est le SmartShunt.

## Ce qui est vérifié, ce qui ne l'est pas

Vérifié (banc du 26/10/2026 : batterie LiFePO4 48 V, SmartShunt en BLE, flag `battery_voltage: "48"`, ampoule à filament de 50 W en sortie) :

- Compilation et flash sous ESPHome 2026.10.0 ; réseau, API, DS18B20, écran OLED 64x48.
- Lecture du SmartShunt en BLE ; gain du diviseur ×21 en position 48 V, contrôlé sur le journal.
- Sécurité sur source perdue : sans batterie sur le diviseur, la tension utilisée tombe à 0 V et la sortie reste à 0.
- Triac et passage par zéro sur charge : l'ampoule s'éclaire plus ou moins fort selon « Puissance manuelle » (observation visuelle, sans mesure de puissance).
- Régulation avec la source SmartShunt : l'erreur positive fait monter la sortie à la vitesse prévue (0,0072 par seconde pour 1,8 A d'erreur, 13 mesures consécutives), l'erreur négative la laisse à 0. Avec l'ampoule de 50 W, son effet sur le courant de charge est noyé dans les variations du solaire : l'équilibre autour d'une consigne n'a été démontré qu'avec le radiateur de 1000 W (voir plus bas).
- Régulation sous charge réelle, avec un radiateur bain d'huile de 1000 W (thermostat mécanique en position 1) sur la sortie triac, batterie LiFePO4 48 V derrière un MultiPlus-II, source SmartShunt, consigne de charge 15 A :
  - **Multiplicateur à 1 (défaut) : la régulation oscille.** La batterie met au moins 10 s à réagir à un changement de puissance du radiateur (dynamique du chargeur de l'onduleur). Avec un pas de 0,0072 par seconde pour 1,8 A d'erreur, la sortie fait des allers-retours entre 0,03 et 0,85 avec une période d'environ 40 s, et le courant net passe de −24 à +30 A.
  - **Multiplicateur à 0,1 : la régulation est stable.** Le courant converge vers la consigne et reste entre 15,3 et 15,4 A avec une sortie voisine de 0,66 (relevé de 11:04). Sur les 20 minutes suivantes, la sortie reste entre 0,58 et 0,73 sans oscillation.
  - Pendant ce test, la maison a imposé des variations de charge d'environ 2 kW (cycle de la machine à laver, appareil de cuisine non mesuré, nuages sur le solaire). Le courant a dévié de −15 à +29 A, puis la sortie est revenue autour de 0,6 en moins de 2 minutes, sans oscillation entretenue. Quand la machine à laver s'est arrêtée (environ 200 W en moins), le courant net a monté de 3,8 A, ce qu'on attend.
- Pince Hall : avec « Pince : sens inversé » activé sur cette installation, le gain de départ de 32 A/V donne +13,7 A en moyenne (60 mesures) pour 13,3 A au SmartShunt, soit environ 3 % d'écart.

Vérifié sur le pool 24 V gel réel de Boisezon (vacances de la Toussaint 2026, observation de Patrick, sans mesure enregistrée), profil 24 V (seuils 27,0 / 27,6 / 28,0 V), avec un radiateur soufflant modifié (version christof48) :

- Le radiateur a chauffé quand il y avait du surplus solaire et que la batterie était pleine.

Non testé :

- **Le choix de tension à la compilation (`battery_voltage` 12 / 24 / 48) n'a pas été compilé ni essayé sur la carte**, y compris la réécriture des trois seuils au premier démarrage après un changement de valeur (`on_boot`, variable `applied_nominal_v`). Seul le profil 24 V a servi, sur le pool de Boissezon, avec l'ancien montage à une seule tension. Le profil 12 V n'a aucune valeur validée.
- Le diviseur avec le moins de la batterie relié à la masse de la carte (voir Calibration).
- Sur le pool 24 V gel : le courant tenu autour de la consigne, le passage absorption / floating et le réglage du PID (seul le multiplicateur à 0,1 a été mesuré, sur le banc 48 V ; Ki et Kd sont à 0), sur une durée de plus de quelques heures. Le mode « SmartShunt via HA » n'a pas été essayé non plus.
- Les seuils de tension pour une batterie LiFePO4 : les valeurs 48 V (53,0 / 55,8 / 55,6 V) sont celles de Seby, pas calculées pour ce type de batterie.

Limites connues :

- **La pince n'est pas une source utilisable seule** : sur ce montage (pince avant le busbar, onduleur sur la batterie), la mesure oscille de plus ou moins 8 à 10 A autour de la bonne moyenne, probablement l'ondulation à 100 Hz du courant de l'onduleur sous-échantillonnée à 1 mesure par seconde. Le SmartShunt, filtré, reste à plus ou moins 0,3 A. La bascule de source est de plus manuelle : la sécurité réelle est la mise à 0 de la sortie quand la source est perdue.
- **Saut à l'activation** : dans `offsr`, l'intégrateur continue de tourner quand « Routeur activation » est OFF ou que la tension est sous la tension de démarrage ; seule la sortie appliquée est forcée à 0. À l'activation, ou quand la tension franchit le seuil, la sortie saute à la valeur accumulée (bornée par « Sortie max »). Comportement du code de Seby, non modifié ici.
- `ac_dimmer` démarre la gâchette sur le front descendant du passage par zéro, comme le firmware d'origine : à confirmer à l'oscilloscope.
- Pas de détection de coupure de thermostat (elle demande un PZEM, absent ici).
- La police de l'écran est téléchargée au moment de la compilation (`gfonts://Roboto`) : il faut un accès internet à ce moment-là.
- Wi-Fi en clair dans le YAML, OTA sans mot de passe, API sans chiffrement : choix « sans secret », pensé pour un réseau local.

## Licence

Ce dépôt est sous licence **MIT** (fichier `LICENSE` à la racine) : `la-mini.yaml`, le README, `prepare-offsr.sh` et les modifications apportées à `offsrmini`.

Le dossier `components/offsrmini` est une copie adaptée du composant `offsr` de SeByDocKy, lui aussi sous licence MIT (« Copyright (c) 2026 e-2-nomy »). Son texte est dans `components/offsrmini/LICENSE` et doit rester avec toute copie de ce dossier.

## Crédits

- Routeurs mini et maxi : développés par l'équipe du Réseautonome (communauté Discord), publiés dans le dépôt [SeByDocKy/routeur_solaire](https://github.com/SeByDocKy/routeur_solaire). Le code du firmware d'origine est de SeByDocKy.
- Composant `offsr` : [SeByDocKy/myESPhome](https://github.com/SeByDocKy/myESPhome).
- Lecture BLE Victron : [Fabian-Schmidt/esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble), en utilisant le fork corrigé pour ESPHome 2026.11 [Kendzione/esphome-victron_ble](https://github.com/Kendzione/esphome-victron_ble) épinglé sur le commit `b9c6358`.
- Configuration et documentation préparées avec l'aide de Claude (Anthropic).

the development could be assisted by an AI agents, closely coached and supervised by developers. Particular attention is given to the software architecture, code quality, maintainability, and test coverage, with the goal of ensuring a robust and well-engineered codebase.
