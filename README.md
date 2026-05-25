
# Bypass Root Detection sur Android : Techniques Dynamiques avec Frida,

## Overview

Ce lab met en place un environnement complet de **Dynamic Android Analysis** avec :

- Frida
- Objection
- Medusa
- ADB
- Root Detection Bypass
- Java Hooking
- Native Hooking

Le lab a été réalisé sur :

| Élément | Valeur |
|---|---|
| OS | Windows 11 |
| Python | 3.14.0 |
| Android | Emulator Android 11 |
| Architecture | x86_64 |
| Frida | 16.1.4 |
| Objection | 1.12.4 |

---

# 1. Installation de l’environnement

## Python

Vérification :

```bash
python --version
pip --version
````

---

## Frida

Installation :

```bash
pip install frida==16.1.4 frida-tools==12.3.0
```
<img width="496" height="371" alt="image" src="https://github.com/user-attachments/assets/8c80fb44-eeb0-4232-b63a-f5650da1da7f" />

Vérification :

```bash
frida --version
python -c "import frida; print(frida.__version__)"
```
<img width="791" height="92" alt="image" src="https://github.com/user-attachments/assets/a04efbbc-dde7-43cb-a089-4554162ae42d" />


---

## ADB

Vérification :

```bash
adb version
adb devices
```



emulator-5554 device
<img width="662" height="112" alt="image" src="https://github.com/user-attachments/assets/defe7601-6a4d-4ae2-a28c-1e41ea293ef2" />




## Push sur Android

```bash
adb push frida-server /data/local/tmp/
```

---

## Permissions

```bash
adb shell chmod 755 /data/local/tmp/frida-server
```

---

## Lancer le serveur

```bash
adb shell "/data/local/tmp/frida-server"
```
<img width="806" height="118" alt="image" src="https://github.com/user-attachments/assets/6fd07cff-3bb4-4ab9-a093-574431243cec" />

---

## Vérification

```bash
frida-ps -U
```
<img width="562" height="566" alt="image" src="https://github.com/user-attachments/assets/8b547484-7b4d-46bd-a45e-f1f489cdaeb4" />

---

# 3. Test Frida Basique

## hello.js

```javascript
Java.perform(function () {
    console.log("[+] Script injecté: Java.perform OK");
});
```

---

## Injection

```bash
frida -U -f owasp.mstg.uncrackable1 -l hello.js
```
<img width="501" height="253" alt="image" src="https://github.com/user-attachments/assets/0f208d4d-8951-4071-b985-ceac756c8aba" />
<img width="1558" height="466" alt="Capture d&#39;écran 2026-05-25 215813" src="https://github.com/user-attachments/assets/99c77403-e7e2-4e59-8b77-17caaeaba07d" />

---

# 4. Root Detection Bypass — Java

## bypass_root_basic.js

Fonctionnalités :

* Bypass `Build.TAGS`
* Bypass `File.exists()`
* Bypass `Runtime.exec()`

---

## Exécution

```bash
frida -U -f owasp.mstg.uncrackable1 -l bypass_root_basic.js
```
<img width="1626" height="664" alt="Capture d&#39;écran 2026-05-25 220945" src="https://github.com/user-attachments/assets/50885496-2c32-490e-b272-d1ab296ae730" />

---




# 6. Objection

## Installation

```bash
pip install objection==1.12.4
```

---

## Root Bypass

```bash
objection -g owasp.mstg.uncrackable1 explore --startup-command "android root disable"
```
<img width="1118" height="274" alt="Capture d&#39;écran 2026-05-25 225514" src="https://github.com/user-attachments/assets/114f9689-1e86-43d3-8c70-3cf72e80eb22" />

---

## Commandes utiles

### Lister les activités

```text
android hooking list activities
```

### SSL Pinning

```text
android sslpinning disable
```

<img width="923" height="1036" alt="Capture d&#39;écran 2026-05-25 230357" src="https://github.com/user-attachments/assets/76c8931d-e566-4bc7-9594-a077f772be31" />


# 7. Medusa

## Installation

```bash
git clone https://github.com/Ch0pin/medusa.git
cd medusa
pip install -r requirements.txt
```
<img width="960" height="977" alt="Capture d&#39;écran 2026-05-25 230727" src="https://github.com/user-attachments/assets/ac47f1e3-32eb-48f5-8ba1-1046360bd8a5" />

<img width="926" height="566" alt="Capture d&#39;écran 2026-05-25 230803" src="https://github.com/user-attachments/assets/1ae3adc9-cfce-45b1-a16c-9c41874fda2d" />

---

## Lancement

```bash
python medusa.py -p owasp.mstg.uncrackable1
```
<img width="458" height="238" alt="image" src="https://github.com/user-attachments/assets/bb65f286-3d83-4bdc-93ee-9bffa0671fdc" />

---

## Recherche de modules

```text
search root
```

Résultat :

```text
root_detection/universal_root_detection_bypass
root_detection/rootbeer_detection_bypass
```
<img width="680" height="175" alt="Capture d&#39;écran 2026-05-25 231433" src="https://github.com/user-attachments/assets/225ba5a0-577b-48c1-9ed0-a2d6569e1ccf" />

---

## Chargement module

```text
use root_detection/universal_root_detection_bypass
```

---

# 8. Apps Testées

| App                                   | Résultat               |
| ------------------------------------- | ---------------------- |
| owasp.mstg.uncrackable1               | Bypass réussi          |
| com.kimchangyoun.rootbeerFresh.sample | Native checks détectés |

---

# 9. Troubleshooting

## Frida / Objection incompatibles

Erreur :

```text
unable to communicate with remote frida-server
```

### Cause

Mismatch versions :

* Frida client
* frida-server
* Objection

### Solution

Synchroniser :

```text
16.1.4
```

sur :

* frida
* frida-tools
* frida-server

---

## pipx conflict

Objection installé via `pipx` utilisait un mauvais environnement Frida.

### Solution

Désinstaller :

```bash
pipx uninstall objection
```

Réinstaller :

```bash
pip install objection==1.12.4
```

---

# 10. Compétences Acquises

* Android Dynamic Analysis
* Frida Java Hooks
* Frida Native Hooks
* Runtime Instrumentation
* Root Detection Bypass
* Objection
* Medusa
* Spawn / Attach
* Android Reverse Engineering Basics

---

# 11. Prochaines Étapes Recommandées

* SSL Pinning Bypass
* Crypto Hooking
* JNI Tracing
* Anti-Frida Bypass
* Memory Dumping
* Secret Extraction

---

# Conclusion

Le lab a permis de construire un environnement complet de :

## Android Dynamic Instrumentation

avec :

* Frida
* Objection
* Medusa

et de réaliser avec succès :

* Java Hooking
* Native Hooking
* Root Detection Bypass
* Runtime Analysis



```
```
