# Rempart

Pare-feu et anti-pub pour Android 10 et plus, sans root.

- **Pare-feu** : chaque appli autorisée ou bloquée, en Wi-Fi et en données mobiles.
- **Anti-pub et sites dangereux** : publicités, pisteurs, hameçonnage et logiciels malveillants bloqués dans toutes les applis.
- **DNS chiffré** et suivi « Vie privée » : quelles applis contactent quels pisteurs.
- **Protection maximale** : les réglages à renforcer, dans Rempart et dans Android.

Rempart utilise le VPN d'Android en local : il n'y a pas de serveur VPN, et le filtrage se fait sur le téléphone.

## Installer

1. Ouvrez la [dernière version](https://github.com/MaximeO18/Rempart/releases/latest) et téléchargez le fichier `.apk`.
2. Ouvrez-le et acceptez l'installation. Sur Samsung, « Blocage automatique » peut devoir être coupé le temps de l'installation.
3. Ensuite, Rempart vous prévient des nouvelles versions : Réglages › « Vérifier maintenant ».

## Vérifier que l'APK est authentique

Toutes les versions sont signées `CN=MaximeO18, O=Rempart`. Empreinte SHA-256 du certificat :

```
682d2923b1cebe0c43f9e3cdc106f6f2b523cc7bb548eb86ce7ebb003bd046ab
```

Rempart refuse toute mise à jour signée par une autre clé.

## Limites

- Les publicités servies par les mêmes serveurs que le contenu (YouTube, Facebook…) ne sont pas bloquées.
- Android n'accepte qu'un seul VPN à la fois.
- Aucun pare-feu ne rend un téléphone inviolable.

## Crédits

Listes de blocage : [HaGeZi DNS Blocklists](https://github.com/hagezi/dns-blocklists) (GPL-3.0).
