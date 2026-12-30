# PEEA Platform · Un billet, une seule entrée

**Étude de cas DevSecOps sur Azure** · Laboratoire indépendant · Décembre 2026

Deux agents scannent le même billet à des portes différentes. Le premier passage doit être enregistré une seule fois. Le superviseur doit pouvoir consulter les entrées et les refus sans modifier les billets.

J’ai déployé deux applications dans Azure Container Apps. **Gate** valide le passage et inscrit le scan. **Dashboard** lit les compteurs dans PostgreSQL avec des droits restreints. Une contrainte d’unicité sur le billet protège l’enregistrement des entrées en cas de demandes concurrentes.

[Lire la fiche de deux pages (PDF)](PEEA-Platform-Azure.pdf) · [Examiner les exercices et leurs limites](RESULTATS.md)

## Un billet présenté à deux portes

Le 28 décembre 2026, j’ai validé le billet Médias à la porte A, puis présenté le même code à la porte B. Gate a refusé la seconde entrée. Le tableau de bord a enregistré **un doublon de plus et toujours trois entrées** sur le lot.

| Porte A · Première présentation | Porte B · Nouvelle tentative |
| :---: | :---: |
| ![Gate autorise le passage en A et affiche trois entrées](captures/autorisation.png) | ![Gate signale un billet déjà utilisé en B et affiche toujours trois entrées](captures/doublon.png) |

[Voir le déroulé, les compteurs avant et après et le relevé Azure Monitor](PREUVES.md)

## Architecture et accès

![Accès temporaire aux applications internes Gate et Dashboard et flux vers PostgreSQL 16](architecture.svg)

Le chemin orange sert à la démonstration. Un tunnel SSH limité à une adresse source et un relais HTTPS donnent accès aux applications internes. La machine virtuelle et le relais sont retirés après la session.

Les flux verts relient les applications à PostgreSQL 16 avec DNS privé et TLS. L’accès public à la base est désactivé. Les coffres Azure Key Vault et le registre d’images conservent leurs points d’accès réseau publics. Chaque application dispose de sa propre identité managée et d’un coffre distinct.

## Ce que j’ai testé

| Situation | Contrôle effectué | Résultat observé |
| --- | --- | --- |
| Série de refus d’accès | Comparer les journaux HTTP, la métrique et les courriels | Alerte déclenchée puis résolue, deux courriels reçus |
| Retour à une version précédente | Vérifier les deux applications en HTTPS privé à chaque changement | Trois tests réussis, après déploiement, retour arrière et redéploiement |
| Erreur logique simulée en base | Restaurer à un instant choisi et comparer les témoins et les données | Témoin antérieur retrouvé, témoin suivant absent, trois tables métier identiques |

**Point à améliorer.** L’opération de création du serveur restauré a pris environ 9 min 19 s. La validation SQL a eu lieu le lendemain. L’objectif de reprise de la base en 60 minutes reste à démontrer.

## De la revue de code au déploiement

- **Intégration continue.** GitHub Actions lance les tests Python et Terraform, Bandit et Gitleaks. Chaque image dispose d’un inventaire CycloneDX. Trivy bloque la livraison sur les résultats HIGH et CRITICAL.
- **Publication.** L’environnement GitHub de publication est limité à la branche principale. La fédération OIDC donne à une identité dédiée le rôle de publication sur le registre Azure Container Registry du laboratoire.
- **Déploiement.** L’opérateur examine le plan Terraform et confirme le changement des images identifiées par leur empreinte. Les deux applications changent de révision indépendamment. Une sonde privée vérifie ensuite les accès et les compteurs.

Le contrôle final du 27 décembre 2026 a retrouvé **34 ressources Terraform inchangées** et quatre règles d’alerte actives.

## Périmètre

Ce laboratoire indépendant utilise des données de démonstration, sans compte ni donnée réelle du PEEA. Ce dossier présente une synthèse des essais. Le code d’exploitation, les configurations du laboratoire et les journaux bruts restent privés.

Pour consulter la [fiche HTML](etude.html) hors ligne, conserver le schéma SVG dans le même dossier.
