# ansible-role-caddy

Rôles Ansible réutilisables pour installer et configurer un reverse proxy
Caddy natif sur une VM Debian dédiée.

Le dépôt vise de petites infrastructures (une dizaine de VM) dont les
publications évoluent rarement. Il s'appuie uniquement sur les fonctionnalités
natives de Caddy, d'Ansible, de Jinja2 et de systemd.

## Rôles

| Rôle | Responsabilité |
|---|---|
| [`caddy_install`](roles/caddy_install/README.md) | Dépôt APT officiel, paquet, service systemd, configuration initiale minimale, répertoire des journaux, mises à jour sur demande. |
| [`caddy_configure`](roles/caddy_configure/README.md) | Lecture et contrôle des fiches de publication, génération du Caddyfile complet, validation, déploiement, reload et rollback. |

Le modèle des fiches de publication est décrit dans
[docs/publications.md](docs/publications.md). Les fiches de référence, fictives,
se trouvent dans [examples/](examples/).

## État de qualification

Les deux rôles ont été qualifiés (SIMPL-05) sur une VM Debian 13 temporaire,
avec ansible-core 2.20.1 et Caddy 2.11.8 et 2.11.9, au moyen de certificats
TLS locaux. Les dix scénarios de qualification ont été validés dans leur
périmètre expérimental.

L'obtention de certificats publics ACME n'est pas encore qualifiée : elle le
sera lors du premier déploiement réel (SIMPL-06). Le bilan, les observations et
les limites figurent dans [docs/qualification.md](docs/qualification.md).

## Prérequis

- Contrôleur : ansible-core 2.15 ou ultérieur. Seule la version 2.20.1 a été
  qualifiée. Aucune collection supplémentaire n'est requise.
- Cible : VM Debian (12 ou ultérieure ; seule Debian 13 a été qualifiée)
  accessible en SSH, avec élévation de privilèges (`become`) et accès HTTPS au
  dépôt `dl.cloudsmith.io`.
- Pour l'obtention des certificats publics : enregistrements DNS des domaines
  pointant vers le proxy et ports 80 et 443 joignables depuis Internet. DNS,
  pare-feu, WireGuard et routage relèvent de l'infrastructure consommatrice.

## Utilisation depuis un dépôt de déploiement

Deux types de dépôts sont distingués :

| Dépôt | Visibilité | Contenu |
|---|---|---|
| `ansible-role-caddy` (ce dépôt) | Public | Rôles génériques, exemples fictifs, documentation, bilan de qualification, licence. Aucune fiche réelle, aucun inventaire réel, aucun secret. |
| Dépôt de déploiement, un par infrastructure | Privé | Inventaire Ansible non secret, fiches de publication, playbooks, déclaration de la dépendance vers les rôles génériques, documentation opérationnelle propre à l'environnement. |

Les fiches de publication et les inventaires non secrets sont versionnés dans
le dépôt de déploiement privé, qui conserve ainsi l'historique de la
configuration de chaque environnement. Les secrets ne sont jamais enregistrés
en clair dans Git, y compris dans un dépôt privé. Le `.gitignore` de ce dépôt
générique exclut les répertoires `inventory/` et `publications/` pour éviter
d'y versionner des données réelles par erreur.

Exemple d'organisation, les deux dépôts étant clonés côte à côte. La structure
et les noms définitifs des dépôts de déploiement seront arrêtés lors de leur
création.

```text
ansible-role-caddy/          # dépôt générique public
deploiement-exemple/         # dépôt de déploiement privé d'une infrastructure
├── ansible.cfg
├── inventory/
│   └── hosts.yml
├── publications/
│   ├── www.yml
│   └── cloud.yml
├── install.yml
└── configure.yml
```

Le dépôt de déploiement référence les rôles par `roles_path` dans son
`ansible.cfg` (chemin relatif résolu depuis l'emplacement du fichier) :

```ini
[defaults]
roles_path = ../ansible-role-caddy/roles
inventory = inventory/hosts.yml
```

La variable d'environnement `ANSIBLE_ROLES_PATH` est une alternative.

### Playbook d'installation

```yaml
---
- name: Installer Caddy
  hosts: caddy
  become: true
  roles:
    - role: caddy_install
```

### Playbook de configuration

```yaml
---
- name: Configurer Caddy
  hosts: caddy
  become: true
  vars:
    caddy_publications_dir: "{{ playbook_dir }}/publications"
    caddy_acme_email: admin@example.org
  roles:
    - role: caddy_configure
```

Un seul playbook de configuration couvre l'ensemble des publications d'un
proxy. Ne pas lancer deux convergences simultanées sur le même proxy.

```sh
ansible-playbook install.yml
ansible-playbook configure.yml
```

## Versions de Caddy

Caddy est installé depuis le dépôt APT officiel. Sans précision, la première
installation prend la dernière version stable, puis les convergences
ordinaires ne mettent jamais le paquet à jour. Une version peut être imposée
par `caddy_version` (mise à jour ou rétrogradation) ; une mise à jour vers la
dernière version se demande explicitement par `-e caddy_upgrade=true`. La
version imposée est prioritaire. Aucun verrou APT permanent n'est posé. Détails :
[roles/caddy_install/README.md](roles/caddy_install/README.md#versions-et-mises-à-jour).

## Principes et exclusions

- Installation native par paquet Debian, sans Docker.
- Un seul Caddyfile, entièrement généré par Ansible et Jinja2.
- Fiches YAML lues sur le contrôleur, jamais copiées sur le proxy.
- Pas d'inventaire central des backends, ni de script Python, ni de schéma
  JSON.
- Hors périmètre : haute disponibilité, load balancing, CA interne, HTTPS vers
  les backends, gestion des environnements, pare-feu, DNS, WireGuard.

## Licence

Ce dépôt est distribué sous licence GNU Affero General Public License,
version 3 (identifiant SPDX `AGPL-3.0-only`). Le texte intégral figure dans le
fichier [LICENSE](LICENSE).
