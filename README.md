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
