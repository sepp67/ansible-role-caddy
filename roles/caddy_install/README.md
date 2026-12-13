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
| `caddy_version` | `""` | Version exacte du paquet (ex. `"2.11.8"`). Vide : dernière version disponible à la première installation, puis aucun changement. |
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
| Convergence ordinaire, `caddy_version` vide | Aucune mise à jour du paquet, même si une version plus récente est disponible. Le cache APT n'est pas rafraîchi. |
| `caddy_version: "X.Y.Z"` | Installe exactement cette version, par mise à jour ou par rétrogradation explicite. Le cache APT est rafraîchi à chaque convergence ; le paquet n'est pas modifié si la version est déjà installée. |
| `-e caddy_upgrade=true` | Met à jour vers la dernière version du dépôt. |
| `caddy_version` et `caddy_upgrade=true` | La version imposée est prioritaire : `caddy_upgrade` est ignorée. |

Exemples :

```sh
# Mise à jour ponctuelle vers la dernière version du dépôt
ansible-playbook install.yml -e caddy_upgrade=true

# Version imposée (mise à jour ou rétrogradation)
ansible-playbook install.yml -e caddy_version=2.11.8
```

Pour conserver durablement une version imposée, définir `caddy_version` dans
l'inventaire du dépôt de déploiement plutôt qu'en ligne de commande : une
convergence ultérieure sans cette variable conserve la version installée, sans
la mettre à jour.

Le format exact des versions disponibles s'obtient sur la cible avec
`apt-cache madison caddy`. Le Caddyfile et les certificats existants sont
conservés lors d'un changement de version.

Le rôle ne pose pas de verrou APT permanent (`apt-mark hold`) : une mise à
jour réalisée hors du rôle, par exemple un `apt upgrade` manuel sur la VM,
peut modifier la version de Caddy. Par défaut, `unattended-upgrades` ne traite
pas ce dépôt tiers.

## Certificats

Caddy obtient et renouvelle lui-même les certificats publics (HTTPS
automatique). Aucun mécanisme spécifique n'est ajouté et aucune CA interne
n'est configurée. Les certificats et l'état ACME restent dans le stockage
standard du service : `/var/lib/caddy/.local/share/caddy`. Le rôle ne modifie
jamais ce répertoire.

L'adresse email ACME (`caddy_acme_email`) est déclarée par le rôle
`caddy_configure`, qui génère le Caddyfile définitif. La configuration
initiale ne publiant aucun domaine, elle n'en a pas besoin.

L'obtention de certificats publics ACME n'a pas encore été qualifiée : voir
[docs/qualification.md](../../docs/qualification.md).

## Utilisation de certificats TLS locaux

Par défaut, le rôle est destiné à la publication de services utilisant des
certificats publics obtenus automatiquement par Caddy via ACME.

Dans un environnement utilisant une autorité de certification locale
(`local_certs` ou `tls internal`), Caddy peut générer ses certificats sans
privilèges supplémentaires.

En revanche, l'installation automatique du certificat racine dans le magasin
de confiance du système nécessite des permissions adaptées. Sous Debian, le
compte de service `caddy` ne dispose pas par défaut des privilèges nécessaires
à cette opération.

L'administrateur doit alors choisir entre :

- Accorder à Caddy les privilèges strictement nécessaires à l'installation du
  certificat racine.
- Installer manuellement le certificat racine dans les magasins de confiance
  concernés.
- Fournir explicitement le certificat racine aux clients, par exemple avec
  `curl --cacert`.

Le rôle Ansible ne modifie pas automatiquement les permissions du compte de
service et ne déploie pas l'autorité de certification locale sur les machines
clientes.

L'échec de l'installation automatique du certificat racine n'empêche pas Caddy
de générer et de présenter ses certificats HTTPS locaux.

### Exemple de vérification HTTPS sans modification du magasin de confiance

Cette méthode a été utilisée et validée lors de la campagne de qualification
SIMPL-05.

Depuis le poste client, récupérer le certificat racine public généré par
Caddy :

```bash
ssh vm-caddy-test \
    'sudo cat /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt' \
    > caddy-root.crt
```

Vérifier ensuite une publication HTTPS en fournissant explicitement le
certificat racine à `curl` :

```bash
curl -fsS --cacert caddy-root.crt \
    --resolve website.test:443:192.168.122.30 \
    https://website.test/
```

L'option `--resolve` permet de tester un domaine sans modifier la
configuration DNS du poste client.

Adapter le nom de la VM, le domaine et l'adresse IP à l'environnement
concerné. Ces valeurs proviennent du laboratoire de qualification.

Seul le certificat public `root.crt` doit être récupéré. Ne jamais copier ni
distribuer la clé privée de l'autorité de certification (`root.key`).

Cette méthode permet de vérifier la validité des certificats HTTPS sans
modifier les permissions du compte `caddy`, sans installer le certificat
racine dans le magasin de confiance du système et sans désactiver la
vérification TLS.

Les deux autres méthodes, fondées sur l'adaptation des privilèges ou
l'installation manuelle dans le magasin de confiance, n'ont pas été testées
durant la campagne SIMPL-05.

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
