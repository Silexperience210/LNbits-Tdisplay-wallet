# Notes Techniques et Améliorations

## 🔧 Architecture du Code

### Composants Principaux

1. **Affichage (TFT_eSPI)**
   - Gestion de l'écran tactile
   - Affichage des données du wallet
   - Écran de statut WiFi

2. **Serveur Web (WebServer)**
   - Portail captif pour configuration
   - Endpoints API pour récupérer/sauvegarder config
   - Interface HTML/JavaScript

3. **Stockage (EEPROM)**
   - Stockage persistant des identifiants WiFi
   - Clés API LNbits
   - Adresses de la configuration

4. **Client HTTP (HTTPClient)**
   - Requêtes API vers LNbits
   - Récupération du solde et transactions

## 📡 Flow de Démarrage

```
1. Charge config EEPROM
2. Tente connexion WiFi sauvegardée
   ✓ Succès → Normal mode
   ✗ Échec → Mode configuration (AP softAP)
3. Lance serveur web
4. Boucle : mise à jour données toutes les 30s
```

## 🔑 Endpoints de Configuration

### GET /api/config
Récupère la configuration actuelle en JSON

**Réponse :**
```json
{
  "ssid": "MonReseau",
  "password": "motdepasse",
  "apiUrl": "https://lnbits.com",
  "walletId": "abc123",
  "apiKey": "sk_live_xxxx"
}
```

### POST /api/config
Enregistre la configuration et redémarre l'appareil

**Corps :**
```json
{
  "ssid": "MonReseau",
  "password": "motdepasse",
  "apiUrl": "https://lnbits.com",
  "walletId": "abc123",
  "apiKey": "sk_live_xxxx"
}
```

## 🚀 Extensions Possibles

### 1. Interface Tactile Améliorée

```cpp
// Ajouter détection gestes tactiles
void handleTouchEvents() {
  // Swipe right → Transactions
  // Swipe left → Statistiques
  // Tap → Refresh immédiat
}
```

### 2. Support Multi-Wallets

```cpp
struct WalletConfig {
  char name[32];
  char apiUrl[128];
  char walletId[32];
  char apiKey[64];
};

WalletConfig wallets[3];  // 3 wallets max
int currentWallet = 0;
```

### 3. Système de Notifications

```cpp
// AlertManager
void setAlert(float threshold) {
  // Alerte si solde < threshold
  // Alerte si paiement reçu
  // Alerte si erreur API
}
```

### 4. Dashboard Temps Réel avec WebSocket

```cpp
#include <WebSocketsServer.h>

WebSocketsServer webSocket(81);

void webSocketEvent(uint8_t num, WStype_t type, uint8_t *payload, size_t length) {
  if (type == WStype_TEXT) {
    // Envoyer mises à jour en temps réel
  }
}
```

### 5. Stockage Historique

```cpp
// Garder l'historique du solde
struct BalanceHistory {
  unsigned long timestamp;
  float balance;
};

BalanceHistory history[288];  // 24h avec update toutes les 5 min
```

## 🔐 Amélioration de la Sécurité

### 1. Chiffrement EEPROM

```cpp
#include <mbedtls/aes.h>

void encryptConfig() {
  mbedtls_aes_context ctx;
  // Chiffrer avant écriture EEPROM
}
```

### 2. HTTPS pour Serveur Web

```cpp
#include <WiFiClientSecure.h>

// Générer certificat auto-signé
// Implémenter HTTPS dans WebServer
```

### 3. Authentification du Portail

```cpp
String handleAuth(String username, String password) {
  if (sha256(username + password) == stored_hash) {
    return generateToken();
  }
}
```

## 📊 Optimisation Performances

### 1. Réduire Consommation WiFi

```cpp
// Mode WiFi économe
WiFi.setSleep(WIFI_PS_MAX_MODEM);
WiFi.setTxPower(WIFI_POWER_7DBM);
```

### 2. Compression des Données

```cpp
#include <GZIP.h>

// Compresser réponses JSON
String compressedJson = gzip(jsonData);
```

### 3. Cache Local

```cpp
// Cache 5 dernières requêtes
struct CacheEntry {
  unsigned long timestamp;
  String data;
};

CacheEntry cache[5];
```

## 🐛 Debug et Logs

### Serial Output Complet

```cpp
void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("\n\n=== LNbits Wallet Display ===");
  Serial.println("Version 1.0");
  Serial.println("================\n");
}

void debugPrint(const char* tag, const char* message) {
  Serial.print("[");
  Serial.print(tag);
  Serial.print("] ");
  Serial.println(message);
}
```

### Logger sur SD Card

```cpp
#include <SD.h>

void logToSD(String message) {
  File file = SD.open("/logs.txt", FILE_APPEND);
  file.println(message);
  file.close();
}
```

## 🌐 Intégrations Supplémentaires

### 1. Integration Telegram Bot

```cpp
#include <UniversalTelegramBot.h>

void sendTelegramAlert(String message) {
  bot.sendMessage(CHAT_ID, message, "");
}
```

### 2. MQTT pour Home Automation

```cpp
#include <PubSubClient.h>

void publishBalance(float balance) {
  client.publish("home/wallet/balance", String(balance).c_str());
}
```

### 3. InfluxDB pour Time Series

```cpp
// Envoyer données vers InfluxDB
String data = "wallet,type=lightning balance=" + String(balance);
influx.write(data);
```

## 📈 Améliorations Interface

### 1. Graphique de Solde

```cpp
// Utiliser GFXCanvas pour graphique
GFXcanvas16 canvas(240, 135);
drawBalanceChart(canvas, history);
tft.drawRGBBitmap(0, 0, canvas.getBuffer(), 240, 135);
```

### 2. Animation Démarrage

```cpp
void bootAnimation() {
  for (int i = 0; i < 20; i++) {
    tft.fillCircle(120, 68, i * 2, TFT_CYAN);
    delay(50);
  }
}
```

### 3. Thème Sombre/Clair

```cpp
enum Theme { DARK, LIGHT };
Theme currentTheme = DARK;

uint16_t getBgColor() {
  return (currentTheme == DARK) ? TFT_BLACK : TFT_WHITE;
}
```

## ⚡ Cas d'Usage Avancés

### 1. Mode Screensaver

```cpp
void screensaver() {
  if (millis() - lastActivity > 300000) {  // 5 min
    startScreensaver();
  }
}
```

### 2. Sync Temps Réel via NTP

```cpp
#include <time.h>

void syncTime() {
  configTime(0, 0, "pool.ntp.org");
  time_t now = time(nullptr);
  struct tm* timeinfo = localtime(&now);
}
```

### 3. Support Multiples Blockchains

```cpp
enum Blockchain { LIGHTNING, ONCHAIN, STABLECOIN };

float getBalance(Blockchain chain) {
  switch(chain) {
    case LIGHTNING: return getLNbitsBalance();
    case ONCHAIN: return getBlockchainBalance();
    // etc
  }
}
```

## 📋 Checklist Développement

- [ ] Tester tous les endpoints API
- [ ] Vérifier consommation mémoire
- [ ] Valider affichage sur écran réel
- [ ] Tester reconnexion WiFi
- [ ] Vérifier stockage EEPROM
- [ ] Test batterie (si applicable)
- [ ] Optimiser taille binaire
- [ ] Documentation complète
- [ ] Cas de test complets

## 📚 Ressources Utiles

- [Documentation TFT_eSPI](https://github.com/Bodmer/TFT_eSPI)
- [Documentation ESP32 Arduino](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [API LNbits](https://docs.lnbits.org/)
- [ArduinoJson](https://arduinojson.org/)

