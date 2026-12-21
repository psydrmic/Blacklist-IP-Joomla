# Blacklist-IP-Joomla

Liste d'adresses IP de scanners et d'attaquants détectés sur un site Joomla.
Elle est mise à jour automatiquement chaque jour.

## Contenu

| Fichier | Description |
|---|---|
| `blacklist.txt` | Une adresse IP par ligne (IPv4 et IPv6), sans doublon, triée |

## Comment la liste est produite

Les IP sont collectées par un plugin Joomla qui analyse les requêtes en temps réel
et retient une IP dans l'un de ces cas :

- l'URL demandée contient un motif suspect (`wp-content`, `.env`, `.git/`, `cache.php`, etc.) ;
- le User-Agent est celui d'un outil de scan (zgrab, masscan, nikto, sqlmap, nuclei…) ;
- l'IP génère une rafale d'erreurs 404 (5 en 10 minutes).

Chaque jour, un script sur le serveur ajoute les nouvelles IP à `blacklist.txt`
et envoie la mise à jour ici. Les réseaux privés et réservés ne sont jamais listés.

Code du plugin : https://github.com/psydrmic/Joomla-Plugin-IP-Blacklist

## Utilisation

URL directe de la liste :

```
https://raw.githubusercontent.com/psydrmic/Blacklist-IP-Joomla/main/blacklist.txt
```

### nginx

```bash
curl -s https://raw.githubusercontent.com/psydrmic/Blacklist-IP-Joomla/main/blacklist.txt \
  | awk '{print "deny " $1 ";"}' > /etc/nginx/conf.d/blacklist-ip.conf
nginx -t && systemctl reload nginx
```

### ipset + iptables (IPv4)

```bash
ipset create blacklist hash:ip -exist
curl -s https://raw.githubusercontent.com/psydrmic/Blacklist-IP-Joomla/main/blacklist.txt \
  | grep -v ':' | while read ip; do ipset add blacklist "$ip" -exist; done
iptables -I INPUT -m set --match-set blacklist src -j DROP
```

### Fusion avec d'autres listes

Le format (une IP par ligne) permet de fusionner cette liste avec d'autres
sources de blacklists avec `sort -u`.

## Avertissement

- La détection est automatique : des **faux positifs** sont possibles
  (par exemple un visiteur légitime qui multiplie les liens morts).
- Vérifie la liste avant de l'appliquer sur un serveur de production,
  et garde une liste blanche pour tes propres IP.
- Si ton IP a été listée par erreur, ouvre une *issue* avec l'adresse concernée.
- La liste est fournie telle quelle, sans garantie.

## Licence

Données libres d'utilisation. Mentionner la source est apprécié.
