# 🚀 Démarrage Rapide - LNbits Wallet Display

## 📦 Avant de Commencer

Vous avez besoin de :
1. Arduino IDE
2. Bibliothèques : TFT_eSPI, ArduinoJson
3. Accès à une instance LNbits avec API

## ⚡ 5 Étapes Rapides

### 1️⃣ Installer les Bibliothèques (2 min)
```
Arduino IDE → Sketch → Include Library → Manage Libraries

Installer :
- TFT_eSPI
- ArduinoJson
```

### 2️⃣ Configurer la Carte (3 min)
```
Tools → Board → ESP32 Dev Module
Tools → Upload Speed → 921600
Tools → Flash Frequency → 80MHz
```

### 3️⃣ Téléverser le Code (2 min)
- Copier le contenu du fichier `lnbits_wallet_display.ino`
- Coller dans Arduino IDE
- Cliquer "Upload" (flèche droite)
- Attendre que le message "Done uploading" s'affiche

### 4️⃣ Accéder au Portail de Configuration (1 min)
L'écran affichera : **"Configuration Mode"**

Sur votre téléphone/PC :
```
WiFi Network: LNbits-Config
Password: 12345678
```

Ouvrir navigateur : `http://192.168.4.1`

### 5️⃣ Entrer vos Infos LNbits (2 min)

**WiFi :**
- SSID : Votre réseau
- Password : Votre mot de passe

**LNbits :**
- URL : `https://votre-instance.lnbits.com`
- Wallet ID : (depuis LNbits → API Keys)
- Admin Key : (depuis LNbits → API Keys)

**Cliquer : "💾 Enregistrer la Configuration"**

✅ **C'est prêt !** L'appareil redémarrera et affichera votre solde

---

## 📊 Qu'est-ce que vous verrez ?

```
┌──────────────────┐
│ WALLET LNBITS    │
│ 50000 sat        │
│ Transactions: 23 │
│ WiFi: Connected  │
└──────────────────┘
```

L'écran se met à jour automatiquement toutes les 30 secondes ✨

---

## 🆘 Problèmes ?

| Problème | Solution |
|----------|----------|
| Écran noir | Vérifier les pins TFT_eSPI dans User_Setup.h |
| Pas de WiFi | Vérifier le SSID/mot de passe, use 2.4GHz |
| Pas de données | Vérifier l'URL et la clé API LNbits |
| Page web introuvable | Assurez-vous que vous êtes sur `LNbits-Config` |

---

## 🎮 Utilisation Quotidienne

- ✅ Affichage en temps réel du solde
- ✅ Historique des 5 dernières transactions
- ✅ Statut de connexion WiFi
- ✅ Stockage persistant des paramètres

---

## 💡 Prochaines Étapes

Une fois fonctionnel, vous pouvez :
- 🎨 Changer les couleurs/polices
- 📊 Ajouter des graphiques
- 🔔 Configurer des alertes
- 🌍 Ajouter d'autres services

Consultez `NOTES_TECHNIQUES.md` pour les extensions !

---

## 📱 Besoin d'Aide ?

1. Vérifiez la Serial Monitor (9600 bauds)
2. Lisez `README_INSTALLATION.md` pour plus de détails
3. Consultez la documentation officielle :
   - TFT_eSPI : https://github.com/Bodmer/TFT_eSPI
   - LNbits API : https://docs.lnbits.org/

---

**Temps total : ~15 minutes ⏱️**
