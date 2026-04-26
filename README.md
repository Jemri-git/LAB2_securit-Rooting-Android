# Laboratoire Android – Rooting (environnement contrôlé)

### **Auteur** : IKHERAZEN Maryam 
### **Date** : 26/04/2026  
### **Périmètre** : AVD dédié – Données fictives – Usage laboratoire uniquement
### **Application testée** : UnCkrackable-Level1
### **Support** : Android 12 / API 37
---

## 1. Définition du rooting (4 phrases)

Le rooting est l'obtention des privilèges super-utilisateur (uid=0) sur un système Android, équivalent à un accès administrateur sur d'autres systèmes d'exploitation. Il modifie profondément les protections natives d'Android, notamment l'isolation des applications et l'intégrité du système. En laboratoire autorisé, il permet d'observer des comportements normalement inaccessibles et de tester la résistance d'une application face à un attaquant privilégié. Cependant, il est risqué en utilisation réelle et nécessite un environnement isolé, une traçabilité rigoureuse et une remise à zéro systématique après chaque séance.

---

## 2. Schéma – Chaîne de confiance (Verified Boot / AVB)

[Boot ROM inviolable]
↓
[Bootloader vérifié]
↓
[Signature image boot]
↓
[Kernel + système vérifiés]
↓
[dm-verity / AVB]
↓
[Android – état GREEN normalement]

> Modification (root, disable-verity) → état **YELLOW/ORANGE** ou **RED**

---
###  Avant rooting
-  Résultat de `adb devices`
<img width="911" height="101" alt="image" src="https://github.com/user-attachments/assets/9f501414-238c-4b1c-9002-05a613abde03" />

- `adb shell getprop ro.boot.verifiedbootstate` (état green attendu)  
<img width="1223" height="136" alt="image" src="https://github.com/user-attachments/assets/25cd4480-8c12-43bf-a896-591f86409be7" />


## 3. Matrice des risques (8 risques)

| Risque | Description |
|--------|-------------|
| Intégrité non garantie | Conclusions biaisées sur la sécurité réelle |
| Surface d'attaque accrue | Vulnérabilité si l'appareil quitte le labo |
| Données sensibles exposées | Fuite en cas de présence accidentelle de données réelles |
| Instabilité système | Tests non reproductibles |
| Mélange comptes perso/test | Fuite d'informations personnelles |
| Mauvais nettoyage | Persistance de données sensibles |
| Réseau non isolé | Effets involontaires sur systèmes externes |
| Traçabilité insuffisante | Impossible d'auditer ou reproduire les tests |

---

## 4. Mesures défensives (8 mesures)

| Mesure | Description |
|--------|-------------|
| Réseau isolé | Pas de communication non contrôlée |
| Données fictives | Zéro risque de fuite réelle |
| Device/AVD dédié | Exclusivement pour les tests |
| Snapshots ou wipe | Aucune trace après séance |
| Journal de configuration | Reproductibilité assurée |
| Aucun compte personnel | Pas de mélange de données |
| Contrôle des APK | Limitation des risques logiciels |
| Horodatage + captures | Traçabilité complète |

---

## 5. OWASP MASVS – 2 exigences

- **STORAGE-1** : Données sensibles chiffrées, pas en clair dans les fichiers partagés.
- **NETWORK-1** : TLS 1.2+ avec validation stricte des certificats.

---

## 6. OWASP MASTG – 2 tests exécutés (avec root)

### Test 1 : Vérification des SharedPreferences (MASTG-STORAGE-1)

**Application testée** : `owasp.mstg.uncrackable1` (UnCrackable-Level1)

