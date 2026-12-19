# DrCare2TuyaLocal

[English](README.md) · **Français**

Intégrer la caméra du baby phone **Dr.Care DC SMB004 L** (reconnue *SBM004 L*, appareil Tuya en marque blanche)
à **Home Assistant** : vidéo en direct, PTZ, berceuses, température, humidité, alertes et carte microSD.

| Quoi | Comment | Internet nécessaire ? |
|---|---|---|
| Vidéo | caméra → cloud Tuya → [go2rtc](https://github.com/AlexxIT/go2rtc) → Home Assistant | oui |
| Commandes et capteurs | Home Assistant ↔ caméra, protocole local Tuya ([Tuya Local](https://github.com/make-all/tuya-local)) | non |
| Écran parent | liaison directe avec la caméra, inchangée | non |

La caméra n'a **ni RTSP ni ONVIF** (seuls les ports 53 et 6668 sont ouverts) : la seule façon d'obtenir l'image
est le cloud Tuya, que go2rtc sait lire.

## Contenu

| Chemin | Rôle |
|---|---|
| [`tuya_local/drcare_sbm004l_camera.yaml`](tuya_local/drcare_sbm004l_camera.yaml) | profil d'appareil Tuya Local (proposé au projet Tuya Local) |
| [`blueprints/script/tuya_ptz_step.yaml`](blueprints/script/tuya_ptz_step.yaml) | blueprint de script : faire tourner la caméra d'un pas |
| [section 6](#6-capteurs-helpers-modèle) | helpers Modèle à créer dans l'interface : mouvement, trop froid, trop chaud, taille de la carte microSD |
| [`dashboard/ptz-card.yaml`](dashboard/ptz-card.yaml) | croix PTZ pour un dashboard |
| [`go2rtc/go2rtc.yaml`](go2rtc/go2rtc.yaml) | exemple de flux go2rtc |

## 1. Appli Tuya Smart

go2rtc n'accepte que les comptes **Tuya Smart** (ni Smart Life, ni l'appli Dr.Care). Réinitialiser la caméra et
l'ajouter dans l'appli **Tuya Smart**.

> [!CAUTION]
> Ne jamais supprimer ensuite la caméra de l'appli Tuya Smart : elle est réinitialisée, change de *local key*
> (Tuya Local ne marche plus) et quitte le compte (go2rtc perd la vidéo). Ne pas lui couper Internet non plus :
> la vidéo passe par le cloud.

## 2. Vidéo par go2rtc

1. go2rtc **1.9.13 ou plus récent**. Dans son interface : **Add → Tuya**, choisir la région, saisir l'e-mail et le
   mot de passe Tuya Smart, **Login**. go2rtc affiche une ligne `tuya://…` par caméra.
2. Cette ligne contient le mot de passe : la ranger dans une variable d'environnement et l'appeler depuis
   `go2rtc.yaml` (voir [`go2rtc/go2rtc.yaml`](go2rtc/go2rtc.yaml)).
3. Vérifier `http://<go2rtc>:1984/stream.html?src=babyphone` : le WebRTC est en direct, sans décalage.

## 3. Caméra dans Home Assistant

**Paramètres → Appareils et services → Ajouter une intégration → Caméra générique** :

| Champ | Valeur |
|---|---|
| URL de la source du flux | `rtsp://<go2rtc>:8554/babyphone` |
| URL de l'image fixe | `http://<go2rtc>:1984/api/frame.jpeg?src=babyphone` |
| Transport RTSP | TCP |
| Utilisateur / mot de passe | ceux de go2rtc, s'il en a |

Home Assistant repasse le flux RTSP en WebRTC : l'image du dashboard est en direct (VLC sur l'adresse RTSP montre
environ 2 s de décalage, c'est sa propre mémoire tampon).

## 4. Commandes par Tuya Local

1. Installer **Tuya Local** de **@make-all** (HACS / Marketplace). Pas *LocalTuya*, qui est un autre projet.
2. Tant que le profil n'est pas dans une version de Tuya Local, copier
   [`tuya_local/drcare_sbm004l_camera.yaml`](tuya_local/drcare_sbm004l_camera.yaml) dans
   `/config/custom_components/tuya_local/devices/` et redémarrer Home Assistant.

   > [!WARNING]
   > Une mise à jour de Tuya Local remplace ce dossier : recopier le fichier après chaque mise à jour.
3. Ajouter l'intégration en **configuration assistée par le cloud SmartLife** : dans l'appli Tuya Smart,
   *Moi → ⚙️ → Compte et sécurité → Code utilisateur*, puis scanner le QR code. L'ID et la *local key* se
   remplissent seuls ; le protocole est **3.5**.
4. Choisir le type **Baby monitor camera** et nommer l'appareil **Baby phone** (les fichiers ci-dessous utilisent
   des identifiants `baby_phone_*` ; si les vôtres diffèrent, par exemple avec le nom de la pièce devant, les
   remplacer).

Pour modifier le profil plus tard : modifier le fichier, le recopier et redémarrer, sans supprimer l'appareil.

### Les DP

| DP | Fonction | Valeurs |
|---|---|---|
| 101 | voyant | booléen |
| 103 / 104 / 105 | retourner l'image / filigrane / mode privé | booléens |
| 106 | sensibilité au mouvement | `"0"` basse, `"1"` moyenne, `"2"` haute |
| 108 | vision nocturne | `"0"` auto, `"1"` off, `"2"` on |
| 109 | capacité de la carte microSD | texte `total\|utilisé\|libre` en Ko |
| 110 | état de la carte microSD | 1 normal, 2 erreur, 3 pleine, 4 formatage, 5 absente |
| 111 / 117 | formater la carte / avancement | bouton / 0 à 100 |
| 116 / 119 | PTZ stop / direction | écriture seule ; `"0"` haut, `"1"` haut droite, `"2"` droite, `"4"` bas, `"6"` gauche |
| 134 | détection de mouvement | booléen |
| 142 / 143 | température / humidité | dixièmes de °C (reste en °C même si l'appli affiche des °F) / % |
| 150 / 151 | enregistrement sur la carte / mode | booléen / `"1"` sur événement, `"2"` continu |
| 160 | volume du haut-parleur | 1 à 10 |
| 188 | anti-scintillement | `"0"` off, `"1"` 50 Hz, `"2"` 60 Hz |
| 212 | **toutes les alertes** | JSON en base64 ; type dans `cmd` : `ipc_motion`, `ipc_temp_low` (`ipc_temp_high` attendu) |
| 234 / 235 | berceuse / morceau | `"1"` / `"0"` ; `"0"` à `"7"` = morceaux 1 à 8 |
| 240 | unité de température | `"0"` °C, `"1"` °F |
| 241 / 242 | alerte température haute / basse | booléens |
| 243 / 244 | limite haute / basse | °C, 20-38 et 0-37 |

Non exposés : 127 (type de la dernière alerte, doublon du 212), 168/169 (zone de détection), 245/246 (limites en
°F), 232, 239, 247-250 (inconnus). Non gérés par cette caméra : positions PTZ mémorisées, sirène, détection
sonore et des pleurs, de personnes, d'animaux, suivi de mouvement, diagonales PTZ autres que haut droite. Le mode
interphone (bi- ou unidirectionnel) est un réglage de l'appli, pas un DP.

## 5. Script PTZ pas à pas (blueprint)

Une direction fait tourner la caméra **jusqu'à l'envoi de *PTZ stop*** (sinon elle fait un tour complet). Le
blueprint envoie la direction, attend, puis envoie stop.

[![Importer le blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhugz%2FDrCare2TuyaLocal%2Fblob%2Fmain%2Fblueprints%2Fscript%2Ftuya_ptz_step.yaml)

En créer un script (par exemple `script.baby_phone_ptz_step`), choisir les boutons PTZ, puis l'appeler :

```yaml
action: script.baby_phone_ptz_step
data:
  direction: left   # up, down, left, right
  duration: 0.5     # facultatif, en secondes
```

## 6. Capteurs (helpers Modèle)

L'entité *Alert* (événement) garde l'heure de la dernière alerte et ne revient jamais à un état « normal ». Six
**helpers Modèle**, créés dans l'interface, donnent des capteurs utilisables : **Paramètres → Appareils et
services → Entrées → Créer une entrée → Modèle**, puis *Capteur binaire* ou *Capteur*. Dans chacun, choisir
l'appareil **Baby phone** dans *Appareil* pour le rattacher à la caméra.

Les identifiants supposent un appareil nommé **Baby phone** (voir l'étape 4) : remplacer `baby_phone_` par votre
propre préfixe si besoin.

**Capteurs binaires**

| Nom | Classe d'appareil | Modèle d'état |
|---|---|---|
| Mouvement | Mouvement | voir ci-dessous (1) |
| Trop froid | Froid | voir ci-dessous (2) |
| Trop chaud | Chaleur | voir ci-dessous (3) |

(1) Allumé 1 à 2 minutes après une alerte de mouvement (le modèle est recalculé chaque minute) :

```jinja
{% set e = 'event.baby_phone_notification' %}
{% set m = state_attr(e, 'message') %}
{% set t = as_datetime(states(e), none) %}
{{ m is string and t is not none
   and (m | base64_decode | from_json).get('cmd') == 'ipc_motion'
   and now() - t < timedelta(minutes=1) }}
```

(2) Température sous la limite basse réglée dans la caméra, alerte basse activée :

```jinja
{{ is_state('switch.baby_phone_low_temperature_alert', 'on')
   and states('sensor.baby_phone_temperature') | float(99)
     < states('number.baby_phone_low_temperature_limit') | float(-99) }}
```

(3) Température au-dessus de la limite haute, alerte haute activée :

```jinja
{{ is_state('switch.baby_phone_high_temperature_alert', 'on')
   and states('sensor.baby_phone_temperature') | float(-99)
     > states('number.baby_phone_high_temperature_limit') | float(99) }}
```

**Capteurs de la carte microSD** (le DP 109 est un texte `total|utilisé|libre` en Ko, exposé dans l'attribut
`memory_card_capacity` du capteur d'état de la carte SD)

| Nom | Modèle d'état | Classe d'appareil | Classe d'état | Unité |
|---|---|---|---|---|
| Carte SD totale | `{{ (state_attr('sensor.baby_phone_sd_card_status', 'memory_card_capacity').split('\|')[0] \| int(0) / 1048576) \| round(2) }}` | Taille des données | Mesure | Gio |
| Carte SD utilisée | le même avec `[1]` | Taille des données | Mesure | Gio |
| Carte SD libre | le même avec `[2]` | Taille des données | Mesure | Gio |

Dans *Options supplémentaires → Availability* de chaque capteur de carte (indisponible sans carte) :

```jinja
{{ states('sensor.baby_phone_sd_card_status') in ['normal', 'full']
   and (state_attr('sensor.baby_phone_sd_card_status', 'memory_card_capacity') | string).split('|')[0]
       | int(0) > 0 }}
```

La détection de mouvement et les alertes de température doivent être activées sur la caméra (interrupteurs de
l'appareil Tuya Local).

> [!NOTE]
> Si l'appareil Tuya Local est un jour supprimé puis réajouté, les helpers perdent leur lien. Le choisir à nouveau
> ne suffit pas : vider le champ *Appareil*, enregistrer, puis le choisir à nouveau et enregistrer.

## 7. Dashboard

[`dashboard/ptz-card.yaml`](dashboard/ptz-card.yaml) : quatre flèches et un bouton stop, à placer sous une carte
*picture-glance* de la caméra en `camera_view: live`. Nécessite
[button-card](https://github.com/custom-cards/button-card). Appui court sur une flèche : petit pas ; appui long :
grand pas.

## Bon à savoir

- La *local key* change à chaque nouvel appairage de la caméra : il faut alors refaire l'appareil dans Tuya Local.
- Donner une IP fixe à la caméra (réservation DHCP) : Tuya Local la joint par son IP.
- Les 8 berceuses sont dans le firmware : impossible de les remplacer.
- Les enregistrements de la carte microSD se relisent uniquement dans l'appli Tuya Smart.

## Licence

[MIT](LICENSE)
