# LAB 11 — Contournement de la Détection Root sur Android avec Frida

**Module :** Sécurité Mobile Avancée  
**Sujet :** Instrumentation Dynamique & Bypass de Détection Root  
**Outil principal :** Frida 17.9.6  
**Application cible :** DIVA (`jakhar.aseem.diva`)  
**Environnement :** Android Emulator 5554 (x86_64)

---

## 1. Introduction

Ce laboratoire a pour objectif de comprendre comment les applications Android détectent un environnement root, puis d'utiliser Frida pour contourner ces détections. Les techniques employées sont celles utilisées par les professionnels en tests de pénétration mobiles.

> ⚠️ **Avertissement éthique :** Ces techniques ne doivent être utilisées que sur des applications et appareils pour lesquels une autorisation écrite explicite a été obtenue. Toute utilisation non autorisée est illégale.

---

## 2. Environnement & Installation

### 2.1 Outils utilisés

| Outil | Version |
|---|---|
| Frida (client Python) | 17.9.6 |
| Frida CLI | 17.9.6 |
| frida-server (émulateur) | 17.9.1 |
| ADB | Dernière version |
| Python | 3.x (Windows) |
| Émulateur | Android Emulator 5554 (x86_64) |

### 2.2 Vérification de l'installation

Les commandes suivantes ont permis de confirmer que l'environnement est opérationnel :

```powershell
python -c "import frida; print(frida.__version__)"  # → 17.9.6
frida --version                                       # → 17.9.6
adb devices                                           # → emulator-5554 device
adb root                                              # → adbd is already running as root
```
<img width="822" height="826" alt="image" src="https://github.com/user-attachments/assets/ab9fff71-a6a6-40bb-9f59-70360b0bb430" />
<img width="798" height="100" alt="image" src="https://github.com/user-attachments/assets/0b5c8bc4-8531-473a-8f51-65914acce779" />



### 2.3 Démarrage du serveur Frida

frida-server était déjà en cours d'exécution sur l'émulateur, confirmé par :

```powershell
frida-ps -U
```

La liste des processus retournée incluait plus de 3 applications actives (Chrome, DIVA, Settings, Messages, etc.), validant la connexion Frida ↔ émulateur.

<img width="1647" height="339" alt="image" src="https://github.com/user-attachments/assets/a806a36d-8d0a-4f2a-b056-7f823b0fbeba" />
<img width="825" height="539" alt="image" src="https://github.com/user-attachments/assets/9b915316-7261-47ed-98e3-308f8b96f859" />

---

## 3. Identification de l'Application Cible

La commande suivante a permis d'identifier le nom de paquet de DIVA :

```powershell
frida-ps -Ua
```

**Résultat :**
```
6559  Diva    jakhar.aseem.diva
```
<img width="818" height="222" alt="image" src="https://github.com/user-attachments/assets/8d9a77e5-d128-42ee-97a7-370cd29be24c" />

---

## 4. Contournement Java (bypass_root.js)

### 4.1 Méthodes de détection root ciblées

Les applications Android utilisent plusieurs méthodes Java pour détecter le root :

| Méthode | Description |
|---|---|
| `Build.TAGS` | Vérifie si la valeur est `test-keys` (signe de root) |
| `File.exists()` | Vérifie l'existence de fichiers suspects (`/system/xbin/su`, etc.) |
| `Runtime.exec()` | Tente d'exécuter la commande `su` |

### 4.2 Script de contournement

Le fichier `bypass_root.js` a été créé avec les hooks suivants :

**Hook 1 — Build.TAGS :** Retourne toujours `release-keys` au lieu de `test-keys` ou `dev-keys`.

**Hook 2 — File.exists() :** Intercepte tous les appels à `File.exists()` et retourne `false` pour les chemins suspects (`/system/xbin/su`, `/system/bin/su`, etc.).

**Hook 3 — Runtime.exec() :** Intercepte les tentatives d'exécution de `su` et les remplace par `echo`.

### 4.3 Injection et résultats

