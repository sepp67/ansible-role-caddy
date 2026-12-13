# Bilan de qualification (SIMPL-05)

Ce document résume la qualification des rôles `caddy_install` et
`caddy_configure`, ainsi que la consolidation qui l'a suivie (SIMPL-05.6).

Les résultats de la campagne (sections 2 à 4) ont été obtenus et communiqués
par l'opérateur humain. Les contrôles exécutés pendant la consolidation sont
présentés séparément, en section 6.

## 1. Périmètre

La campagne visait à vérifier, sur une VM temporaire et avec des données
fictives :

- l'installation native de Caddy et la gestion de ses versions ;
- la génération, la validation et le déploiement du Caddyfile à partir des
  fiches de publication ;
- l'idempotence des deux rôles ;
- le refus des fiches et des configurations invalides ;
- le rollback après un échec réel du rechargement ;
- la journalisation et la rotation des journaux.

L'obtention de certificats publics ACME ne fait pas partie de cette campagne.

## 2. Environnement

| Élément | Valeur |
|---|---|
| Cible | VM Debian 13 dédiée et temporaire |
| Contrôleur | ansible-core 2.20.1 |
| Caddy | 2.11.8 et 2.11.9, depuis le dépôt APT officiel |
| Certificats | Autorité locale de Caddy (`local_certs`) |
| Backends | Serveurs HTTP temporaires |
| Publications | Domaines et fiches fictifs |
| Déploiement | Dépôt de déploiement de laboratoire distinct, non publié |

Les certificats locaux ont été activés par une adaptation temporaire du
template, limitée à la branche locale `qualification-local` (ajout de
`local_certs` dans les options globales). Cette adaptation n'est pas intégrée
à la branche principale : le template générique reste destiné aux
certificats publics ACME.

## 3. Résultats des scénarios

| Référence | Scénario | Résultat |
|---|---|---|
| QUAL-01 | Installation initiale de Caddy | Validé |
| QUAL-02 | Idempotence de la configuration | Validé |
| QUAL-03 | Modification d'une publication | Validé |
| QUAL-04 | Suppression d'une publication | Validé |
| QUAL-05 | Rejet d'une fiche YAML invalide | Validé |
| QUAL-06 | Rejet d'un Caddyfile invalide | Validé |
| QUAL-07 | Rollback après échec réel du rechargement | Validé |
| QUAL-08 | Rotation, compression et rétention en nombre des journaux | Validé |
| QUAL-09 | Gestion d'une version imposée | Validé |
| QUAL-10 | Absence de mise à jour implicite et mise à jour explicite | Validé |

Constats significatifs :

- **Installation :** installation native de Caddy et démarrage par systemd.
- **Publication :** quatre domaines HTTPS fictifs et un port HTTPS
  supplémentaire (8448). Backends par défaut, routage vers plusieurs backends
  selon le chemin, suppression ou conservation du préfixe selon la fiche,
  redirections déclarées, redirection automatique de HTTP vers HTTPS. En fin
  de campagne, les cinq points d'accès HTTPS testés étaient opérationnels.
- **Idempotence :** idempotence des deux rôles et génération déterministe du
  Caddyfile. Dernières convergences :

  ```text
  caddy_install   : ok=10 changed=0 unreachable=0 failed=0 skipped=2 rescued=0 ignored=0
  caddy_configure : ok=12 changed=0 unreachable=0 failed=0 skipped=1 rescued=0 ignored=0
  ```

- **Modifications :** modification et suppression de publications appliquées
  sans redémarrage du processus Caddy.
- **Refus :** rejet d'une fiche contenant un port de backend invalide, et
  rejet d'un Caddyfile invalide avant remplacement de la configuration active.
- **Rollback :** restauration automatique de la configuration précédente après
  un échec réel du rechargement, provoqué par un conflit de port. Le statut
  d'échec Ansible est maintenu après un rollback réussi.
- **Journaux :** format JSON, rotation native, compression gzip et conservation
  de cinq archives par type de journal. 5 827 entrées JSON, réparties entre
  les journaux actifs et leurs archives, ont été analysées sans erreur.
- **Versions :**
  - rétrogradation explicite de 2.11.9 vers 2.11.8 ;
  - idempotence avec une version imposée ;
  - aucune mise à jour implicite alors qu'une version plus récente était
    disponible ;
  - mise à jour explicite de 2.11.8 vers 2.11.9.
- **Conservation :** le Caddyfile ainsi que les certificats racine et
  intermédiaire de l'autorité locale sont conservés lors des changements de
  version.

## 4. Observations et arbitrages

