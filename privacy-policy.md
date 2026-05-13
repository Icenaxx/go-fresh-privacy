# Politique de confidentialite - FrigoZen / Go Fresh

Derniere mise a jour : 11 mai 2026

FrigoZen, aussi publie sous le nom Go Fresh, aide l utilisateur a suivre les aliments de son refrigerateur, surveiller les dates de peremption et recevoir des suggestions anti-gaspillage.

## Donnees utilisees par l application

L application peut utiliser les donnees suivantes :

- nom des aliments ajoutes par l utilisateur ;
- quantite, unite et date de peremption ;
- photo prise ou choisie par l utilisateur pour analyser une etiquette alimentaire ;
- historique local des scans et actions dans l application ;
- adresse courriel et nom du foyer si l utilisateur active le compte local de demonstration.

## Utilisation de la camera

L application demande l autorisation `android.permission.CAMERA` uniquement pour permettre a l utilisateur de prendre une photo d un aliment ou d une etiquette alimentaire. Cette photo sert a creer ou completer un brouillon d aliment dans l inventaire.

La camera n est pas utilisee en arriere-plan. L application ne prend pas de photo sans action explicite de l utilisateur.

## Bibliotheque photo

L utilisateur peut aussi choisir une image depuis sa bibliotheque photo afin de creer un brouillon d aliment. L application utilise cette image seulement pour le flux de scan alimentaire.

## Stockage local

Les informations de l inventaire, les brouillons de scan, l historique et les rappels sont conserves localement sur l appareil tant qu aucun backend reel n est connecte.

## Partage avec des tiers

L application ne vend pas les donnees utilisateur. Dans la version actuelle, les donnees de l inventaire restent locales. Si un service OCR distant est configure plus tard, seules les images ou donnees necessaires a l analyse alimentaire devront etre envoyees au service declare.

## Suppression des donnees

L utilisateur peut supprimer ou modifier les aliments depuis l application. Les donnees locales peuvent aussi etre supprimees en desinstallant l application ou en effacant ses donnees depuis les parametres Android.

## Contact

Pour toute question au sujet de cette politique de confidentialite, contactez :

warrengilbert003@gmail.com