**Commandes exécutées** :
```bash
adb shell ls -la /data/data/owasp.mstg.uncrackable1/shared_prefs/
adb shell ls -la /data/data/owasp.mstg.uncrackable1/cache/
````
<img width="1444" height="96" alt="image" src="https://github.com/user-attachments/assets/2912bf49-f732-42a5-af34-d0e12f2d9cf9" />
<img width="1330" height="159" alt="image" src="https://github.com/user-attachments/assets/b99da6c1-c164-4952-8d99-a5d62cc7f55f" />
<img width="1446" height="252" alt="image" src="https://github.com/user-attachments/assets/45ee540a-a1da-4684-a658-0cf6d15f4339" />


**Résultat** :
| Dossier | Contenu |
|---------|---------|
| `shared_prefs/` | ❌ N'existe pas |
| `cache/` | Vide |
| `code_cache/` | Vide |

**Conclusion** : L'application n'utilise pas l'API SharedPreferences. Test non applicable.

### Test 2 : Analyse des logs système (MASTG-NETWORK-1)
<img width="1519" height="239" alt="image" src="https://github.com/user-attachments/assets/91bb36db-ac64-4d12-afc4-fc06e2477d5d" />

**Résultat** : Aucune donnée sensible (flag, secret, token, password) détectée dans les logs. L'application respecte les bonnes pratiques.
---

### 7. Rooting

- Résultat de `adb root` et `adb remount`
- <img width="1446" height="397" alt="image" src="https://github.com/user-attachments/assets/e0b22a57-2eb6-434c-9ac3-da294b8ed97d" />
<img width="822" height="267" alt="image" src="https://github.com/user-attachments/assets/2c6456ef-9089-49b3-8112-82e39aeb6ab7" />


-`adb shell id` (uid=0)  
<img width="1460" height="109" alt="image" src="https://github.com/user-attachments/assets/9e8da413-3c95-4bec-a775-333efae50eed" />

-`ro.boot.verifiedbootstate` après root (orange/yellow)  
<img width="1234" height="67" alt="image" src="https://github.com/user-attachments/assets/31d98ea9-3aa6-4e71-bca6-0a0ac9eac020" />
### Tenter de créer un fichier dans /system (preuve que c'est modifiable)

<img width="1448" height="193" alt="image" src="https://github.com/user-attachments/assets/a2d59190-b04a-4bb7-9f03-2a283d9ade52" />
<img width="1226" height="128" alt="image" src="https://github.com/user-attachments/assets/831f00cc-78d3-451f-998b-afaa1a4cc4d9" />
> **Note sur l'environnement de test** :  
> L'AVD utilisé est basé sur l'image système `google_apis_ps16k` (Android 12 / API 37).  
> Cette image a la particularité de maintenir la propriété `ro.boot.veritymode` à `enforcing` même après désactivation réussie de verity, ce qui est confirmé par le succès de `adb remount`.

## 8. Commandes exécutées (trace)

```bash
adb devices
adb root
adb remount
adb shell id
adb shell getprop ro.boot.verifiedbootstate
adb shell getprop ro.boot.veritymode
adb shell getprop ro.boot.vbmeta.device_state
adb shell "su -c id"
adb logcat -d | tail -n 200 > logcat_root_check.txt
```
| Commande | Résultat | Interprétation |
|----------|----------|----------------|
| `adb shell getprop ro.boot.veritymode` | `enforcing` | Vérification d'intégrité active |
| `adb shell getprop ro.build.type` | `userdebug` | Build debug, adb root disponible |
| `adb shell getprop ro.boot.verifiedbootstate` | *(non présente)* | Propriété absente sur AVD (normal) |



---
### 9. Remise à zéro (fin de séance)
- Arreter d'abord l'émulateur
<img width="895" height="88" alt="image" src="https://github.com/user-attachments/assets/fe2f70c9-7d75-42df-b5c7-bc96b2ea71d0" />

- Wipe Data dans Android Studio  
<img width="1453" height="264" alt="image" src="https://github.com/user-attachments/assets/8fb794c3-3cad-4c1f-92cd-18d6c9aad252" />

- Assistant de configuration ou écran d'accueil neuf après wipe  
<img width="925" height="68" alt="image" src="https://github.com/user-attachments/assets/573622b6-7566-4c06-99e8-2f4bb9869445" />
Remarque: il n'y a plus d'appliations tierces.


