# Rôle caddy_configure

Génère l'intégralité de `/etc/caddy/Caddyfile` à partir des fiches de
publication YAML. Le rôle valide puis déploie le fichier, recharge Caddy si la
configuration a changé et restaure la configuration précédente si le reload
échoue.

Le modèle des fiches et les Caddyfiles attendus sont décrits dans
[docs/publications.md](../../docs/publications.md).

## Prérequis

- Caddy installé et opérationnel, par exemple avec le rôle
  [`caddy_install`](../caddy_install/README.md) : binaire `caddy`, compte
  `caddy`, unité `caddy.service`, répertoire `/var/log/caddy`.
- Élévation de privilèges (`become: true`).
- Un répertoire de fiches sur le contrôleur Ansible.

## Variables

| Variable | Défaut | Rôle |
|---|---|---|
| `caddy_publications_dir` | `""` | Obligatoire. Chemin absolu, sur le contrôleur, du répertoire des fiches. Exemple : `"{{ playbook_dir }}/publications"`. |
| `caddy_acme_email` | `""` | Adresse email ACME (option globale `email`). Vide : option omise. |
| `caddy_log_runtime` | voir ci-dessous | Rotation du journal de fonctionnement `/var/log/caddy/caddy.log`. |
| `caddy_log_access` | voir ci-dessous | Rotation du journal des requêtes `/var/log/caddy/access.log`. |

```yaml
caddy_log_runtime:
  roll_size: 10MiB     # taille avant rotation
  roll_keep: 5         # nombre d'archives
  roll_keep_for: 168h  # durée maximale de conservation des archives
  compress: true       # compression gzip des archives
caddy_log_access:
  roll_size: 50MiB
  roll_keep: 5
  roll_keep_for: 168h
  compress: true
```

Une surcharge de `caddy_log_runtime` ou de `caddy_log_access` doit redéfinir
toutes les clés. Les chemins des journaux ne sont pas paramétrables.

Les variables `caddy_configure_*` sont internes au rôle.

## Chargement des fiches

Toutes les tâches de cette phase s'exécutent sur le contrôleur et ne modifient
pas la cible. Les fiches ne sont pas copiées sur le proxy.

1. `caddy_publications_dir` doit être un chemin absolu vers un répertoire
   existant.
2. Les fichiers `*.yml` et `*.yaml` du répertoire, hors sous-répertoires et
   fichiers cachés, sont triés par chemin. Au moins une fiche est exigée.
3. Chaque fiche est chargée. Une erreur de syntaxe YAML interrompt la
   convergence en désignant le fichier, la ligne et la colonne.