| Observation | Constat | Arbitrage définitif |
|---|---|---|
| OBS-01 | `caddy validate` signale un avertissement de formatage, dû notamment à une ligne vide superflue avant le bloc global. | Correction mineure du template : suppression de cette ligne. Pas de `caddy fmt` automatique. |
| OBS-02 | Caddy génère les certificats locaux mais ne peut pas installer son certificat racine dans le magasin de confiance du système, faute de privilèges. | Comportement natif conservé. Les choix de l'administrateur et la méthode `curl --cacert` sont documentés dans le [README de caddy_install](../roles/caddy_install/README.md#utilisation-de-certificats-tls-locaux). |
| OBS-03 | Les redirections automatiques HTTP vers HTTPS sont journalisées dans `caddy.log`, et non dans `access.log`. | Comportement natif conservé. La répartition est documentée dans le [README de caddy_configure](../roles/caddy_configure/README.md#génération-du-caddyfile). |
| OBS-04 | La première tentative de suppression d'une publication a échoué : la fiche n'avait pas été retirée du répertoire. Après correction de la procédure, la suppression de la publication et de son port spécifique a été constatée. | Erreur de procédure, aucun défaut du rôle. Clôture sans modification. |
| OBS-05 | Une sauvegarde redondante du Caddyfile est créée lors du rejet d'une configuration invalide. La configuration active n'est pas remplacée. | Comportement natif d'Ansible (`backup` avant `validate`) conservé et documenté. Pas de nettoyage automatique. |
| OBS-06 | Un rechargement ne suffit pas à appliquer de nouveaux paramètres de rotation aux journaux déjà ouverts ; un redémarrage les applique. | Redémarrage manuel documenté dans le [README de caddy_configure](../roles/caddy_configure/README.md#modification-des-paramètres-de-rotation). Pas de handler ni de détection automatique. |

## 5. Limites

Limites expérimentales :

- Les certificats publics ACME n'ont pas été qualifiés.
- La rétention temporelle de 168 heures est configurée, mais n'a pas été
  vérifiée sur une durée réelle de sept jours.
- L'installation d'une version imposée sur une VM vierge n'a pas été testée.
  La version imposée a été qualifiée par rétrogradation sur une installation
  existante.
- La continuité ininterrompue du service pendant un rollback n'a pas été
  mesurée. La restauration effective du service après rollback a été
  vérifiée.
- Les applications réelles (Nextcloud, Keycloak, Guacamole, Matrix) n'ont pas
  été déployées. Les tests ont utilisé des backends HTTP temporaires.
- Seuls Debian 13 et ansible-core 2.20.1 ont été utilisés.
- Les deux autres méthodes d'approbation du certificat racine local
  (adaptation des privilèges, installation manuelle dans le magasin de
  confiance) n'ont pas été testées.

Limites documentaires :

- Certaines preuves intermédiaires sont incomplètes : empreintes antérieures
  à certaines convergences, récapitulatif de la suppression effective d'une
  publication, certains contrôles HTTPS intermédiaires.

Limite de conception rappelée :

- Le rôle ne pose pas de verrou APT permanent. Une mise à jour réalisée hors
  du rôle peut modifier la version de Caddy.

## 6. Contrôles exécutés pendant la consolidation (SIMPL-05.6)

Contrôles statiques locaux, sans déploiement, réalisés par Claude sur le poste
de contrôle avec ansible-core 2.20.1 :

| Contrôle | Résultat |
|---|---|
| Chargement de tous les fichiers YAML du dépôt | Réussi |
| `ansible-playbook --syntax-check` sur un playbook par rôle | Réussi |
| Contrôle des quatre fiches d'exemple et rendu du template | Réussi : quatre blocs de site |
| Déterminisme : deux rendus successifs | Réussi : fichiers identiques |
| Sémantique de la correction OBS-01 : comparaison des rendus avant et après, hors commentaires et lignes vides | Réussi : directives identiques, seule la ligne vide est supprimée |
| Absence de `local_certs`, `tls internal` et `skip_install_trust` dans le template générique | Réussi |
| Concordance des blocs Caddyfile documentés avec le rendu réel | Réussi |
| `caddy fmt` et `caddy validate` | Non exécutés : binaire `caddy` absent du poste de contrôle |

La disparition de l'avertissement de formatage après la correction OBS-01
n'a donc pas été vérifiée avec Caddy.

## 7. Conclusion

Dans le périmètre testé, les deux rôles satisfont les dix scénarios de
qualification. Aucune observation n'a révélé de défaut nécessitant une
modification fonctionnelle, hormis la correction de formatage OBS-01. Les
autres observations relèvent du comportement natif de Caddy ou d'Ansible, ou
d'une erreur de procédure, et sont documentées.

La clôture de SIMPL-05 reste soumise à la validation humaine du présent
bilan, puis à l'enregistrement et à la publication du dépôt.

## 8. Éléments reportés à SIMPL-06

- Qualification de l'obtention et du renouvellement des certificats publics
  ACME sur l'infrastructure Ranrupt.
- Vérification, avec Caddy, de la disparition de l'avertissement de formatage
  après la correction OBS-01. Sur un proxy déjà configuré avec la version
  précédente du template, la première convergence produira un unique
  changement du Caddyfile (ligne vide supprimée) suivi d'un rechargement.
