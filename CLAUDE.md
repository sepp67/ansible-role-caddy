# CLAUDE.md — ansible-role-caddy

## 1. Objectif et périmètre

Ce dépôt fournit deux rôles Ansible réutilisables pour installer et configurer un reverse proxy Caddy natif sur une VM Debian dédiée.

Le projet répond aux besoins de petites infrastructures comprenant environ dix VM, dont les publications évoluent rarement : sites web, applications à plusieurs backends, Nextcloud, Keycloak, Guacamole et Matrix.

Principes :

- Privilégier les fonctionnalités natives de Caddy, Ansible et systemd.
- Utiliser Ansible et Jinja2, sans moteur Python personnalisé ni représentation intermédiaire spécifique.
- Ne pas introduire de complexité sans besoin fonctionnel démontré.
- Ne pas développer de haute disponibilité, de load balancing, de PKI interne ou de gestion spécifique des environnements staging et production.
- Ne pas utiliser Docker pour Caddy.
- WireGuard, nftables, DNS et routage externe relèvent de l'infrastructure consommatrice.

Ce dépôt est indépendant de `repository-controler`. Ne pas importer son code ou sa gouvernance.

## 2. Architecture et responsabilités

Le dépôt contient deux rôles :

- `roles/caddy_install/` : installation native, configuration initiale, répertoires, permissions, service systemd et gestion des mises à jour de Caddy.
- `roles/caddy_configure/` : lecture des publications, contrôles, génération du Caddyfile complet, validation, déploiement, reload et rollback.

Les rôles sont indépendants des infrastructures consommatrices. Le rôle de configuration suppose une installation Caddy opérationnelle.

Chaque infrastructure dispose de son propre dépôt de déploiement, de son inventaire Ansible et de ses fiches de publication. Les chemins des publications sont fournis explicitement au rôle. Les fiches sont lues sur le contrôleur Ansible.

Les inventaires non secrets et les fiches de publication réelles sont versionnés dans le dépôt de déploiement privé de chaque infrastructure. Aucune fiche réelle, aucun inventaire réel, aucun inventaire central des backends, aucune adresse réelle ni aucun secret ne doit être intégré au dépôt générique public. Les secrets ne doivent jamais être enregistrés en clair dans Git, y compris dans les dépôts privés.

Le dépôt reste exclusivement local jusqu'à la qualification sur une VM temporaire. Sa publication distante relève d'une décision humaine avant le déploiement Ranrupt.

## 3. Modèle des fiches de publication (SIMPL-02)

Une fiche YAML autonome correspond à un domaine public. Le backend par défaut est obligatoire. Les backends sont déclarés directement par adresse IPv4 ou nom DNS et port HTTP.

Exemple de syntaxe :

```yaml
---
domain: application.example.org
backend:
  host: 192.0.2.10
  port: 8080
ports:
  - 443
  - 8448
routes:
  - path: /app/*
    strip_prefix: true
    backend:
      host: 192.0.2.11
      port: 8080
redirects:
  - path: /.well-known/carddav
    target: /remote.php/dav/
    status_code: 301
```

| Champ | Type | Obligatoire | Défaut |
|---|---|---|---|
| `domain` | chaîne | oui | — |
| `backend.host` | IPv4 ou DNS | oui | — |
| `backend.port` | entier | oui | — |
| `ports` | liste d'entiers | non | `[443]` |
| `routes` | liste | non | `[]` |
| `routes[].path` | chaîne | si route | — |
| `routes[].backend.host` | IPv4 ou DNS | si route | — |
| `routes[].backend.port` | entier | si route | — |
| `routes[].strip_prefix` | booléen | non | `false` |
| `redirects` | liste | non | `[]` |
| `redirects[].path` | chaîne | si redirection | — |
| `redirects[].target` | chaîne | si redirection | — |
| `redirects[].status_code` | entier | si redirection | — |

Le frontal utilise HTTPS automatique avec certificats publics. Les backends utilisent HTTP. Les ports HTTPS supplémentaires utilisent le même ensemble de routes et le même backend par défaut.

Priorité : redirections, routes spécifiques selon les règles natives de Caddy, puis backend par défaut. Utiliser `redir`, `handle`, `handle_path` et `reverse_proxy` selon les besoins. Ne pas écrire d'algorithme de routage. Le support WebSocket repose sur Caddy.

Un domaine sans backend, les pools de backends et HTTPS vers les backends sont hors périmètre.

Les quatre exemples versionnés et fictifs sont :

- `examples/website-simple.yml` : backend unique.
- `examples/website-multiple-backends.yml` : routes `/app/*` avec suppression du préfixe, `/api/*` sans suppression, backend par défaut.
- `examples/nextcloud.yml` : redirections CardDAV et CalDAV vers `/remote.php/dav/` avec statut 301.
- `examples/matrix.yml` : ports HTTPS 443 et 8448 vers un backend HTTP sur le port 8008.

`docs/publications.md` documente les champs, les valeurs par défaut, les exemples et les Caddyfiles attendus. Les exemples utilisent des domaines réservés et des adresses fictives (example.org, 192.0.2.0/24). Ils servent aussi de base aux tests.

## 4. Installation native et journalisation (SIMPL-03)

