# Fiches de publication

Une fiche YAML autonome décrit un domaine public. Le rôle
[`caddy_configure`](../roles/caddy_configure/README.md) lit toutes les fiches
d'un répertoire et génère un bloc de site par fiche dans l'unique Caddyfile.

Les fiches réelles appartiennent au dépôt de déploiement privé de chaque
infrastructure, où elles sont versionnées. Elles ne figurent jamais dans ce
dépôt générique public. Les fiches de [examples/](../examples/) sont fictives
(`example.org`, `192.0.2.0/24`) et servent de référence et de base de tests.

## Modèle

```yaml
---
domain: application.example.org   # domaine public
backend:                          # backend par défaut (obligatoire)
  host: 192.0.2.10
  port: 8080
ports:                            # ports HTTPS publics
  - 443
  - 8448
routes:                           # routes spécifiques
  - path: /app/*
    strip_prefix: true
    backend:
      host: 192.0.2.11
      port: 8080
redirects:                        # redirections
  - path: /.well-known/carddav
    target: /remote.php/dav/
    status_code: 301
```

| Champ | Type | Obligatoire | Défaut | Valeurs autorisées |
|---|---|---|---|---|
| `domain` | chaîne | oui | — | Nom DNS complet, en minuscules, sans joker. Unique parmi les fiches. |
| `backend.host` | chaîne | oui | — | Adresse IPv4 ou nom DNS en minuscules. |
| `backend.port` | entier | oui | — | 1 à 65535. |
| `ports` | liste d'entiers | non | `[443]` | Liste non vide de ports distincts de 1 à 65535, 80 exclu. |
| `routes` | liste | non | `[]` | — |
| `routes[].path` | chaîne | si route | — | Commence par `/`, sans espace, accolade ni guillemet. Unique dans la fiche. |
| `routes[].backend.host` | chaîne | si route | — | Comme `backend.host`. |
| `routes[].backend.port` | entier | si route | — | Comme `backend.port`. |
| `routes[].strip_prefix` | booléen | non | `false` | `true` ou `false`. |
| `redirects` | liste | non | `[]` | — |
| `redirects[].path` | chaîne | si redirection | — | Comme `routes[].path`. Unique dans la fiche. |
| `redirects[].target` | chaîne | si redirection | — | Chemin ou URL, sans espace, accolade ni guillemet. |
| `redirects[].status_code` | entier | si redirection | — | 301, 302, 303, 307 ou 308. |

Tout autre champ est refusé, afin de détecter les fautes de frappe.

## Comportement

- **Frontal** : HTTPS automatique avec certificats publics obtenus par Caddy.
  Le port 443 correspond à l'adresse de site `domaine`, qui inclut la
  redirection HTTP vers HTTPS sur le port 80. Chaque autre port produit une
  adresse `domaine:port`, servie en HTTPS avec le même certificat.
- **Backends** : connexions en HTTP. `reverse_proxy` transmet les en-têtes
  `X-Forwarded-For`, `X-Forwarded-Proto` et `X-Forwarded-Host`, et prend en
  charge les WebSockets nativement.
- **Ports supplémentaires** : toutes les adresses d'une fiche partagent le même
  bloc de site, donc les mêmes redirections, routes et backend par défaut.
- **Journal des requêtes** : chaque site importe le snippet `(access_log)`.

### Priorité

1. **Redirections** : directives `redir`. L'ordre natif des directives de
   Caddy place `redir` avant `handle`, et `redir` termine le traitement de la
   requête.
2. **Routes spécifiques** : un bloc `handle <path>` par route. Les blocs
   `handle` sont mutuellement exclusifs, et Caddy les trie selon la
   spécificité du chemin, le plus long d'abord.
3. **Backend par défaut** : bloc `handle` sans chemin, toujours trié en
   dernier par Caddy.

`strip_prefix: true` ajoute `uri strip_prefix` dans le bloc `handle` de la
route. Le préfixe retiré correspond au chemin privé de son `*` final et du `/`
qui le précède : `/app/*` retire `/app`, et `/app/index.html` devient
`/index.html`. C'est l'équivalent exact de `handle_path`. Ce choix évite de
mélanger des directives `handle` et `handle_path` dans un même site : Caddy
trie d'abord par nom de directive, et un bloc `handle` sans chemin pourrait
alors précéder un `handle_path`. Avec la seule directive `handle`, la priorité
repose entièrement sur le tri natif de Caddy.

