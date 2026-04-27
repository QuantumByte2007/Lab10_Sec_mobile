# Rapport — Guide d'Installation et d'Utilisation de Frida

**Outil :** Frida 17.9.1  
**Plateforme cible :** Émulateur Android (x86_64)  
**Environnement hôte :** Windows / Linux  
**Date :** Avril 2026  

---

## Table des Matières

1. [Introduction à Frida](#1-introduction-à-frida)
2. [Installation de Frida](#2-installation-de-frida)
3. [Configuration des Variables d'Environnement](#3-configuration-des-variables-denvironnement)
4. [Vérification de l'Installation](#4-vérification-de-linstallation)
5. [Préparation de l'Émulateur Android](#5-préparation-de-lémulateur-android)
6. [Démarrage du Frida-Server](#6-démarrage-du-frida-server)
7. [Port Forwarding TCP](#7-port-forwarding-tcp)
8. [Commandes Essentielles](#8-commandes-essentielles)
9. [Premiers Scripts Frida](#9-premiers-scripts-frida)
10. [Cas Pratique — Hooking Natif et Spawn](#10-cas-pratique--hooking-natif-et-spawn)
11. [Cheat Sheet](#11-cheat-sheet)

---

## 1. Introduction à Frida

Frida est un toolkit de **dynamic instrumentation** open source qui permet d'injecter du code JavaScript dans des processus en cours d'exécution, sans modifier les binaires cibles. Il est largement utilisé en sécurité mobile, reverse engineering et analyse d'applications.

### Capacités principales

- **Hooking de fonctions Java et natives** : intercepter et modifier les appels à la volée
- **Introspection de processus** : lister les modules, exports, threads en mémoire
- **Injection de scripts** : exécuter du JavaScript directement dans un processus cible
- **Multi-plateforme** : Android, iOS, Windows, Linux, macOS, QNX

### Architecture

```
[Python Client / frida-tools CLI]
            |
      TCP / USB
            |
    [frida-server]  ← déployé sur le device cible
            |
    [Gum Engine - C]
            |
    [Processus cible]
```

---

## 2. Installation de Frida

Frida s'installe via `pip`, le gestionnaire de paquets Python. Il est recommandé d'utiliser Python 3.10 ou supérieur.

### Prérequis

| Composant | Version utilisée |
|-----------|-----------------|
| Python | 3.11.9 |
| pip | 25.1.1 |

### Commande d'installation

```bash
pip install --upgrade frida frida-tools
```

Cette commande installe deux paquets :

- **`frida`** (17.9.1) — la bibliothèque Python principale (bindings vers le moteur Gum)
- **`frida-tools`** (14.8.1) — les outils en ligne de commande (`frida`, `frida-ps`, `frida-trace`, etc.)

Elle télécharge également les dépendances : `prompt-toolkit`, `websockets`, `wcwidth`, `colorama`, `pygments`.

> **Note :** Si la compilation de `frida-tools` échoue, vérifier que les build tools (Visual C++ sur Windows ou `build-essential` sur Linux) sont installés.

---

## 3. Configuration des Variables d'Environnement

Après l'installation, il est nécessaire d'ajouter les chemins des scripts Python et d'ADB au `PATH` système pour que les commandes soient accessibles depuis n'importe quel répertoire.

### PATH Python Scripts

Ajouter le chemin suivant dans les variables d'environnement système :

```
C:\Users\<user>\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.11_...\LocalCache\local-packages\Python311\Scripts
```

Ce chemin contient les exécutables `frida`, `frida-ps`, `frida-trace`, etc.

### PATH Android Platform Tools (ADB)

```
C:\Users\<user>\platform-tools
```

Ce chemin contient `adb.exe`, nécessaire pour communiquer avec l'émulateur Android.

> **Procédure :** Panneau de configuration → Système → Variables d'environnement → Modifier la variable `Path` → Ajouter les deux chemins ci-dessus.

---

## 4. Vérification de l'Installation

Une fois l'installation et la configuration du PATH effectuées, vérifier que tout fonctionne correctement.

### Vérification de frida

```bash
frida --version
```

Résultat attendu :
```
17.9.1
```

### Vérification de frida-ps

```bash
frida-ps --help
```

Affiche la liste de toutes les options disponibles (connexion USB, remote, host, etc.).

### Vérification via Python

```python
python -c "import frida, sys; print('frida', frida.__version__)"
```

Résultat attendu :
```
frida 17.9.1
```

---

## 5. Préparation de l'Émulateur Android

### Étape 1 — Vérifier la connexion ADB

```bash
adb devices
```

Résultat attendu :
```
List of devices attached
emulator-5554   device
```

L'émulateur doit apparaître avec le statut `device`. Si le statut est `offline` ou `unauthorized`, redémarrer ADB (`adb kill-server && adb start-server`).

### Étape 2 — Identifier l'architecture CPU

```bash
adb shell getprop ro.product.cpu.abi
```

Résultat obtenu :
```
x86_64
```

L'architecture détermine quelle version de `frida-server` télécharger depuis les releases GitHub.

| Architecture retournée | Binaire frida-server à télécharger |
|----------------------|-------------------------------------|
| `x86_64` | `frida-server-17.9.1-android-x86_64` |
| `arm64-v8a` | `frida-server-17.9.1-android-arm64` |
| `armeabi-v7a` | `frida-server-17.9.1-android-arm` |

> **Téléchargement :** https://github.com/frida/frida/releases

### Étape 3 — Pousser frida-server sur l'émulateur

```bash
adb push .\frida-server-17.9.1-android-x86_64 /data/local/tmp/
```

Résultat attendu :
```
.\frida-server-17.9.1-android-x86_64: 1 file pushed, 0 skipped. 59.6 MB/s (110787848 bytes in 1.774s)
```

---

## 6. Démarrage du Frida-Server

### Étape 1 — Donner les permissions d'exécution

```bash
adb shell chmod 755 /data/local/tmp/frida-server-17.9.1-android-x86_64
```

### Étape 2 — Lancer frida-server

```bash
adb shell /data/local/tmp/frida-server-17.9.1-android-x86_64 -l 0.0.0.0
```

Le flag `-l 0.0.0.0` permet d'écouter sur toutes les interfaces réseau.

**Message d'avertissement attendu (normal) :**
```
Unable to load SELinux policy from the kernel: Failed to open file ?/sys/fs/selinux/policy?: Permission denied
```

> Ce message est bénin sur l'émulateur Android — SELinux est désactivé ou restreint dans les émulateurs, mais frida-server fonctionne normalement malgré cet avertissement.

### Vérification que frida-server tourne

```bash
adb shell ps -A | findstr frida
```

Résultat attendu :
```
shell   9752  519  15531620  43652 do_sys_poll  0 S frida-server-17.9.1-android-x86_64
```

---

## 7. Port Forwarding TCP

Le port forwarding permet à la machine hôte de communiquer avec frida-server via TCP, en redirigeant les ports locaux vers les ports de l'émulateur.

```bash
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

| Port | Rôle |
|------|------|
| 27042 | Port principal de contrôle frida-server |
| 27043 | Port de debug / communication secondaire |

---

## 8. Commandes Essentielles

### Lister tous les processus

```bash
frida-ps -U
```

L'option `-U` cible le device USB/émulateur. Retourne la liste de tous les processus actifs avec leur PID et nom.

### Lister les applications installées avec leurs identifiants

```bash
frida-ps -Uai
```

| Option | Description |
|--------|-------------|
| `-U` | Connexion USB / émulateur |
| `-a` | Toutes les applications |
| `-i` | Inclure les apps non lancées |

Retourne des entrées de la forme :

```
PID   Name            Identifier
----  --------------- ----------------------------------
9565  Chrome          com.android.chrome
8872  Phone           com.google.android.dialer
1194  SIM Toolkit     com.android.stk
 -    Calendar        com.google.android.calendar
```

### Autres variantes utiles

```bash
frida-ps -Uae    # Toutes les apps lancées uniquement
frida-ps -D <device_id>   # Cibler un device spécifique
```

---

## 9. Premiers Scripts Frida

### Connexion et injection d'un script Java

```bash
frida -U -N com.pwnsec.firestorm -l .\hello.js
```

| Flag | Description |
|------|-------------|
| `-U` | Connexion USB / émulateur |
| `-N` | Attacher par nom de package (app déjà lancée) |
| `-f` | Mode spawn : lancer l'app depuis Frida |
| `-l` | Charger un script JavaScript |
| `--no-pause` | Ne pas suspendre l'app au démarrage |

### Exemple de script Java (hello.js)

```javascript
Java.perform(() => {
  console.log("[+] Hook actif");

  const TargetClass = Java.use('com.example.TargetClass');

  TargetClass.targetMethod.implementation = function() {
    console.log("[+] Méthode interceptée");
    const result = this.targetMethod();
    console.log("[+] Valeur retournée : " + result);
    return result;
  };
});
```

Résultat dans la console frida :
```
[+] Frida Java.perform OK
[Android Emulator 5554::com.pwnsec.firestorm ]->
```

---

## 10. Cas Pratique — Hooking Natif et Spawn

### Hooking d'une fonction native (hello_native.js)

Ce script intercepte la fonction `recv()` de la librairie C standard `libc.so`.

```javascript
console.log("[+] Script charge");

const recvPtr = Process.getModuleByName("libc.so").getExportByName("recv");
console.log("[+] recv trouvee a : " + recvPtr);

Interceptor.attach(recvPtr, {
  onEnter(args) {
    console.log("[+] recv appelee");
  }
});
```

**Exécution :**

```bash
frida -U -N com.pwnsec.firestorm -l .\hello_native.js
```

**Résultat :**
```
[+] Script charge
[+] recv trouvee a : 0x7daa914f2f00
[Android Emulator 5554::com.pwnsec.firestorm ]->
```

### Mode Spawn — Injection dès le démarrage

Le mode Spawn (`-f`) permet d'attacher Frida avant même que l'application ne démarre, pour capturer les appels très tôt dans le cycle de vie :

```bash
frida -U -f com.pwnsec.firestorm -l frida_firestorm.js
```

**Résultat :**
```
Spawned 'com.pwnsec.firestorm'. Resuming main thread!
[*] Script chargé. Attente de 3 secondes avant exécution...
[*] Début de la recherche d'instances de MainActivity...
[+] MainActivity instance trouvée : com.pwnsec.firestorm.MainActivity@a0a6127
[+] Mot de passe Firebase généré : C7_dotpsC7t7f_._In_i.IdttpaofoaIIdIdnndIfC
[*] Recherche des instances terminée.
```

> Ce résultat montre l'extraction d'un mot de passe Firebase généré dynamiquement à l'exécution — un exemple typique de cas d'usage pour l'analyse de sécurité d'applications mobiles.

---

## 11. Cheat Sheet

### Installation

```bash
pip install --upgrade frida frida-tools
frida --version
frida-ps --help
python -c "import frida; print(frida.__version__)"
```

### Émulateur & Serveur

```bash
adb devices
adb shell getprop ro.product.cpu.abi
adb push frida-server-17.9.1-android-x86_64 /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server-17.9.1-android-x86_64
adb shell /data/local/tmp/frida-server-17.9.1-android-x86_64 -l 0.0.0.0 &
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

### Instrumentation

```bash
frida-ps -U                               # Lister tous les processus
frida-ps -Uai                             # Applications installées + identifiants
frida -U -N com.pkg.app -l script.js      # Attacher à une app lancée
frida -U -f com.pkg.app -l script.js      # Spawn (lancer l'app via Frida)
frida -U -N com.pkg.app --no-pause        # Sans suspension au démarrage