Installer Caddy nativement sur Debian et gérer son service avec systemd. L'installation doit être idempotente et ne pas écraser un Caddyfile existant lors d'une réexécution ou d'une mise à jour. Préserver les données de certificats et l'état ACME.

Utiliser les chemins standards du paquet et vérifier les permissions du compte de service. Ne pas exposer l'API d'administration sur le réseau.

Prévoir deux journaux persistants distincts :

- journal de fonctionnement, incluant les événements TLS et ACME ;
- journal des requêtes HTTP entrantes, activé pour chaque publication.

Privilégier la journalisation JSON et la rotation natives de Caddy. Ne pas journaliser volontairement les secrets ou les en-têtes d'authentification.

Les modalités suivantes constituent des propositions techniques à confirmer avant implémentation : dépôt APT officiel, politique de version du paquet, paramètres ACME, chemins exacts des journaux, permissions et paramètres de rotation. Ne pas présenter ces paramètres comme déjà validés. Vérifier également le comportement du paquet lors de la première installation.

## 5. Configuration, validation et rollback (SIMPL-04)

Le rôle `caddy_configure` régénère entièrement un seul Caddyfile, exclusivement géré par Ansible. Pas de fragments par service, de convergence ciblée ni de modification manuelle du fichier géré.

Un seul playbook de configuration suffit pour l'ensemble des publications d'un proxy.

Séquence attendue :

1. Vérifier que le répertoire des publications existe et contient au moins une fiche YAML. Sinon, échouer avant toute génération, modification ou reload du Caddyfile.
2. Charger les fiches dans un ordre déterministe et contrôler leur syntaxe, les champs obligatoires, leurs types, les valeurs autorisées et l'absence de domaines dupliqués. Utiliser les mécanismes natifs Ansible, notamment `assert`.
3. Générer le Caddyfile complet avec Jinja2, sans horodatage ni donnée volatile.
4. Utiliser `ansible.builtin.template` et sa validation native avec `caddy validate --config %s --adapter caddyfile` avant remplacement. Conserver une sauvegarde de la configuration précédente lorsqu'elle est remplacée.
5. Recharger Caddy uniquement si la configuration a changé, via systemd.
6. Si le reload échoue après remplacement, restaurer automatiquement la configuration précédente et tenter de la recharger. Signaler l'échec du déploiement même si le rollback réussit. Si la restauration ou le second reload échoue, signaler explicitement cet échec.

Vérifier la compatibilité des permissions de validation avec celles du service, l'existence d'une configuration précédente et les cas où aucun fichier de sauvegarde n'est produit. Ne pas annoncer un rollback réussi sans preuve.

Une configuration invalide ne doit pas remplacer le fichier actif. Une seconde convergence sans modification doit être idempotente. Ne pas confondre validation syntaxique, succès du reload et disponibilité effective des services ou des certificats.

Ne pas ajouter de moteur transactionnel, de journal d'audit personnalisé, de schéma JSON ou de système de verrouillage distribué. Ne pas exécuter deux convergences simultanées sur un même proxy.

## 6. Développement et qualification

Respecter les décisions validées SIMPL-01 à SIMPL-04 et le périmètre de la demande en cours. Les détails d'installation non encore validés sont signalés en section 4.

- Ne pas inventer de nouvelles exigences. En cas de contradiction, de décision structurante manquante ou de limitation technique, exposer le problème et demander un arbitrage ciblé.
- Choisir librement les détails ordinaires d'implémentation compatibles avec les décisions validées ; signaler les hypothèses significatives.
- Ne jamais exécuter `git commit`, `git push`, `git merge`, `git tag` ou `git clean`. Ne pas modifier les branches, les remotes ou l'historique Git sans autorisation explicite. Les opérations Git de publication restent humaines.
- Ne pas modifier ni déployer sur une infrastructure réelle sans autorisation explicite. Ne pas accéder aux proxies opérationnels pour les tests.
- Ne pas créer de documentation, de dépendance ou de mécanisme supplémentaire sans nécessité démontrée.
- Présenter les fichiers modifiés, les contrôles réellement exécutés, leurs résultats et les limites restantes. Ne pas déclarer un test réussi s'il n'a pas été exécuté.

Documentation permanente : `README.md`, `docs/publications.md`, `roles/caddy_install/README.md` et `roles/caddy_configure/README.md`, en plus du présent fichier de gouvernance.

La qualification SIMPL-05 se déroule sur une VM Debian temporaire et isolée du Tuxedo, avec des données fictives. Vérifier au minimum : installation native, les quatre modèles de publication, priorité des routes et redirections, ports spécifiques, idempotence, refus d'un répertoire absent ou sans fiches YAML, refus d'une configuration invalide sans remplacement du fichier actif, et rollback après échec du reload.

Ne pas réintroduire une CA interne dans le rôle pour faciliter les tests. Si les conditions DNS ou ACME empêchent certains tests, distinguer les contrôles locaux des contrôles nécessitant un domaine public et signaler les limites.

Après qualification et validation humaine : publication du dépôt distant, puis SIMPL-06 (Ranrupt), puis SIMPL-07 (migration Lavallée). Aucun déploiement réel n'est implicite dans une demande de développement.
