# Lab1-sec
# LAB 1 — Mise en place du laboratoire de sécurité mobile
### Cours : Sécurité des Applications Mobiles | ENSA Marrakech

---

## Environnement utilisé

| Élément | Détail |
|---|---|
| Système hôte | Windows 10 Pro 64-bit |
| Hyperviseur | VMware Workstation 17 Pro (v17.6.4) |
| VM Pentest | Mobexler (OVA importée) |
| ADB version | 1.0.39 (1:8.1.0+r23-5) |
| Cible Android | Samsung SM-S901W |
| Version Android | 16 |
| ID Device ADB | R3CTB0E7QTA |

---

## Objectifs

1. Importer et démarrer Mobexler sans erreur
2. Vérifier la connectivité réseau (NAT + Internet)
3. Connecter une cible Android réelle via ADB (USB)
4. Créer un snapshot CLEAN comme point de restauration baseline

---

## Étape 1 — Téléchargement et import de Mobexler

L'image OVA de Mobexler (~13,5 Go) a été téléchargée depuis le lien officiel Google Drive et importée dans VMware Workstation via **File → Open → Mobexler.ova**.

**Configuration réseau appliquée :**
- Adaptateur 1 : **NAT** (accès Internet)
- Adaptateur 2 : **Host-Only** (réseau de laboratoire isolé)

---

## Étape 2 — Premier démarrage et connexion

- Démarrage de la VM Mobexler
- Connexion avec les identifiants : `mobexler / mobexler`
- Accès au terminal confirmé

---

## Étape 3 — Vérification réseau (tests santé)

Commandes exécutées dans le terminal Mobexler :

```bash
ip a
ping -c 2 8.8.8.8
ping -c 2 google.com
```

**Résultats :**
- Interface NAT (`ens33`) : IP `192.168.94.147` ✅
- Interface Host-Only (`ens34`) : active ✅
- Ping 8.8.8.8 : 2/2 paquets reçus, 0% perte (25.8 ms) ✅
- Ping google.com : 2/2 paquets reçus, 0% perte (36.4 ms) ✅
  
<img width="1036" height="736" alt="img1" src="https://github.com/user-attachments/assets/a40e310d-1b42-4d83-8791-6b6a16823e71" />

---

## Étape 4 — Snapshot CLEAN (baseline)

Après validation de toutes les étapes précédentes, un snapshot a été créé comme point de restauration propre.

- **Nom :** `CLEAN_BASELINE_TP1`
- **Description :** `Import OK, NAT+HostOnly OK, boot OK`
- **Outil :** VMware Workstation → VM → Snapshot → Take Snapshot
  
<img width="544" height="378" alt="img2" src="https://github.com/user-attachments/assets/307e859e-f34c-426b-83fb-deccf92a7bf8" />


> Le snapshot permet de revenir à un état propre après chaque TP (proxy, certificats, modifications système).

---

## Étape 5 — Connexion de la cible Android (USB)

### Préparation du téléphone
1. Paramètres → À propos → tap x7 sur "Numéro de build" → Options développeur activées
2. Options développeur → **Débogage USB = ON**
3. Branchement USB + redirection vers la VM via VMware : **VM → Removable Devices → Connect**

### Vérification ADB dans Mobexler

```bash
adb version
adb devices
adb shell getprop ro.build.version.release
adb shell getprop ro.product.model
```

**Résultats :**

| Commande | Résultat |
|---|---|
| `adb version` | Android Debug Bridge 1.0.39 |
| `adb devices` | R3CTB0E7QTA — **device** ✅ |
| `ro.build.version.release` | 16 |
| `ro.product.model` | SM-S901W |

<img width="529" height="322" alt="img3" src="https://github.com/user-attachments/assets/24f493b0-27b4-40e6-9f6e-63f81cb3ce2e" />

---

## Résumé des points de contrôle

| Étape | Statut |
|---|---|
| Import OVA Mobexler dans VMware | ✅ |
| Réseau NAT fonctionnel (Internet) | ✅ |
| Réseau Host-Only configuré | ✅ |
| Snapshot CLEAN_BASELINE_TP1 créé | ✅ |
| ADB opérationnel dans Mobexler | ✅ |
| Cible Android connectée et détectée | ✅ |

---

## Difficultés rencontrées

- **Erreur VirtualBox `E_INVALIDARG`** : incompatibilité entre VirtualBox 7.1.2 et le format OVA → résolu en migrant vers VMware Workstation 17 Pro.
- **Espace disque insuffisant** lors du premier import VMware → résolu après nettoyage du disque.
- **Fichier OVA bloqué par Windows** (provenance externe) → débloqué via Propriétés → "Débloquer".
