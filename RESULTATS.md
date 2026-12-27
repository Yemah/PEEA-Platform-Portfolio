# Trois exercices d’exploitation sur Azure

[Présentation du projet](README.md) · [Fiche imprimable](PEEA-Platform-Azure.pdf)

Ces résultats proviennent d’un laboratoire sur données de démonstration. Les mesures décrivent les essais de décembre 2026.

## 1. Distinguer le trafic reçu de la valeur d’alerte

**23 décembre.** Une requête autorisée puis deux vagues de dix requêtes sans identifiants ont atteint Gate.

| Source | Observation |
| --- | --- |
| Journaux HTTP temporaires | 21 requêtes reçues, dont une réponse 200 et vingt réponses 401 |
| Métrique des requêtes sur tout l’essai | Les vingt réponses 401 ont été comptées. Le 200 initial manque. |
| Règle Azure Monitor | Valeur de 8 refus au déclenchement, pour un seuil de 5 en cinq minutes |
| Notifications | Courriel de déclenchement puis courriel de résolution reçus |

La valeur de 8 correspond à l’évaluation de la règle dans sa fenêtre de cinq minutes. Le total de 20 couvre les deux vagues. Certaines requêtes après démarrage à froid ont échappé au comptage. La cause reste indéterminée. Les journaux HTTP temporaires ont été retirés.

## 2. Prouver le retour arrière sur les deux applications

**26 décembre.** La promotion a changé uniquement les images de Gate et Dashboard. Les 32 autres ressources suivies par Terraform sont restées inchangées.

| Étape | Version attendue | Vérification HTTPS privée |
| --- | --- | --- |
| Déploiement | Paire d’images candidates | Réussie |
| Retour arrière | Paire d’images de référence | Réussie |
| Redéploiement | Empreintes identiques à celles du premier déploiement | Réussie |

Au dernier déploiement, Azure indiquait le succès de l’opération alors que la révision de Gate était encore en préparation. Le contrôle a attendu que les deux révisions soient prêtes. La sonde a ensuite vérifié la disponibilité, les refus sans clé, les accès autorisés et la concordance des compteurs.

Ces contrôles ponctuels laissent ouverte la question d’une interruption entre deux tests.

## 3. Restaurer au bon instant et contrôler la copie

**26 et 27 décembre.** Deux écritures témoins encadrent l’instant de restauration choisi. Les applications sont restées connectées au serveur source. La restauration a créé un serveur privé dans la même région.

| Élément contrôlé | Serveur source | Copie restaurée |
| --- | --- | --- |
| Témoin A avant le point choisi | Présent | Présent |
| Témoin B après le point choisi | Présent | Absent |
| Marqueur de l’incident simulé | Présent | Absent |
| Billets, entrées et scans | Référence | Comptages et lignes identiques pour les trois tables |

### Deux objectifs à évaluer séparément

- **Perte de données (RPO).** Le témoin A avait au plus 30 secondes au moment de l’incident simulé. Le critère de cinq minutes est satisfait pour ce témoin. Le dernier point effectivement restaurable à cet instant reste inconnu.
- **Délai de reprise de la base (RTO).** Environ 9 min 19 s se sont écoulées entre la demande et le succès de l’opération Azure. La borne indicative jusqu’à la fin du contrôle SQL atteint 14 h 20 min 54 s, attente comprise. L’objectif d’une heure reste à démontrer.

### Incident et enseignement

Les étiquettes de session étaient absentes de la copie. Le script a bloqué sa suppression. Le journal d’activité Azure et les témoins SQL ont permis d’identifier la copie existante. Après une interruption du nettoyage, le contrôle a vérifié la disparition de la copie sans réémettre la demande de suppression. Les tâches temporaires et le schéma témoin ont également été retirés.

Le prochain exercice devrait chronométrer séparément la création Azure, la première observation de disponibilité et la validation SQL dans une fenêtre continue. La bascule des applications et la reprise après une panne régionale restent à tester.
