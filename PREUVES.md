# Un billet, deux portes et une seule admission

[Retour au projet](README.md) · [Autres exercices sur Azure](RESULTATS.md)

J’ai exécuté ce scénario le **28 décembre 2026** sur les applications privées Gate et Dashboard avec quatre billets de test. Les captures sont recadrées pour exclure les données de connexion. Avant ce parcours, deux billets avaient servi, un restait disponible et le dernier avait été révoqué.

## 1. Le billet Médias est accepté à la porte A

L’agent présente le dernier billet disponible. Gate autorise le passage. Le total des admissions passe de deux à trois.

![Gate affiche « Entrée autorisée » pour la catégorie Médias, porte A](captures/entree.png)

## 2. Vérifier la dernière demande ou scanner à nouveau

| Vérification en A | Nouvelle validation en B |
| --- | --- |
| ![Gate signale une demande déjà traitée](captures/rejeu.png) | ![Gate refuse le billet déjà utilisé](captures/doublon.png) |
| Gate reconnaît le même identifiant de demande. Le compteur de scans reste inchangé. L’agent garde la porte fermée et appelle le responsable. | Le nouveau scan du même billet laisse une trace supplémentaire. La porte B refuse le passage. |

Le tableau de bord permet de vérifier ce qui a changé entre les deux relevés.

**Après l’admission en A** · 3 entrées, 3 doublons et 1 invalide.

![Compteurs avant le second scan](captures/initial.png)

**Après le refus en B** · 3 entrées, 4 doublons et 1 invalide.

![Un doublon supplémentaire et toujours trois entrées](captures/suivi.png)

## 3. Un billet révoqué ne donne plus accès

À la porte C, le billet Équipe révoqué avant usage produit un refus. Le nombre de révocations décrit le stock de billets. Le nombre de refus décrit des tentatives.

<img src="captures/invalide.png" alt="Gate refuse un billet invalide" width="510">

## 4. Bilan cumulé des essais

Les essais répétés expliquent la différence entre les relevés intermédiaires et le bilan de fin de séance.

- **4 billets émis** dont 3 utilisés et 1 révoqué avant utilisation.
- **11 scans enregistrés** dont 3 acceptés, 5 doublons et 3 invalides.
- Deux entrées en A et une en D. Les portes B et C ont enregistré uniquement des refus.

![Tableau de bord final et répartition par porte](captures/tableau.png)

## 5. Ce qu’Azure Monitor a mesuré

Le 28 décembre, de 12 h à 18 h, heure locale UTC+1, la métrique Requests de Gate affiche 21 réponses HTTP 200 et 3 réponses HTTP 401. Une consultation de compteur est aussi une requête HTTP. Un contrôle peut répondre 200 et refuser le billet. La période et les unités de mesure diffèrent du bilan cumulé des scans.

![Azure Monitor, requêtes de Gate par minute et par code HTTP](captures/azure.png)

**Portée du test.** Ces captures illustrent des contrôles successifs et le suivi des refus. Pour mesurer la capacité du dispositif en conditions d’événement, il reste à tester des scans simultanés sur le réseau du site et le débit à l’heure de pointe.
