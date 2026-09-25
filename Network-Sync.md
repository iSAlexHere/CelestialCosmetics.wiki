# Network Sync (MySQL)

CelestialCosmetics can store everything in a shared **MySQL / MariaDB** database, so a player's cosmetics follow them across **every server on your network**: owned cosmetics, equipped looks, the vault, the Auction House, crate stock and winners, Limited Edition owners, pity counters and daily claims.

One server? Keep **SQLite** (the default). No setup needed.

## Configuration (`config.yml`)

```yaml
storage:
  type: mysql                # sqlite = local file | mysql = shared database
  file: cosmetics.db         # sqlite only
  mysql:
    host: 127.0.0.1
    port: 3306
    database: celestialcosmetics
    username: celestial
    password: 'your-password'
    properties: '?useSSL=false&characterEncoding=utf8&serverTimezone=UTC'
    pool-size: 10
```

`mariadb` is accepted as an alias of `mysql`.

## Setup

1. Create a database and a user:
   ```sql
   CREATE DATABASE celestialcosmetics CHARACTER SET utf8mb4;
   CREATE USER 'celestial'@'%' IDENTIFIED BY 'your-password';
   GRANT ALL PRIVILEGES ON celestialcosmetics.* TO 'celestial'@'%';
   FLUSH PRIVILEGES;
   ```
2. On **every** server, set `storage.type: mysql` and point it at the **same** database.
3. Keep the config files **identical** across servers: the database stores who owns what, the YAML files define what the cosmetics are.
4. Start the servers. Tables are created automatically.

## How it works

- A **HikariCP** connection pool is used. The driver and pool are downloaded by Paper's library loader on first start (internet needed once, cached afterwards).
- A player's data is saved on quit and loaded on join, so switching servers loads the latest state.
- **Global crate stock** is claimed with an atomic query, so a limited reward can't be won more times than allowed even if two servers open a crate at the same moment.

## Notes and limits

- **Currency isn't synced by this plugin.** Your economy plugin must be network-aware itself.
- **Announcements are per server.** A rare crate win is announced on the server where it happened.
- **Each server has its own web panel token.** Connect each server to the [Web Panel](Web-Panel) separately with its own `/cosmetics web token`. Don't copy the `web.token` between servers.
- On very fast proxy switches there is a small window between the save on one server and the load on the next; in practice it's rarely noticeable.

## Keeping configs the same everywhere

Because cosmetic **definitions** live in the YAML files, every server needs the same `cosmetics/` folder and `crates.yml`. Copy the folder to each server or use a templated deployment. If you copy `config.yml` as well, clear `web.token` on the copies so each server generates its own.

---

Next: [Cosmetic Types](Cosmetic-Types)
