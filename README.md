# ForumApp · Discussion forum

[Open application](https://fernando-bravox.github.io/fernando-bravox/forum.html) · [Portfolio](https://fernando-bravox.github.io/fernando-bravox/) · [Interactive source](showcase/index.html)

Create, edit and delete your own topics. Filter discussions by category, vote and reply. Posts are stored on the current device.

![ForumApp web interface](showcase/preview.jpg)

## Workspace navigation

**Overview** · Discussions · Top threads · Reading notes · Events · Community report

**Resumen** · Debates · Destacados · Notas de lectura · Eventos · Comunidad

Open a report row to schedule a follow-up. Search and filter the report before exporting CSV. The calendar and reading notes records are saved with the active account and workspace. Guest changes last only for the current visit.

Entra desde el portafolio o usa el servidor SQLite para ver las seis secciones. El archivo HTML sin sesión mantiene la vista principal.

## Run ForumApp with accounts and SQLite

[Download this repository as a ZIP](https://github.com/fernando-bravox/-Vue_Foro_B_Socketio_Mongodb/archive/refs/heads/main.zip). Extract it, open a terminal at the repository root and use Node.js 24. This edition uses built-in Node modules and the bundled browser client.

```sh
node platform/server.mjs
```

Open http://127.0.0.1:4110 and create an account. Choose a username with 3–32 letters, numbers, periods, underscores or hyphens and a unique password of 12–128 characters. Use sample data. Each account gets an isolated workspace, JSON export, password changes and up to five earlier versions. Signing out or changing your password ends the previous session. There is no email recovery.

- [Database schema](platform/schema.sql) runs on startup. SQLite stores users, expiring sessions, workspace documents and snapshots in `platform/data/forum.sqlite`. The database and backups are ignored by Git. Keep the entire data directory private and persistent across upgrades.
- `node platform/check.mjs` runs an isolated account and recovery test. `node platform/backup.mjs` creates a private database copy in the data directory. Stop the server and preserve the current data folder before restoring a backup into a fresh folder as `forum.sqlite`.
- The default server listens on loopback. For your own host configure `DATA_DIR`, `HOST`, `PORT` and `PUBLIC_ORIGIN` (the exact browser origin without a trailing slash). Use HTTPS behind a reverse proxy that preserves the Host header. Set `REGISTRATION=closed` to disable new registrations.
- This personal edition saves client-managed records as versioned JSON. It does not authorize real transactions, verify business data independently or share records between users. Keep it separate from the original stack below.

**En español** · Descarga y descomprime el ZIP completo. Con Node.js 24, ejecuta `node platform/server.mjs` en la carpeta principal y abre http://127.0.0.1:4110. El servidor crea la base de datos automáticamente. Para conservar tus cuentas y registros al actualizar, guarda la carpeta `platform/data` en privado.

The portfolio link offers device-only accounts and a temporary guest session. Clearing site storage removes local accounts. The downloadable SQLite edition has separate accounts. Opening the standalone HTML directly skips the account portal.


## English

Open `showcase/index.html` directly in a browser. Use EN or ES to change languages. This standalone web edition uses fictional data and stores changes locally. The original Vue client uses Socket.IO. The web application keeps posts in one browser and does not send messages to a server.

## Español

Publica un tema, busca conversaciones y vota por las publicaciones más útiles. Abre `showcase/index.html` en el navegador. La versión web utiliza datos ficticios, conserva los cambios en el dispositivo y funciona sin conexión al servidor original.
