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

## Prérequis

- Contrôleur : ansible-core 2.15 ou ultérieur (vérifications locales
  effectuées avec 2.20). Aucune collection
  supplémentaire n'est requise.
- Cible : VM Debian (12 ou ultérieure) accessible en SSH, avec élévation de
  privilèges (`become`) et accès HTTPS au dépôt `dl.cloudsmith.io`.
- Pour l'obtention des certificats publics : enregistrements DNS des domaines
  pointant vers le proxy et ports 80 et 443 joignables depuis Internet. DNS,
  pare-feu, WireGuard et routage relèvent de l'infrastructure consommatrice.

## Utilisation depuis un dépôt de déploiement

Ce dépôt est générique : il ne contient ni inventaire, ni adresse réelle, ni
secret. Chaque infrastructure dispose de son propre dépôt de déploiement, qui
contient son inventaire et ses fiches de publication. Ces fichiers
opérationnels restent hors de ce dépôt et doivent être sauvegardés
indépendamment.

Organisation conseillée, les deux dépôts étant clonés côte à côte :

```text
ansible-role-caddy/          # ce dépôt
deploiement-exemple/         # dépôt de déploiement d'une infrastructure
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

## Principes et exclusions

- Installation native par paquet Debian, sans Docker.
- Un seul Caddyfile, entièrement généré par Ansible et Jinja2.
- Fiches YAML lues sur le contrôleur, jamais copiées sur le proxy.
- Pas d'inventaire central des backends, ni de script Python, ni de schéma
  JSON.
- Hors périmètre : haute disponibilité, load balancing, CA interne, HTTPS vers
  les backends, gestion des environnements, pare-feu, DNS, WireGuard.
