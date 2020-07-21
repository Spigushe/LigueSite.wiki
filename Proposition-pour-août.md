Pendant le mois d'août, nous allons tester le système elo

## Description du système elo

Nous avons suivi la formule telle que suit :
```php
// Calcul du changement d'elo
// Calcul de p(D)
$probaWinJoueur1 = 1 / (1 + pow(10, ($joueur1['elo'] - $joueur2['elo']) / -400));
$probaWinJoueur2 = 1 - $probaWinJoueur1;
// Calcul du coefficient
$coef = (($joueur1['resultat'] + $joueur2['resultat']) == 3) ? 25 : 50;
$coef += preg_match("/Placement/i",$joueur1['ligue']) ? 25 : 0;
// Elo bonus pour accéler la différenciation des premiers matches
$joueur1['elo'] += round($coef * ($joueur1['win'] - $probaWinJoueur1));
$joueur2['elo'] += round($coef * ($joueur2['win'] - $probaWinJoueur2));
```
La partie la plus importante est la suivante :
```php
// Calcul du coefficient
$coef = (($joueur1['resultat'] + $joueur2['resultat']) == 3) ? 25 : 50;
$coef += preg_match("/Placement/i",$joueur1['ligue']) ? 25 : 0;
```
En effet, nous avons pris le parti d'attribuer plus de points à une victoire sèche qu'à une victoire disputée.
Cela permet de refléter légèrement le principe de `game win percentage`. De plus, pour exacerber les résultats des premiers matchs et accélerer le classement dans le système elo, les matchs de placements se voient augmentés de 25.

## Que cela donne-t-il dans les faits ?

Selon la différence de points elo, la formule définit la probabilité de victoire du joueur 1 et cette probabilité est comparée au résultat effectif de la partie (victoire ou défaite). Cette différence entre le résultat réel et le résultat théorique permet de savoir quelle partie du coefficient est attribuée à quel joueur.

## Application à la ligue

L'ensemble des fichiers de la ligue est prêt à supporter cette expérience et a réussi les tests unitaires le 19 juillet. Nous nous servons actuellement des playoffs pour éprouver le système dans son ensemble : temps de réponse du bot, véracité des calculs de variation d'elo, etc

## Nous n'attendons plus que vous

Selon le nombre de personnes motivées par ce test, vous serez réparti.e.s en un ou deux groupes de taille significative. L'objectif sera alors de faire des matches à votre rythme pour faire tourner la machine et essayer de déterminer les équivalences d'elo entre les ligues actuelles et le score que vous obtiendrez.

## Slow-decay

Nous ne savons pas encore si nous mettons en place un slow decay pendant le mois ou si on crée un slow reset à la fin du mois, nous restons à votre écoute.