Les correspondances de chemin suivent les règles natives de Caddy. `/app/*`
couvre `/app/` et tout ce qui suit, mais pas `/app` seul. Une redirection sur
`/.well-known/carddav` ne couvre que ce chemin exact.

## Contrôles

Avant toute génération, le rôle vérifie au moyen d'`ansible.builtin.assert` :

- l'existence du répertoire et la présence d'au moins une fiche `*.yml` ou
  `*.yaml` ;
- la syntaxe YAML de chaque fiche, qui doit contenir un dictionnaire ;
- la présence des champs obligatoires et l'absence de champ inconnu ;
- les types et les valeurs autorisées décrits dans le tableau ci-dessus ;
- l'unicité des domaines entre fiches, ainsi que des chemins de routes et de
  redirections dans une même fiche.

La validation finale du Caddyfile généré relève de `caddy validate`.

## Cas d'utilisation

Les Caddyfiles ci-dessous montrent le bloc de site généré pour chaque fiche.
Les options globales et le snippet `(access_log)`, communs à toutes les
publications, sont décrits dans le
[README du rôle](../roles/caddy_configure/README.md#génération-du-caddyfile).

### Site web simple

Fiche : [examples/website-simple.yml](../examples/website-simple.yml).

Champs utilisés : `domain` et `backend`. Toutes les requêtes HTTPS de
`www.example.org` sont transmises à `192.0.2.10:8080`.

```caddyfile
www.example.org {
	import access_log

	handle {
		reverse_proxy 192.0.2.10:8080
	}
}
```

### Site web avec plusieurs backends

Fiche :
[examples/website-multiple-backends.yml](../examples/website-multiple-backends.yml).

Champs utilisés : `domain`, `backend` et `routes`.

| Requête | Backend | Chemin transmis |
|---|---|---|
| `/app/page` | `192.0.2.11:8080` | `/page` (préfixe retiré) |
| `/api/v1/items` | `192.0.2.12:8000` | `/api/v1/items` (inchangé) |
| `/`, `/app`, toute autre requête | `192.0.2.10:8080` | inchangé |

```caddyfile
application.example.org {
	import access_log

	handle /app/* {
		uri strip_prefix /app
		reverse_proxy 192.0.2.11:8080
	}

	handle /api/* {
		reverse_proxy 192.0.2.12:8000
	}

	handle {
		reverse_proxy 192.0.2.10:8080
	}
}
```

### Nextcloud avec redirections

Fiche : [examples/nextcloud.yml](../examples/nextcloud.yml).

Champs utilisés : `domain`, `backend` et `redirects`. Les chemins de découverte
CardDAV et CalDAV reçoivent une redirection permanente (301) vers
`/remote.php/dav/`, avant toute transmission au backend. Les autres requêtes
sont transmises à `192.0.2.20:8080`. La configuration de Nextcloud elle-même
(proxys de confiance, `overwriteprotocol`, etc.) reste hors du périmètre de ce
dépôt.

```caddyfile
cloud.example.org {
	import access_log
	redir /.well-known/carddav /remote.php/dav/ 301
	redir /.well-known/caldav /remote.php/dav/ 301

	handle {
		reverse_proxy 192.0.2.20:8080
	}
}
```

### Matrix avec plusieurs ports HTTPS

Fiche : [examples/matrix.yml](../examples/matrix.yml).

Champs utilisés : `domain`, `backend` et `ports`. Le domaine est servi en HTTPS
sur 443 pour les clients et sur 8448 pour la fédération, avec le même
certificat. Les deux ports transmettent au backend HTTP `192.0.2.30:8008`.
L'ouverture du port 8448 sur le pare-feu relève de l'infrastructure.

```caddyfile
matrix.example.org, matrix.example.org:8448 {
	import access_log

	handle {
		reverse_proxy 192.0.2.30:8008
	}
}
```
