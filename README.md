# AdGuard Home

Serveur DNS avec blocage de publicités et protection de la vie privée.

## 📁 Fichiers de configuration

- **adguard.yml** : Configuration Docker Compose
- **.volumes/adguard/** : Données persistantes
  - `work/` : Fichiers de travail et cache
  - `conf/` : Configuration AdGuard Home

## 🚀 Démarrage

```bash
docker-compose -f adguard.yml up -d
```

## 🌐 Accès

- **Interface de setup** : http://localhost:3001
- **Interface web** (après configuration) : http://localhost:8088
- **Serveur DNS** : Port 53 (TCP/UDP)

## 📝 Configuration initiale

1. Accédez à http://localhost:3001 pour la première installation
2. Suivez l'assistant de configuration
3. Configurez vos appareils pour utiliser le serveur DNS (adresse IP de ce serveur)

## ⚙️ Ports utilisés

| Port | Protocole | Description |
|------|-----------|-------------|
| 53 | TCP/UDP | DNS Server |
| 3001 | TCP | Interface de setup |
| 8088 | TCP | Interface web |