4. Des assertions `ansible.builtin.assert` contrôlent les champs
   obligatoires, les champs inconnus, les types, les valeurs autorisées et
   l'unicité des domaines. Le détail figure dans
   [docs/publications.md](../../docs/publications.md#contrôles).

Le moindre échec interrompt le rôle avant toute modification du Caddyfile
actif.

## Génération du Caddyfile

Le template `templates/Caddyfile.j2` produit un fichier unique contenant :

- les options globales : API d'administration limitée à `localhost:2019`,
  email ACME, journal de fonctionnement ;
- un snippet `(access_log)` importé par chaque site, pour que toutes les
  publications écrivent dans le même journal des requêtes ;
- un bloc de site par fiche, dans l'ordre des fichiers.

Journalisation générée :

```caddyfile
{
	admin localhost:2019
	email admin@example.org
	log {
		output file /var/log/caddy/caddy.log {
			roll_size 10MiB
			roll_keep 5
			roll_keep_for 168h
		}
		format json
	}
}

(access_log) {
	log {
		output file /var/log/caddy/access.log {
			roll_size 50MiB
			roll_keep 5
			roll_keep_for 168h
		}
		format json
	}
}
```

La compression des archives est le comportement par défaut de Caddy.
`compress: false` ajoute `roll_uncompressed`. Caddy convertit `roll_size` en
mébioctets et `roll_keep_for` en jours entiers (168h = 7 jours).

Répartition des événements, conforme au comportement natif de Caddy et
observée lors de la qualification :

| Événement | Journal |
|---|---|
| Démarrage, rechargement, erreurs, gestion des certificats (TLS, ACME) | `caddy.log` |
| Requêtes HTTPS traitées par les sites publiés | `access.log` |
| Redirections déclarées dans les fiches (`redirects`) | `access.log`, car elles sont traitées par les sites HTTPS |
| Redirections automatiques HTTP vers HTTPS générées par Caddy (port 80) | `caddy.log` |

Les redirections automatiques HTTP vers HTTPS ne passent pas par les sites
publiés et n'importent donc pas le snippet `(access_log)`. Ce comportement
natif est conservé.

Selon la documentation de Caddy, les en-têtes `Authorization`,
`Proxy-Authorization`, `Cookie` et `Set-Cookie` sont masqués par défaut dans
le journal des requêtes. Les chaînes de requête des URL sont en revanche
journalisées telles quelles.

### Modification des paramètres de rotation

Un rechargement de Caddy ne suffit pas à appliquer de nouveaux paramètres de
rotation (`caddy_log_runtime`, `caddy_log_access`) aux journaux déjà ouverts.
Lorsque ces paramètres sont modifiés, l'administrateur doit prévoir un
redémarrage manuel de Caddy après la convergence Ansible :

```bash
sudo systemctl restart caddy
```

Puis vérifier l'état du service :

```bash
sudo systemctl is-active caddy
```

Ce redémarrage est une opération de maintenance explicite et peut entraîner
une interruption temporaire du service. Le rôle ne le déclenche pas.

Les modifications ordinaires des publications restent appliquées par
rechargement automatique, sans redémarrage.

Le contenu généré est déterministe : il n'inclut ni horodatage ni donnée
variable.

## Validation

Le Caddyfile est déployé par `ansible.builtin.template` avec :

```yaml
validate: caddy validate --config %s --adapter caddyfile
```

La validation porte sur le fichier temporaire, avant tout remplacement. En cas
d'échec, le fichier actif reste inchangé et le service continue avec la
configuration en cours.

Avec `backup: true`, le module `template` crée sa sauvegarde avant d'exécuter
la validation. Un échec de validation peut donc laisser une sauvegarde
redondante `Caddyfile.*~` du fichier actif, identique à celui-ci. Ce
comportement natif d'Ansible est conservé. Ces sauvegardes peuvent être
supprimées manuellement.

La validation s'exécute en root, alors que le service tourne sous le compte
`caddy`. `caddy validate` ouvre les fichiers de journaux déclarés et les
créerait au nom de root s'ils n'existaient pas, ce qui empêcherait ensuite le
service d'y écrire. Le rôle crée donc `caddy.log` et `access.log` au nom de
`caddy:caddy` (`0640`) avant la validation, sans modifier leurs dates s'ils
existent déjà. La validation peut créer un répertoire de données Caddy propre
à root (`/root/.local/share/caddy`), sans effet sur le service.

## Idempotence et rechargement

Une convergence sans modification des fiches ni des variables ne change rien
et ne recharge pas Caddy. Si le Caddyfile change, Caddy est rechargé par
`systemctl reload caddy`, qui exécute `caddy reload` et applique la
configuration sans redémarrage du processus Caddy. Le rechargement est une tâche du même bloc,
pas un handler différé, afin que son échec déclenche le rollback.

## Rollback

`template` conserve une sauvegarde horodatée du fichier remplacé
(`/etc/caddy/Caddyfile.<pid>.<date>~`). La section `rescue` distingue quatre
issues, toutes signalées en échec :

| Situation | Action | Message |
|---|---|---|
| Génération ou validation en échec | Aucune : fichier actif inchangé. | « Le fichier actif … n'a pas été remplacé. » |
| Reload en échec, sauvegarde disponible | Restauration de la sauvegarde puis reload. | « ÉCHEC DU DÉPLOIEMENT … restaurée et rechargée avec succès. » |
| Reload en échec, restauration ou second reload en échec | Aucune autre action. | « ÉCHEC DU DÉPLOIEMENT ET ÉCHEC DU ROLLBACK … Intervention manuelle requise. » |
| Reload en échec sans fichier précédent | Aucune restauration possible. | « ÉCHEC DU DÉPLOIEMENT ET ROLLBACK IMPOSSIBLE … » |

Lorsque `caddy reload` échoue, Caddy conserve en mémoire la configuration en
cours. La restauration remet le fichier sur disque en cohérence avec elle.

Même lorsque le rollback réussit, la convergence Ansible se termine en échec :
le déploiement demandé n'a pas été appliqué. Ce comportement a été vérifié
lors de la qualification par un échec réel du reload, provoqué par un conflit
de port. La continuité ininterrompue du service pendant le rollback n'a pas
été mesurée.

## Limites opérationnelles

- Une validation réussie atteste seulement que Caddy accepte la configuration.
  Elle ne garantit ni la disponibilité des backends, ni l'obtention des
  certificats publics (DNS, joignabilité des ports 80 et 443, limites de
  l'autorité ACME). Les erreurs ACME apparaissent ensuite dans
  `/var/log/caddy/caddy.log`.
- Un reload réussi ne garantit pas non plus la disponibilité effective des
  services.
- Les sauvegardes `Caddyfile.*~` s'accumulent dans `/etc/caddy` à chaque
  changement, ainsi qu'après un échec de validation (voir
  [Validation](#validation)). Aucun nettoyage automatique n'est prévu.
- Une modification des paramètres de rotation des journaux nécessite un
  redémarrage manuel (voir
  [Modification des paramètres de rotation](#modification-des-paramètres-de-rotation)).
- Le rollback restaure le fichier précédent, pas les fichiers de journaux ni
  l'état ACME, qui ne sont pas modifiés par le rôle.
- Le rôle ne pose pas de verrou : ne pas lancer deux convergences
  simultanées sur un même proxy.
- Le Caddyfile est exclusivement géré par Ansible. Toute modification
  manuelle est écrasée à la convergence suivante.
