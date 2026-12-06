# Rôle caddy_install

Installe Caddy nativement sur Debian depuis le dépôt APT officiel et le gère
avec systemd. La configuration des publications relève du rôle
[`caddy_configure`](../caddy_configure/README.md).

## Prérequis

- Cible Debian 12 ou ultérieure, faits Ansible collectés (`gather_facts`
  activé, comportement par défaut).
- Élévation de privilèges (`become: true`).
- Accès HTTPS sortant vers `dl.cloudsmith.io`.

## Variables

| Variable | Défaut | Rôle |
|---|---|---|
| `caddy_version` | `""` | Version exacte du paquet (ex. `"2.10.2"`). Vide : dernière version disponible à la première installation, puis aucun changement. |
| `caddy_upgrade` | `false` | Mise à jour vers la dernière version du dépôt. Ignorée si `caddy_version` est renseignée. |

## Installation

Le rôle exécute, dans l'ordre :

1. Installation de `ca-certificates`.
2. Téléchargement de la clé de signature dans
   `/etc/apt/keyrings/caddy-stable.asc`.
3. Déclaration du dépôt au format deb822 dans
   `/etc/apt/sources.list.d/caddy-stable.sources`, restreint à cette clé par
   `Signed-By`.
4. Installation du paquet `caddy`. Le paquet crée le compte de service `caddy`,
   l'unité systemd `caddy.service` et les chemins standards.
5. Première installation uniquement : remplacement de la configuration par
   défaut du paquet par une configuration minimale validée par
   `caddy validate`, puis redémarrage du service.
6. Création de `/var/log/caddy` (`caddy:caddy`, `0750`).
7. Activation du service au démarrage et démarrage s'il est arrêté.

La configuration initiale ne publie aucun domaine et limite l'API
d'administration à `localhost:2019` :

```caddyfile
{
	admin localhost:2019
}
```

Le rôle est idempotent : une réexécution sans changement de variables ne
modifie rien. La clé n'est téléchargée qu'en son absence.

## Versions et mises à jour

| Situation | Comportement |
|---|---|
| Première installation, `caddy_version` vide | Dernière version stable du dépôt. |
| Convergence ordinaire | Aucune mise à jour du paquet ni du cache APT. |
| `caddy_version: "X.Y.Z"` | Installe cette version, par mise à jour ou rétrogradation. |
| `-e caddy_upgrade=true` | Met à jour vers la dernière version du dépôt. |

Exemple de mise à jour ponctuelle :

```sh
ansible-playbook install.yml -e caddy_upgrade=true
```

Le format exact des versions disponibles s'obtient sur la cible avec
`apt-cache madison caddy`. Lors d'une mise à jour, le paquet redémarre
lui-même le service selon ses scripts de maintenance. Le rôle ne pose pas de
verrou `apt-mark hold` : une commande `apt upgrade` manuelle sur la VM mettrait
Caddy à jour. Par défaut, `unattended-upgrades` ne traite pas ce dépôt
tiers.

## Certificats

Caddy obtient et renouvelle lui-même les certificats publics (HTTPS
automatique). Aucun mécanisme spécifique n'est ajouté et aucune CA interne
n'est configurée. Les certificats et l'état ACME restent dans le stockage
standard du service : `/var/lib/caddy/.local/share/caddy`. Le rôle ne modifie
jamais ce répertoire.

L'adresse email ACME (`caddy_acme_email`) est déclarée par le rôle
`caddy_configure`, qui génère le Caddyfile définitif. La configuration
initiale ne publiant aucun domaine, elle n'en a pas besoin.

## Journalisation

Le rôle prépare `/var/log/caddy`, inscriptible par le compte `caddy`. Les
directives de journalisation (fichiers `caddy.log` et `access.log`, format
JSON, rotation native) sont générées par `caddy_configure`. Jusqu'à la
première exécution de `caddy_configure`, Caddy journalise dans le journal
systemd (`journalctl -u caddy`).

## Installation existante

- Un Caddyfile présent avant l'installation du paquet n'est jamais remplacé,
  ni lors d'une réexécution, ni lors d'une mise à jour. Le module `apt`
  conserve par défaut les fichiers de configuration modifiés (`--force-confold`).
- Les certificats et l'état ACME existants sont conservés.
- La configuration initiale est déposée seulement si `/etc/caddy/Caddyfile`
  n'existait pas avant l'installation du paquet. Si une première exécution est
  interrompue entre l'installation du paquet et ce dépôt, la configuration
  par défaut du paquet (site `:80` statique) reste en place. Il faut alors
  exécuter `caddy_configure`, ou supprimer le fichier et relancer le rôle.
- Lors d'une première installation, le paquet démarre Caddy avec sa
  configuration par défaut (port 80) pendant quelques secondes, jusqu'au
  redémarrage sur la configuration initiale.
