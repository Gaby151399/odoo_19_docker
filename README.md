# Odoo 19 avec Docker Compose

Ce dépôt lance Odoo 19 et PostgreSQL 18 en local. Les ports publiés sont accessibles uniquement depuis la machine hôte.

## Premier démarrage

Installez Docker avec Docker Compose v2. Si vous utilisez Odoo Enterprise, placez les modules dans `/srv/odoo/enterprise` sur l’hôte Docker ou adaptez ce chemin dans `docker-compose.yml`.

Depuis la racine du dépôt, créez le fichier de configuration locale s’il manque.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Sous Linux ou macOS, utilisez `cp -n .env.example .env`.

Remplacez les deux mots de passe d’exemple dans `.env` par des secrets distincts. Conservez les valeurs existantes si vous réutilisez une installation. Le nom du projet Compose détermine les noms des volumes et PostgreSQL utilise les variables `POSTGRES_*` à l’initialisation du volume.

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

Ouvrez [Odoo](http://127.0.0.1:8069) pour créer votre base. Si vous modifiez `ODOO_PORT`, adaptez le port dans l’adresse.

**Mot de passe maître** — Compose transmet `ODOO_MASTER_PASSWORD` sous le nom `ODOO_ADMIN_PASSWD`. Le dépôt ne configure pas explicitement `admin_passwd` dans `config/odoo.conf`. Vérifiez le mot de passe maître dans le gestionnaire de bases Odoo avant de vous fier à cette variable.

## Modules et données

- `custom-addons/` accueille les modules personnalisés. Après un ajout, redémarrez Odoo puis actualisez la liste des applications en mode développeur.
- `config/odoo.conf` est monté en lecture seule et suivi par Git. Évitez d’y enregistrer des secrets.
- Les volumes `postgres18-data` et `odoo-data` conservent respectivement les données PostgreSQL et les fichiers Odoo.
- `backups/` est ignoré par Git. Aucune sauvegarde automatique n’est configurée.

## Commandes courantes

| Action | Commande |
| --- | --- |
| Suivre les journaux | `docker compose logs -f odoo db` |
| Redémarrer Odoo | `docker compose restart odoo` |
| Appliquer les changements de `.env` | `docker compose up -d` |
| Arrêter et conserver les volumes | `docker compose down` |

**Attention** — `docker compose down -v` supprime les volumes du projet, y compris les bases et les fichiers Odoo.
