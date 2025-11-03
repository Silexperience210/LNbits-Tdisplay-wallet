# LilyGO T-Display Touchscreen - LNbits Wallet Display

## 📋 Prérequis

### Matériel
- **LilyGO T-Display Touchscreen** (ESP32 avec écran tactile)
- Cable USB pour la programmation

### Logiciels
1. **Arduino IDE** (https://www.arduino.cc/en/software)
2. **Drivers ESP32** pour Arduino IDE

## 📦 Installation des Bibliothèques

Ouvrez Arduino IDE et allez dans **Sketch → Include Library → Manage Libraries**

Installez les bibliothèques suivantes :
- **TFT_eSPI** - Affichage écran
- **ArduinoJson** - Parsing JSON
- **WebServer** - Serveur web (généralement inclus)
- **HTTPClient** - Requêtes HTTP (généralement inclus)

## ⚙️ Configuration Arduino IDE

1. **Board Manager** : Allez dans **File → Preferences**
   - Ajoutez l'URL : `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`

2. **Sélectionnez la carte** :
   - Board: **ESP32 Dev Module** (ou votre variante LilyGO)
   - Upload Speed: **921600**
   - Flash Frequency: **80MHz**

3. **Configurez TFT_eSPI** :
   - Ouvrez les préférences et trouvez le dossier de configuration Arduino
   - Localisez `libraries/TFT_eSPI/User_Setup.h`
   - Vérifiez que votre écran est bien configuré (LilyGO T-Display)

## 🚀 Utilisation

### 1. Premier Démarrage
- Téléversez le code sur votre ESP32
- L'appareil redémarrera en mode configuration
- L'écran affichera "Configuration Mode"

### 2. Configuration WiFi
Le device crée un réseau WiFi :
- **SSID** : `LNbits-Config`
- **Mot de passe** : `12345678`

Connectez-vous via votre téléphone/ordinateur et ouvrez : **http://192.168.4.1**

### 3. Paramètres à Entrer

#### 📡 WiFi Configuration
- **SSID** : Votre réseau WiFi
- **Mot de passe** : Votre mot de passe WiFi

#### 💰 LNbits Configuration
- **URL LNbits** : `https://your-instance.lnbits.com`
- **Wallet ID** : L'ID de votre wallet
- **Admin Key** : Votre clé API admin

**Comment trouver ces informations ?**
1. Allez dans votre instance LNbits
2. Ouvrez votre wallet
3. Cliquez sur "API Keys"
4. Copiez l'ID du wallet et la clé admin

### 4. Après Enregistrement
- Le device redémarrera automatiquement
- Il se connectera à votre WiFi
- L'écran affichera votre solde en satoshis et le nombre de transactions

## 📊 Affichage Écran

L'écran affiche (mise à jour toutes les 30 secondes) :
```
WALLET LNBITS
XXXXX sat
Transactions: XX
WiFi: Connected
```

## 🔧 Troubleshooting

### L'écran reste noir
- Vérifiez la configuration TFT_eSPI
- Assurez-vous que le brochage est correct dans `User_Setup.h`

### Impossible de se connecter à WiFi
- Vérifiez le SSID et le mot de passe
- Assurez-vous que le routeur est en mode 2.4GHz (l'ESP32 ne supporte pas le 5GHz)

### API Error
- Vérifiez que l'URL LNbits est correcte
- Vérifiez que la clé API est valide
- Testez l'URL dans votre navigateur : `https://your-instance/api/v1/wallet`
  (avec en-tête : `X-API-Key: your_api_key`)

### La page web ne s'affiche pas
- Assurez-vous que vous êtes connecté au réseau `LNbits-Config`
- Essayez d'accéder à `http://192.168.4.1` depuis votre navigateur
- Vérifiez que JavaScript est activé

## 📝 Modification du Code

### Changer l'intervalle de mise à jour
Modifiez cette ligne (temps en millisecondes) :
```cpp
if (millis() - lastUpdate > 30000) {  // 30000 = 30 secondes
```

### Changer le mot de passe du portail
Modifiez cette ligne :
```cpp
WiFi.softAP("LNbits-Config", "12345678");  // "12345678" = mot de passe
```

### Ajouter d'autres coins de réseau
Vous pouvez créer plusieurs profils WiFi en stockant les données dans l'EEPROM

## 🔒 Sécurité

- ⚠️ Le portail de configuration n'a pas de chiffrement (HTTP)
- ⚠️ Les identifiants sont stockés en clair dans l'EEPROM
- Pour la production, considérez :
  - Ajouter une authentification au portail
  - Chiffrer les données sensibles en EEPROM
  - Utiliser HTTPS avec certificats auto-signés

## 📱 API LNbits Utilisée

Le code utilise les endpoints suivants :
```
GET /api/v1/wallet
GET /api/v1/payments?limit=10
```

Avec en-tête : `X-API-Key: {votre_cle_admin}`

## 💡 Améliorations Possibles

- Ajouter un écran de détail des transactions avec scroll tactile
- Implémenter un système de notifications
- Ajouter le graphique de solde dans le temps
- Intégrer d'autres services Lightning
- Système d'alerte si le solde dépasse un seuil
- Interface multi-langues

## 📞 Support

Pour des problèmes spécifiques :
1. Vérifiez les messages Serial Monitor (9600 bauds)
2. Consultez la documentation de TFT_eSPI
3. Testez l'API LNbits séparément avec curl ou Postman

---
**Version** : 1.0  
**Date** : 2025  
**Compatible** : LilyGO T-Display Touchscreen, ESP32