```powershell
frida -U -f jakhar.aseem.diva -l C:\Users\LENOVO\bypass_root.js
```
<img width="823" height="400" alt="image" src="https://github.com/user-attachments/assets/6dfd759e-2721-4a53-84c8-339454ba3a63" />

**Sortie console Frida :**
```
[*] Starting root detection bypass...
[*] All hooks installed successfully!
```

**Test manuel dans la console Frida :**
```javascript
Java.perform(function() {
  var f = Java.use('java.io.File').$new('/system/xbin/su');
  console.log('[TEST] su exists: ' + f.exists());
})
```

**Résultat :**
```
[+] Hook fired: File.exists() blocked -> /system/xbin/su
[TEST] su exists: false
```

✅ Le hook intercepte bien l'appel et retourne `false` — l'application croit être sur un appareil non rooté.
<img width="342" height="709" alt="image" src="https://github.com/user-attachments/assets/66bfc9b2-60c7-495b-8d39-61dbe5bbc2e7" />

<img width="809" height="138" alt="image" src="https://github.com/user-attachments/assets/650d43ae-a3d9-479f-944b-a8ed75837398" />
<img width="842" height="122" alt="image" src="https://github.com/user-attachments/assets/996bca01-b2e8-4b77-a694-84cfb4db0b53" />

---

## 5. Contournement Natif (bypass_native2.js)

### 5.1 Pourquoi les hooks natifs ?

Certaines applications utilisent du code natif C/C++ (via NDK) pour rendre la détection plus difficile à contourner. Ces appels système opèrent en dehors de la JVM et ne peuvent pas être interceptés par des hooks Java.

Les deux appels système ciblés sont :

| Appel système | Rôle |
|---|---|
| `open()` | Ouvre des fichiers (utilisé pour vérifier `/system/xbin/su`) |
| `access()` | Vérifie l'accessibilité d'un fichier |

### 5.2 Identification des fonctions natives

Le script `bypass_native2.js` a localisé les fonctions dans `libc.so` :

```powershell
frida -U -f jakhar.aseem.diva -l C:\Users\LENOVO\bypass_root.js -l C:\Users\LENOVO\bypass_native2.js
```

**Sortie console :**
```
[*] Loading native hooks...
[*] libc.so base address: 0x714793492000
[+] Found native function: open   at 0x7147934fed90
[+] Found native function: access at 0x7147934f36f0
[*] Native scan complete!
[*] Starting root detection bypass...
[*] All hooks installed successfully!
```
<img width="813" height="659" alt="image" src="https://github.com/user-attachments/assets/d56236b1-893f-4bed-8c99-538c4dadb852" />

✅ Les deux fonctions natives ont été identifiées avec leurs adresses mémoire exactes dans `libc.so`.

---

## 6. Résumé des Livrables

| Livrable | Points | Statut |
|---|---|---|
| Installation (frida, adb, python) | 20/100 | ✅ Complété |
| Déploiement (frida-server + frida-ps) | 30/100 | ✅ Complété |
| Bypass Java (hooks + logs [+]) | 30/100 | ✅ Complété |
| Hooks natifs (2+ fonctions identifiées) | 20/100 | ✅ Complété |
| **TOTAL** | **100/100** | ✅ |

---

## 7. Conclusion

Ce laboratoire a démontré comment Frida permet d'instrumenter dynamiquement une application Android pour contourner ses mécanismes de détection root, aussi bien au niveau Java qu'au niveau natif. Les hooks Java ont intercepté les vérifications sur `File.exists()`, `Build.TAGS` et `Runtime.exec()`, tandis que le script natif a localisé les fonctions `open()` et `access()` dans `libc.so` avec leurs adresses mémoire précises.

Ces techniques, utilisées de manière éthique et dans un cadre autorisé, constituent des outils essentiels pour les tests de pénétration mobiles professionnels.

---

*Rapport généré dans le cadre du Lab 11 — Utilisation strictement pédagogique et autorisée.*
