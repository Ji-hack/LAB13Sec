# LAB13 — SÉCURITÉ MOBILE
## Bypass de la Détection Root via Frida & Objection
### Identification des appels natifs avec frida-trace
> **Cadre éthique** : ce laboratoire est réalisé sur une application de démonstration
> volontairement vulnérable (RootBeer Sample), dans un environnement de test isolé.
> Aucune application en production n'est impliquée.
---
## Environnement de travail
| Composant | Version / Détail |
|---|---|
| Système d'exploitation | Windows 10 |
| Python | 3.11.9 |
| Frida | 17.9.1 |
| Objection | 1.12.4 |
| Appareil cible | Émulateur AVD (Android 11) |
| Application analysée | RootBeer Sample (`com.scottyab.rootbeer.sample`) |
---
## Étape 1 — Vérification de l'environnement
Contrôle que Python, pip, ADB et Frida sont bien installés et que l'émulateur
est correctement reconnu par le système.
```bash
python --version
pip --version
adb devices
frida --version

📸 Screenshot : sorties des quatre commandes confirmant l'installation

Étape 2 — Installation d'Objection
Objection est installé via Python 3.11 afin d'éviter le problème de compatibilité
lié au module tomllib, absent dans Python 3.10 et versions antérieures.

py -3.11 -m pip install --upgrade objection

Contrôle de l'installation :

objection --help

📸 Screenshot : installation réussie et affichage de l'aide Objection

Étape 3 — Connexion Frida à l'émulateur
Démarrage de frida-server sur l'émulateur, puis vérification que les processus
Android sont bien visibles depuis l'hôte.

adb -s emulator-5556 shell "/data/local/tmp/frida-server &"
frida-ps -Uai

📸 Screenshot : frida-server actif, liste des processus détectés

Étape 4 — Comportement de l'application avant intervention
Lancement de RootBeer Sample sans aucune instrumentation.
L'application identifie l'émulateur comme rooté et affiche ROOTED.

adb -s emulator-5556 shell am start -n com.scottyab.rootbeer.sample/.MainActivity

📸 Screenshot : l'application affiche ROOTED au démarrage

Étape 5 — Contournement de la détection via Objection
Objection est lancé en mode spawn avec la directive android root disable
appliquée dès le démarrage. Cette directive installe des hooks Java qui
neutralisent les méthodes de vérification utilisées par RootBeer :

Méthode interceptée	Valeur retournée après hook
RootBeer->detectRootCloakingApps()	false
RootBeer->detectTestKeys()	false
RootBeer->checkForBinary()	false
RootBeer->checkSuExists()	false
RootBeer->checkForDangerousProps()	false
RootBeerNative->checkForRoot()	0
objection --serial emulator-5556 -n com.scottyab.rootbeer.sample start \
  --startup-command "android root disable"

📸 Screenshot : session Objection active, hooks appliqués au démarrage

Étape 6 — Résultat après instrumentation
Une fois les hooks en place, RootBeer Sample affiche NOT ROOTED :
toutes les vérifications ont été neutralisées avec succès.

📸 Screenshot : l'application affiche NOT ROOTED sans alerte

Étape 7 — Bonus : Traçage des appels natifs avec frida-trace
frida-trace permet d'intercepter en temps réel les appels aux fonctions
natives de libc.so. Ces fonctions sont utilisées par l'application pour
rechercher des binaires suspects (/system/xbin/su, /sbin/su, etc.)
directement au niveau C/C++.

frida-trace -U -i "open" -i "access" -i "stat" -f com.scottyab.rootbeer.sample

frida-trace génère automatiquement des handlers JavaScript pour chaque
fonction interceptée et affiche les appels (open(), stat(), access())
en temps réel dans le terminal.

📸 Screenshot : flux d'appels natifs interceptés par frida-trace

Tableau récapitulatif
Exercice	Points	Statut
Prérequis : Python, ADB, Frida, Objection	20 pts	✅
Connexion Objection + session active	20 pts	✅
Bypass root avant/après (RootBeer)	40 pts	✅
Bonus natif avec frida-trace	20 pts	✅
Total	100 pts	🏆
