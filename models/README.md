# Modèles 3D des plats

Placez ici un fichier GLB par plat, avec exactement ces noms :

| Plat | Fichier |
| --- | --- |
| Velouté de butternut | `veloute.glb` |
| Burrata & tomates anciennes | `burrata.glb` |
| Risotto aux champignons des bois | `risotto.glb` |
| Filet de bar grillé | `bar.glb` |
| Suprême de volaille | `volaille.glb` |
| Tarte au citron meringuée | `tarte.glb` |
| Fondant au chocolat | `fondant.glb` |
| Citronnade maison | `citronnade.glb` |

## Spécifications pour un rendu photoréaliste et une AR à taille réelle
- Format GLB binaire, moins de 5 Mo par modèle.
- Géométrie compressée avec Draco, textures jusqu'à 2K (2048 px), PBR métal/rugosité.
- 1 unité = 1 mètre, modèle centré à l'origine, axe Y vers le haut, assiette posée sur le plan Y = 0.
- Dimensions réelles conseillées : assiette environ 27 cm, verre environ 8 cm de diamètre et 14 cm de hauteur.
- Éclairage intégré au modèle désactivé (pas de lumières ni de caméras dans l'export).
- Sans fichier GLB présent, le site affiche automatiquement la photo du plat, sans rotation factice.
