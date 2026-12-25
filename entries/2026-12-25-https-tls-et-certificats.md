---
title: "HTTPS, TLS et certificats : ce qui se passe avant le premier octet"
date: 2026-12-25
track: cybersecurite
topic: https-tls-et-certificats
level: intermédiaire
reading: 9
summary: Comment TLS 1.3 chiffre et authentifie une connexion, ce que prouve vraiment un certificat, comment l'obtenir et le renouveler automatiquement avec Let's Encrypt et Certbot, et pourquoi la durée de vie des certificats raccourcit en 2027, 2028 et 2029.
---

## Pourquoi c'est important

Quand vous tapez une adresse dans le navigateur, votre requête traverse le Wi-Fi, le réseau de votre fournisseur, plusieurs routeurs, puis arrive au serveur. En HTTP simple, chacun de ces intermédiaires peut **lire** le contenu (mots de passe, cookies de session) et le **modifier** (injecter du code dans la page). **HTTPS** est simplement HTTP transporté à l'intérieur d'une connexion **TLS** (*Transport Layer Security*), qui apporte trois garanties :

- **Confidentialité** : le contenu est chiffré, un tiers ne voit qu'un flux illisible.
- **Intégrité** : toute modification en route est détectée.
- **Authenticité du serveur** : vous parlez bien au serveur du domaine demandé, et pas à un intermédiaire qui se ferait passer pour lui.

La troisième garantie est celle qu'on oublie, et c'est pourtant le rôle du **certificat**. Sans elle, chiffrer ne sert à rien : vous chiffreriez très bien vos échanges avec l'attaquant. Cette leçon prolonge celle sur les sessions et OAuth2 (11/12) : un cookie de session ou un jeton JWT n'est sûr que s'il voyage sur un canal protégé.

## Comment ça marche

### Le handshake TLS 1.3

