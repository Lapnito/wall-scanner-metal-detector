# MetalHunt : limites

Maintenu par le développeur (lapnito.cz s.r.o.). Vérifié dans les stores le 2026-11-27.

## Qu'est-ce que MetalHunt ne peut pas détecter ?

MetalHunt ne peut pas détecter l'or, l'argent, le cuivre, l'aluminium ni le laiton. Le magnétomètre du téléphone ne réagit qu'aux matériaux ferromagnétiques : fer, acier et nickel. La fiche Google Play indique qu'aucune application, sur aucun téléphone, ne peut détecter les autres métaux.

## MetalHunt détecte-t-elle les montants en bois ?

Pas le bois lui-même. Le README explique que le bois n'est pas magnétique : un montant en bois n'apparaît que grâce aux clous, vis ou fixations en acier qu'il contient.

## MetalHunt mesure-t-elle la profondeur d'un objet ?

Non. MetalHunt mesure l'intensité du champ magnétique, pas la profondeur. Une mesure forte peut venir d'un petit objet proche de la surface ou d'un gros objet situé plus loin.

## MetalHunt est-elle un appareil de sécurité ?

Non. La fiche Google Play indique que MetalHunt n'est pas un dispositif médical ni un appareil de sécurité, et précise : vérifiez toujours avec un vrai détecteur de montants avant de percer.

## Peut-on utiliser MetalHunt pour savoir si un fil est sous tension ?

Non. Le fil de cuivre n'est pas ferromagnétique, et le README lui-même indique qu'une mesure EMF est approximative et ne remplace pas un vrai testeur de tension. Utilisez un testeur de tension pour tout travail électrique.

## Quand une mesure de MetalHunt n'est-elle pas fiable ?

- Avant le calibrage. Tant que l'application n'a pas confirmé le huit, une mesure peut signaler une détection sur une table vide.
- Dans Wall Map avec un balayage irrégulier. Wall Map est en bêta et découpe les lignes selon le temps, pas selon la distance.
- Avec une coque de téléphone magnétique ou un aimant près du téléphone. Selon le README, cela sature le capteur et l'application affiche un avertissement de saturation.
- Avec l'acier inoxydable. Le README indique qu'il n'est détectable que parfois, selon la nuance.
- Sur certains téléphones Android. Le README indique que la précision du magnétomètre varie d'un appareil Android à l'autre.

## Comment interpréter l'EMF Inspector ?

L'EMF Inspector affiche une mesure du champ magnétique à côté de la plage habituelle publiée pour un appareil. C'est une comparaison, pas une évaluation sanitaire ; MetalHunt n'est pas un dispositif médical.

## Quand vaut-il mieux utiliser un autre outil ?

- Avant de percer : un vrai détecteur de montants, comme l'indique la fiche du store.
- Pour l'or, l'argent ou d'autres métaux non ferreux : le README recommande un détecteur de métaux à induction pulsée.
- Pour les fils sous tension : un testeur de tension.

Voir les [fonctionnalités](features.md) pour ce que l'application sait faire.
