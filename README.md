# LAB 16 — Inspection HTTPS Android
## Désactivation du SSL Pinning avec Objection + Proxy (Burp Suite / mitmproxy)

---

## 📋 Table des matières

1. [Objectifs du lab](#objectifs)
2. [Environnement & outils](#environnement)
3. [Architecture du setup](#architecture)
4. [Procédure pas à pas](#procédure)
5. [Résultats & captures](#résultats)
6. [Commandes de référence](#commandes)
7. [Conclusion](#conclusion)

---

## 🎯 Objectifs du lab <a name="objectifs"></a>

- Comprendre le mécanisme de **SSL Pinning** sur Android et pourquoi il bloque l'interception HTTPS
- Mettre en place un **proxy d'interception** (Burp Suite) sur un émulateur Android
- Utiliser **Frida** et **Objection** pour désactiver dynamiquement le SSL Pinning **sans modifier l'APK**
- Intercepter le trafic HTTPS d'une application Android via Burp Suite
- Application cible : **OWASP MSTG UnCrackable Level 1** (`owasp.mstg.uncrackable1`)

---

## 🛠️ Environnement & outils <a name="environnement"></a>

### Système hôte

| Composant | Version |
|-----------|---------|
| Système d'exploitation | Windows 10.0.19045 |
| Python | 3.13.5 / 3.11 (pip) |
| ADB (Android Debug Bridge) | 1.0.41 — Version 37.0.0-14910828 |
| Frida (CLI) | 17.9.1 |
| Objection | 1.12.5 |
| Burp Suite | Community / Pro |

### Émulateur Android

| Composant | Valeur |
|-----------|--------|
| ID ADB | `emulator-5554` |
| Système Android | Android 8.1.0 (Oreo) |
| Type | Android Emulator (AVD) |
| frida-server | 17.9.1 (correspondant au client) |

### Application cible

| Champ | Valeur |
|-------|--------|
| Nom | OWASP MSTG UnCrackable Level 1 |
| Package | `owasp.mstg.uncrackable1` |
| Source | [OWASP MASTG Crackmes](https://github.com/OWASP/owasp-mastg/tree/master/Crackmes/Android/Level_01) |

---

## 🏗️ Architecture du setup <a name="architecture"></a>

```
┌─────────────────────────────────────────────────────────────┐
│                      HÔTE WINDOWS                           │
│                                                             │
│  ┌─────────────┐    ┌──────────────┐    ┌───────────────┐  │
│  │  Burp Suite │    │   Objection  │    │     ADB       │  │
│  │  :8080      │    │  v1.12.5     │    │  v1.0.41      │  │
│  └──────┬──────┘    └──────┬───────┘    └───────┬───────┘  │
│         │                  │                    │           │
└─────────┼──────────────────┼────────────────────┼───────────┘
          │ Proxy HTTP/HTTPS │ Frida RPC           │ USB/TCP
          │                  │                    │
┌─────────┼──────────────────┼────────────────────┼───────────┐
│         │    ÉMULATEUR ANDROID (emulator-5554)   │           │
│         │                  │                    │           │
│  ┌──────▼──────────────────▼──────────────┐    │           │
│  │        owasp.mstg.uncrackable1          │    │           │
│  │   (SSL Pinning désactivé dynamiquement) │    │           │
│  └─────────────────────────────────────────┘    │           │
│                                                  │           │
│  ┌───────────────────────────────────────────┐  │           │
│  │  frida-server 17.9.1                      │◄─┘           │
│  │  /data/local/tmp/frida-server             │              │
│  └───────────────────────────────────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

**Flux du trafic intercepté :**
```
App Android ──HTTPS──► frida-server (SSL bypass) ──HTTP──► Burp Suite :8080 ──► Internet
```

---

## 📝 Procédure pas à pas <a name="procédure"></a>

### Étape 1 — Vérification de l'environnement

Vérifier que tous les outils sont correctement installés :

```powershell
python --version        # Python 3.13.5
pip --version           # pip 25.3
adb version             # Android Debug Bridge 1.0.41
frida --version         # 17.9.1
objection version       # 1.12.5
```

### Étape 2 — Démarrage de l'émulateur et vérification ADB

```powershell
# Vérifier que l'émulateur est détecté
adb devices
```

Résultat attendu :
```
List of devices attached
emulator-5554   device
```

### Étape 3 — Démarrage de frida-server sur l'émulateur

```powershell
# Pousser frida-server sur l'émulateur (si pas encore fait)
adb push frida-server /data/local/tmp/
adb shell "chmod 755 /data/local/tmp/frida-server"

# Démarrer frida-server en arrière-plan
adb shell "/data/local/tmp/frida-server &"

# Vérifier qu'il tourne
adb shell "ps -A | grep frida"
```

Résultat attendu :
```
root  5846  5452  921280  89640  poll_schedule_timeout  ...  S  frida-server
```

### Étape 4 — Vérification Frida : lister les processus

```powershell
# Lister les devices Frida
frida-ls-devices

# Lister les applications installées avec leur identifiant
frida-ps -Uai
```

Vérifier que `owasp.mstg.uncrackable1` apparaît dans la liste.

### Étape 5 — Configuration du proxy Burp Suite

1. Dans Burp Suite → **Proxy → Proxy Settings**
2. Ajouter un listener sur `0.0.0.0:8080`
3. Sur l'émulateur → **Paramètres → Wi-Fi → Proxy manuel**
   - Host : `10.0.2.2` (IP hôte depuis l'émulateur)
   - Port : `8080`
4. Installer le certificat Burp sur l'émulateur :
   ```powershell
   # Télécharger le certificat Burp
   # http://burp (depuis le navigateur de l'émulateur)
   adb shell "settings put global http_proxy 10.0.2.2:8080"
   ```

### Étape 6 — Mise à jour d'Objection (compatibilité Frida 17.x)

> ⚠️ Frida 17.x nécessite Objection 1.12.5 minimum

```powershell
pip install objection --upgrade
objection version   # Vérifier : 1.12.5
```

### Étape 7 — Lancement d'Objection avec bypass SSL Pinning

```powershell
objection -n owasp.mstg.uncrackable1 start --startup-command "android sslpinning disable"
```

**Output attendu :**
```
Running a startup command... android sslpinning disable
(agent) Custom TrustManager ready, overriding SSLContext.init()
(agent) Found com.android.org.conscrypt.TrustManagerImpl, overriding TrustManagerImpl.verifyChain()
(agent) Found com.android.org.conscrypt.TrustManagerImpl, overriding TrustManagerImpl.checkTrustedRecursive()
(agent) Registering job 32535. Name: android-sslpinning-disable

owasp.mstg.uncrackable1 (run) on (Android: 8.1.0) [usb] #
```

### Étape 8 — Commandes d'exploration dans le prompt Objection

Une fois dans le prompt `owasp.mstg.uncrackable1 (run) on (Android: 8.1.0) [usb] #` :

```bash
# Bypass de la détection root
android root disable

# Lister les activités
android hooking list activities

# Lister les classes de l'app
android hooking list classes

# Voir les jobs actifs (SSL bypass confirmé)
jobs list

# Explorer les services
android hooking list services
```

---

## 📸 Résultats & captures <a name="résultats"></a>

### ✅ Capture 1 — Versions de l'environnement
<img width="1156" height="385" alt="image" src="https://github.com/user-attachments/assets/46fe1f7c-4982-453f-a74f-865487a1660f" />

```
Python 3.13.5 | pip 25.3 | ADB 1.0.41 (Windows 10.0.19045)
```

### ✅ Capture 2 — Versions Frida & Objection
<img width="1125" height="490" alt="image" src="https://github.com/user-attachments/assets/f0daa91e-af91-4207-a33c-14fd265d6392" />

```
Frida : 17.9.1
Objection : 1.12.4 → mis à jour vers 1.12.5
```

### ✅ Capture 3 — Appareils ADB & processus Frida

```
emulator-5554   device (Android 8.1.0)
frida-ps -Uai → liste complète des apps avec identifiants
owasp.mstg.uncrackable1 visible dans la liste
```
<img width="972" height="813" alt="image" src="https://github.com/user-attachments/assets/2056f22c-8284-475c-8db6-9f58068af1be" />

### ✅ Capture 4 — Trafic intercepté dans Burp Suite

```
HTTP History → requêtes Android visibles sur port 8080
Hosts : connectivitycheck.gstatic.com, play.googleapis.com, www.google.com
Proxy opérationnel et traffic intercepté
```
<img width="1597" height="397" alt="image" src="https://github.com/user-attachments/assets/3273d186-3b0d-4c1d-885b-ab7d869ccf33" />

### ✅ Capture 5 — Objection connecté + SSL Pinning désactivé (commande startup)

```
objection -n owasp.mstg.uncrackable1 start --startup-command "android sslpinning disable"

(agent) Custom TrustManager ready, overriding SSLContext.init()         ✅
(agent) TrustManagerImpl.verifyChain() → overridden                     ✅
(agent) TrustManagerImpl.checkTrustedRecursive() → overridden           ✅
(agent) Job 32535 enregistré : android-sslpinning-disable               ✅
Prompt : owasp.mstg.uncrackable1 (run) on (Android: 8.1.0) [usb] #    ✅
```
<img width="1459" height="541" alt="image" src="https://github.com/user-attachments/assets/1f5d8e1d-feb2-4548-83c3-dfb6867f0f0a" />

### ✅ Capture 6 — SSL Pinning désactivé manuellement dans le prompt

```
owasp.mstg.uncrackable1 (run) on (Android: 8.1.0) [usb] # android sslpinning disable

(agent) Custom TrustManager ready, overriding SSLContext.init()         ✅
(agent) TrustManagerImpl.verifyChain() → overridden                     ✅
(agent) TrustManagerImpl.checkTrustedRecursive() → overridden           ✅
(agent) Job 800451 enregistré : android-sslpinning-disable              ✅
```
<img width="1414" height="631" alt="image" src="https://github.com/user-attachments/assets/ea74e303-696d-454f-a34d-b4777b18868b" />

---

## 📚 Commandes de référence <a name="commandes"></a>

### Commandes ADB essentielles

```powershell
adb devices                                          # Lister les appareils
adb shell "ps -A | grep frida"                       # Vérifier frida-server
adb shell "/data/local/tmp/frida-server &"           # Démarrer frida-server
adb shell pm list packages | findstr uncrackable     # Vérifier l'installation
adb shell monkey -p owasp.mstg.uncrackable1 1        # Lancer l'app
adb shell "settings put global http_proxy 10.0.2.2:8080"  # Config proxy
```

### Commandes Frida

```powershell
frida-ls-devices                        # Lister les devices Frida
frida-ps -U                             # Lister les processus (running)
frida-ps -Uai                           # Lister toutes les apps + identifiants
frida -U -f owasp.mstg.uncrackable1     # Spawner l'app avec Frida
frida --version                         # Vérifier la version
```

### Commandes Objection

```powershell
# Connexion avec bypass SSL au démarrage
objection -n owasp.mstg.uncrackable1 start --startup-command "android sslpinning disable"

# Dans le prompt objection :
android sslpinning disable              # Désactiver SSL Pinning
android root disable                    # Bypasser root detection
android hooking list activities         # Lister les activités
android hooking list classes            # Lister les classes
android hooking list services           # Lister les services
jobs list                               # Voir les hooks actifs
```

### Dépannage — Erreurs courantes

| Erreur | Cause | Solution |
|--------|-------|----------|
| `Unable to find target application` | frida-server non démarré ou app non lancée | `adb shell "/data/local/tmp/frida-server &"` puis lancer l'app |
| `DeprecationWarning: 'gadget' is deprecated` | Ancienne syntaxe `-g` | Utiliser `-n` à la place |
| `DeprecationWarning: 'explore' is deprecated` | Ancienne commande | Utiliser `start` à la place |
| Incompatibilité Frida/Objection | Version mismatch | `pip install objection --upgrade` |
| Frida-server architecture erronée | APK/server architecture différente | `adb shell getprop ro.product.cpu.abi` → télécharger le bon binaire |

---

## 🏁 Conclusion <a name="conclusion"></a>

Ce lab démontre une approche **non-intrusive** du bypass SSL Pinning sur Android :

### Ce qui a été accompli

- **Aucune modification de l'APK** : le bypass est effectué entièrement en runtime via l'injection Frida
- **SSL Pinning désactivé** sur 3 niveaux : `SSLContext`, `TrustManagerImpl.verifyChain()` et `TrustManagerImpl.checkTrustedRecursive()`
- **Trafic HTTPS intercepté** avec succès dans Burp Suite sur le port 8080
- **Setup complet opérationnel** : Frida 17.9.1 + Objection 1.12.5 + Android 8.1.0

### Points clés retenus

1. La version de **frida-server** doit correspondre exactement à la version du client **frida** installé sur le poste
2. Objection 1.12.5 est requis pour la compatibilité avec Frida 17.x
3. L'app doit être **spawned** (pas seulement installée) pour que l'injection fonctionne
4. La commande `--startup-command` garantit que le hook SSL est actif **dès le premier byte** de réseau

### Références

- [OWASP MASTG — Testing Network Communication](https://mas.owasp.org/MASTG/)
- [Objection GitHub](https://github.com/sensepost/objection)
- [Frida Documentation](https://frida.re/docs/home/)
- [PortSwigger — Burp Suite Mobile Testing](https://portswigger.net/burp/documentation/desktop/mobile)

---