Avant d'échanger la moindre donnée applicative, client et serveur font une négociation appelée **handshake**. La référence actuelle est la **RFC 9846**, publiée en juillet 2026. Elle remplace la RFC 8446 de 2018 (le TLS 1.3 d'origine) et la RFC 5246 (TLS 1.2). Le protocole reste « TLS 1.3 » : la mise à jour clarifie le texte et durcit quelques points (interdiction de réutiliser les valeurs d'échange de clés entre connexions, de négocier TLS 1.0 et 1.1, etc.).

Le handshake complet tient en **un aller-retour** (1-RTT) :

```
Client                                         Serveur
  | ClientHello (versions, suites, part DH) ---> |
  | <--- ServerHello (choix, part DH)            |
  |      -------- tout ce qui suit est chiffré -------- |
  | <--- EncryptedExtensions                     |
  | <--- Certificate (le certificat du serveur)  |
  | <--- CertificateVerify (signature)           |
  | <--- Finished                                |
  | Finished --->                                |
  | ======== données HTTP chiffrées ========     |
```

Ce qu'il faut retenir :

1. **Échange de clés.** Les deux parties s'envoient chacune une « part » d'un échange **Diffie-Hellman éphémère** (ECDHE) et en déduisent un secret commun sans jamais le faire circuler. Comme ce secret est jetable, une fuite ultérieure de la clé du serveur ne permet pas de déchiffrer les échanges passés : c'est la **confidentialité persistante** (*forward secrecy*).
2. **Authentification.** Le serveur envoie son certificat, puis une **signature** (CertificateVerify) calculée avec sa clé privée sur l'ensemble de l'échange. Posséder le certificat ne suffit pas : il faut prouver qu'on détient la clé privée correspondante.
3. **Finished.** Un code d'authentification couvre tout le handshake, ce qui permet de détecter une négociation altérée.

Le **0-RTT** permet à un client qui a déjà parlé au serveur d'envoyer des données dès son premier message. La RFC prévient que ces données n'ont pas la confidentialité persistante et qu'**aucune protection contre le rejeu** n'existe entre connexions : un attaquant peut renvoyer le message. Le NCSC britannique conseille de ne l'activer que si l'application sait gérer ce risque (requêtes sans effet de bord, par exemple).

### Le certificat et la chaîne de confiance

Un **certificat** est un document signé qui lie une **clé publique** à une ou plusieurs identités, listées dans le champ *Subject Alternative Name* (SAN), par exemple `example.org` et `www.example.org`. Il est signé par une **autorité de certification** (AC, ou CA en anglais).

Le navigateur vérifie une **chaîne** :

```
Certificat feuille (votre domaine)
   signé par ↓
Certificat intermédiaire (l'AC émettrice)
   signé par ↓
Certificat racine (présent dans le magasin de confiance du système ou du navigateur)
```

Il contrôle que chaque signature est valide, que le certificat n'est **pas expiré**, et que le nom demandé figure dans les SAN. Une seule de ces vérifications qui échoue et l'utilisateur voit l'écran d'erreur. C'est pourquoi le serveur doit envoyer le certificat **et** les intermédiaires (le fichier « fullchain » plus bas).

### Prouver qu'on contrôle le domaine : le protocole ACME

Pour émettre un certificat, l'AC doit s'assurer que vous contrôlez le domaine. Let's Encrypt automatise cela avec le protocole **ACME** et des « défis » :

| Défi | Ce qu'on prouve | À savoir |
|---|---|---|
| **HTTP-01** | Contrôler le serveur web : un fichier est servi sur `/.well-known/acme-challenge/` | Port 80 obligatoire, **pas de wildcard** |
| **DNS-01** | Contrôler la zone DNS : un enregistrement TXT `_acme-challenge` est créé | **Wildcard possible**, utile sans serveur exposé, mais demande une API DNS (et donc des identifiants à protéger) |

## Mise en place pas à pas

On suppose un serveur Linux avec Nginx et un domaine `example.org` dont le DNS pointe déjà vers lui (remplacez par votre domaine).

**1. Obtenir et installer le certificat avec Certbot.**

```bash
sudo certbot --nginx -d example.org -d www.example.org
```

Le plugin `--nginx` prouve le contrôle du domaine, récupère le certificat et modifie la configuration. L'option `certonly` obtient le certificat sans toucher à la configuration. Les fichiers se trouvent dans `/etc/letsencrypt/live/example.org/` :

- `privkey.pem` : la clé privée, **secrète**, qui ne quitte jamais le serveur ;
- `fullchain.pem` : votre certificat suivi des intermédiaires, c'est celui que Nginx doit utiliser ;
- `cert.pem` et `chain.pem` : les deux morceaux séparés.

Ne copiez pas ces fichiers et ne les supprimez pas à la main : pointez la configuration vers eux, Certbot met le répertoire `live/` à jour à chaque renouvellement.

**2. Une configuration Nginx minimale.**

```nginx
server {
    listen 80;
    server_name example.org www.example.org;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.org www.example.org;

    ssl_certificate     /etc/letsencrypt/live/example.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.org/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000" always;
}
```

Le NCSC recommande TLS 1.3 en priorité, TLS 1.2 bien configuré en repli le temps de migrer, et la désactivation de TLS 1.0, 1.1 et de toutes les versions de SSL. Pour les certificats, il cite ECDSA P-256 ou RSA 2048 bits.

**3. Le renouvellement automatique.** La plupart des installations de Certbot planifient une exécution régulière de `certbot renew` (vérifiez avec `systemctl list-timers` ou dans les tâches cron). Testez-le :

```bash
sudo certbot renew --dry-run     # simule le renouvellement sur l'environnement de test
sudo certbot certificates        # liste les certificats gérés et leur date d'expiration
```

Un renouvellement ne sert à rien si Nginx ne recharge pas le nouveau certificat. Pour un service qui ne le fait pas tout seul, ajoutez un hook exécuté après chaque renouvellement réussi : `--deploy-hook "systemctl reload nginx"`.

**4. Surveiller soi-même.** Un petit script suffit pour être alerté avant l'expiration (bibliothèque standard Python) :

```python
import datetime
import socket
import ssl


def jours_restants(hote: str, port: int = 443) -> int:
    contexte = ssl.create_default_context()  # vérifie la chaîne et le nom
    with socket.create_connection((hote, port), timeout=5) as sock:
        with contexte.wrap_socket(sock, server_hostname=hote) as tls:
            cert = tls.getpeercert()
    expire = datetime.datetime.fromtimestamp(
        ssl.cert_time_to_seconds(cert["notAfter"]), datetime.timezone.utc
    )
    return (expire - datetime.datetime.now(datetime.timezone.utc)).days


if __name__ == "__main__":
    print(jours_restants("example.org"))
```

## Le grand changement : des certificats de plus en plus courts

Les certificats de plusieurs années ont disparu, et la durée continue de baisser. Le forum **CA/Browser**, qui fixe les règles des autorités publiques, a adopté le ballot **SC-081v3** : la durée maximale passe de 398 jours à **47 jours** par paliers entre mars 2026 et mars 2029.

| Certificats émis à partir du | Durée maximale |
|---|---|
| 15 mars 2026 (en vigueur aujourd'hui) | 200 jours |
| 15 mars 2027 | 100 jours |
| 15 mars 2029 | 47 jours |

Let's Encrypt va plus vite que ce minimum, avec un calendrier publié sur son blog :

- **10 février 2027** : le profil par défaut passe de 90 à **64 jours** (le staging l'applique dès le 14 octobre 2026) ;
- **16 février 2028** : **45 jours** par défaut ;
- le profil optionnel `tlsserver` donne déjà 45 jours depuis le 13 mai 2026, et un profil `shortlived` donne 6 jours ;
- la réutilisation d'une validation de domaine passe de 30 à 10 jours en 2027, puis à 7 heures en 2028.

La raison est la même que pour les mots de passe : on suppose que tout finit par fuiter. Un certificat plus court limite la fenêtre d'abus d'une clé volée et force à **automatiser**, donc à ne plus dépendre d'un humain qui pense à renouveler. Conséquence pratique : un renouvellement planifié « tous les 60 jours » dans un vieux cron cessera de fonctionner. Let's Encrypt recommande de renouveler aux deux tiers de la durée de vie, ou mieux d'utiliser **ARI** (*ACME Renewal Information*), où l'autorité indique elle-même au client quand renouveler.

## Bonnes pratiques et pièges courants

- **Ne jamais désactiver la vérification** côté code (`verify=False` en Python, `rejectUnauthorized: false` en Node.js, `InsecureSkipVerify` en Go) pour « faire passer » un certificat invalide : vous supprimez l'authentification et le chiffrement ne protège plus de rien.
- **Protéger la clé privée** : droits de lecture minimaux, jamais dans Git, jamais dans une image Docker publique (voir la leçon à venir sur les secrets).
- **HSTS** (*HTTP Strict Transport Security*) : l'en-tête `Strict-Transport-Security` dit au navigateur de n'utiliser que HTTPS pour ce domaine pendant `max-age` secondes. Il n'est pris en compte que s'il arrive par HTTPS, et la **toute première visite** reste exposée tant que le navigateur ne l'a pas vu. Si une erreur de certificat survient, le navigateur n'offre plus de passer outre.
- **Attention à `includeSubDomains` et `preload`.** La liste de préchargement (hstspreload.org) exige un `max-age` d'au moins un an, `includeSubDomains` et la directive `preload`, y compris pour les sous-domaines internes. Y entrer est facile, en sortir peut prendre des mois : commencez par un `max-age` court, puis augmentez-le.
- **Redirection HTTP vers HTTPS** sur le même hôte, et contenu mixte à éviter (images ou scripts chargés en `http://`).
- **Alerter sur l'échec du renouvellement**, pas seulement sur l'expiration : on veut le savoir des semaines à l'avance.
- **Éviter le renouvellement manuel** : avec des certificats de 45 jours, il devient intenable.
- **Tester en staging** (`--dry-run`) pour ne pas heurter les limites de débit de l'autorité.

## En entretien

- **« Que se passe-t-il quand on ouvre une page en HTTPS ? »** « Le navigateur et le serveur font un handshake TLS 1.3 en un aller-retour : ils négocient les paramètres, établissent un secret par Diffie-Hellman éphémère, et le serveur prouve son identité avec son certificat et une signature. Ensuite, tout est chiffré et protégé en intégrité. »
- **« À quoi sert un certificat ? »** « Il lie un nom de domaine à une clé publique, signé par une autorité de confiance. Sans lui, on chiffrerait sans savoir avec qui on parle. Le navigateur vérifie la chaîne, la date et le nom. »
- **« Comment gérez-vous les renouvellements ? »** « De façon automatisée, avec un client ACME comme Certbot, un test à blanc, un rechargement du serveur après renouvellement et une alerte en cas d'échec. Les durées de vie baissent jusqu'à 47 jours en 2029, donc le manuel n'est plus une option. »

## Mini-exercice (15 minutes)

1. Inspectez le certificat d'un site de votre choix :
   `openssl s_client -connect example.org:443 -servername example.org </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates`
   Notez l'émetteur et la durée de validité. Est-elle cohérente avec les chiffres de cette leçon ?
2. Affichez les en-têtes d'un site avec `curl -sI https://example.org` et cherchez `strict-transport-security`. Quelle valeur de `max-age` utilise-t-il ?
3. Recopiez le script Python, lancez-le sur trois sites et ajoutez une alerte si `jours_restants` est inférieur à 14.
4. Bonus : si vous avez un serveur à disposition, installez Certbot et lancez `certbot renew --dry-run`.

## Sources

- [RFC 9846 : The Transport Layer Security (TLS) Protocol Version 1.3 (juillet 2026)](https://www.rfc-editor.org/rfc/rfc9846.html)
- [RFC 8446 : TLS 1.3 d'origine (août 2018), remplacée par la RFC 9846](https://datatracker.ietf.org/doc/html/rfc8446)
- [NCSC : Using TLS to protect data](https://ncsc.gov.uk/guidance/using-tls-to-protect-data)
- [CA/Browser Forum : ballot SC-081v3, calendrier de réduction des durées de validité](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/) et [tableau des dates chez DigiCert](https://www.digicert.com/faq/tls-ssl-certificate-validity)
- [Let's Encrypt : passage aux certificats de 64 jours (octobre 2026)](https://letsencrypt.org/2026/10/07/64-day-certs.html) et [de 90 à 45 jours (décembre 2025)](https://letsencrypt.org/2025/12/02/from-90-to-45.html)
- [Let's Encrypt : types de défis (HTTP-01, DNS-01)](https://letsencrypt.org/docs/challenge-types/)
- [Certbot : page de manuel de `certbot`](https://manpages.debian.org/trixie/certbot/certbot.1.en.html) et [documentation des fichiers et du renouvellement](https://manpages.debian.org/unstable/certbot/certbot.7.en.html)
- [MDN : en-tête Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
- [HSTS Preload List](https://hstspreload.org/)
