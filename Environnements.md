# GameLife - Environments

## Application

| Variable | Description | Values | Nécessaire |
| --- | --- |:---:|:---:|
| ENV | Environnement de l'Application | dev, test, prod | ✅ |
| VPS_PROTOCOL | Protocol utilisé pour la connexion au serveur (none = application entièrement hors ligne, ws = WebSocket, wss = WebSocket Secure) | none, ws, wss | ✅ |
| VPS_HOST | IP du serveur | IP ou URL | ❌ |
| VPS_PORT | Port du serveur | Port | ❌ |
| GOOGLE_WEB_CLIENT_ID | OAuth : Google Web Client ID | Client ID | ❌ |
| SSL_PINNING_PRIMARY_KEY | Clé SSL publique principale pour le `Certificate pinning` | Clé encodée en Base64 | ❌ |
| SSL_PINNING_BACKUP_KEY | Clé SSL publique de Backup pour le `Certificate pinning` | Clé encodée en Base64 | ❌ |
