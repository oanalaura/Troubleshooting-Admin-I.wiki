
# Troubleshooting DNS - Situation 3

- **Auteur :** Laura Dinu
- **Date :** 27/11/2026
- **Usage des IAGs :** Aide à l'analyse des résultats et à la rédaction du rapport.

## 1. Bug Report


### Description du système

Le réseau de l'entreprise woodytoys.lab est simulé dans GNS3.

- **Logiciel de simulation :** GNS3 version 2.2.49
- **Système :** Linux x86_64
- **Version du noyau Linux :** 6.8.0-45-generic
- **Service DNS :** BIND 9.18.28-0ubuntu0.20.04.1-Ubuntu
- **Service DHCP :** ISC DHCP Server 4.4.1
- **Réseau :** 192.168.0.0/24

L'infrastructure contient les équipements suivants :

| Équipement | Adresse IP |
|---|---|
| Routeur | 192.168.0.254 |
| Serveur DHCP | 192.168.0.1 |
| Résolveur DNS | 192.168.0.2 |
| Serveur DNS SOA | 192.168.0.3 |
| Serveur WWW | 192.168.0.4 |
| Serveur MAIL | 192.168.0.5 |
| Poste direction | Configuration par DHCP |
| Poste atelier | Configuration par DHCP |

### Topologie du réseau

<img width="626" height="543" alt="image" src="https://github.com/user-attachments/assets/5601c6b5-38a2-49f4-8d6c-853992dff2a3" />

### Circonstances du bug

Après le démarrage des machines et des services DHCP et DNS dans GNS3, j'ai effectué plusieurs tests depuis le poste direction afin de vérifier l'accès à Internet et aux ressources internes de l'entreprise.

### Résultat attendu

Le poste direction doit pouvoir résoudre les noms de domaine internes et externes en utilisant le résolveur DNS 192.168.0.2.

### Résultat obtenu

Le poste direction peut communiquer avec Internet et résoudre les noms de domaine externes. Cependant, la résolution du nom www.woodytoys.lab échoue.

La commande ping retourne le message "Name or service not known" et la commande nslookup retourne une erreur NXDOMAIN.


## 2. Collecte des symptômes

### 2.1 Vérification de la connectivité Internet

- **Outil utilisé :** ping
- **Machine utilisée :** direction
- **Commande :** `ping -c 4 8.8.8.8`
- **Output attendu :** 4 paquets envoyés, 4 paquets reçus et 0 % de perte.
- **Output obtenu :** 4 packets transmitted, 4 received, 0% packet loss, time 3005ms.

<img width="920" height="823" alt="image" src="https://github.com/user-attachments/assets/836692d5-9241-410a-a81a-7569beb7d762" />

- **Déduction :** Le poste direction arrive à communiquer avec une adresse IP externe. La connexion vers Internet fonctionne donc sans utiliser le DNS. Il faut maintenant vérifier si la résolution des noms de domaine fonctionne également.

### 2.2 Vérification de la résolution DNS externe

- **Outil utilisé :** ping
- **Machine utilisée :** direction
- **Commande :** `ping -c 4 google.com`
- **Output attendu :** Résolution du nom google.com en une adresse IP et réception des 4 paquets.
- **Output obtenu :** Le nom google.com est résolu en 142.250.102.101. Les 4 paquets envoyés sont reçus avec 0 % de perte.

<img width="903" height="722" alt="image" src="https://github.com/user-attachments/assets/024934cc-b253-4530-b58b-3dd82de110ea" />


- **Déduction :** La résolution des noms de domaine externes fonctionne correctement. Le problème ne semble donc pas concerner l'ensemble du service DNS. Il faut maintenant vérifier la résolution des noms de domaine internes à l'entreprise.

### 2.3 Vérification de la résolution DNS interne

- **Outil utilisé :** ping
- **Machine utilisée :** direction
- **Commande :** `ping -c 4 www.woodytoys.lab`
- **Output attendu :** Résolution du nom www.woodytoys.lab en 192.168.0.4 et réception des 4 paquets.
- **Output obtenu :** Name or service not known.

<img width="867" height="615" alt="image" src="https://github.com/user-attachments/assets/07e0e900-d6ed-426d-afe0-e991619148ef" />

- **Déduction :** Le poste direction arrive à résoudre les noms de domaine externes, mais pas le nom de domaine interne testé. Le problème semble donc lié à la résolution DNS interne de l'entreprise.


### 2.4 Interrogation du résolveur DNS

- **Outil utilisé :** nslookup
- **Machine utilisée :** direction
- **Commande :** `nslookup www.woodytoys.lab`
- **Output attendu :** Le résolveur DNS retourne l'adresse IP 192.168.0.4 correspondant à www.woodytoys.lab.
- **Output obtenu :** Le serveur DNS 192.168.0.2 répond sur le port 53 mais retourne une erreur NXDOMAIN.

<img width="699" height="393" alt="image" src="https://github.com/user-attachments/assets/fbd0cdef-c7c3-4ee4-9fbd-fbf62a04863b" />


- **Déduction :** Le résolveur DNS est accessible et répond aux requêtes du client. Cependant, il ne parvient pas à résoudre le nom www.woodytoys.lab. Il faut donc vérifier si le serveur DNS SOA connaît ce nom de domaine.


### 2.5 Interrogation directe du serveur SOA

- **Outil utilisé :** nslookup
- **Machine utilisée :** direction
- **Commande :** `nslookup www.woodytoys.lab 192.168.0.3`
- **Output attendu :** Le serveur SOA retourne l'adresse IP 192.168.0.4.
- **Output obtenu :** Le serveur 192.168.0.3 répond correctement et retourne l'adresse IP 192.168.0.4.

<img width="690" height="194" alt="image" src="https://github.com/user-attachments/assets/6bd5491a-45cc-48ac-bfc0-c8e0dd171f04" />


- **Déduction :** Le serveur SOA connaît le nom de domaine www.woodytoys.lab. Comme la résolution fonctionne en interrogeant directement le SOA mais échoue en passant par le résolveur, le problème semble se situer au niveau du résolveur DNS.


### 2.6 Analyse des captures Wireshark

- **Outil utilisé :** Wireshark
- **Lien analysé :** direction - Switch
- **Filtre utilisé :** `dns`
- **Commandes exécutées sur direction :**

  `nslookup www.woodytoys.lab`

  `nslookup www.woodytoys.lab 192.168.0.3`

- **Output attendu :** Les deux serveurs DNS doivent retourner l'adresse IP 192.168.0.4.

#### Vue générale des échanges DNS

<img width="899" height="600" alt="image" src="https://github.com/user-attachments/assets/276d26d8-e5d4-463e-9371-ef22a07c640b" />

On observe 6 trames DNS. Les deux premières correspondent à un échange entre le poste direction (192.168.0.10) et le résolveur (192.168.0.2). Les quatre suivantes correspondent aux échanges avec le serveur SOA (192.168.0.3).

#### Analyse de la réponse du résolveur (trame 2)

<img width="804" height="670" alt="image" src="https://github.com/user-attachments/assets/5f91d2a0-cc16-49e0-9196-b0cec7037d69" />


- Adresse IP source : 192.168.0.2
- Adresse IP destination : 192.168.0.10
- Protocole : UDP
- Port source : 53
- Port destination : 38384
- Transaction ID : 0x9a8f
- Authoritative : 0
- Reply code : No such name (3)
- Answer RRs : 0

Le résolveur répond à la requête mais retourne une erreur NXDOMAIN. Aucun enregistrement de réponse n'est retourné. On remarque également une référence à a.root-servers.net, ce qui laisse penser que la recherche est effectuée dans la hiérarchie DNS publique.

#### Analyse de la réponse du serveur SOA (trame 4)

<img width="818" height="638" alt="image" src="https://github.com/user-attachments/assets/dd7be072-8954-400f-97d1-68ce8b57017e" />


- Adresse IP source : 192.168.0.3
- Adresse IP destination : 192.168.0.10
- Transaction ID : 0x24e1
- Authoritative : 1
- Reply code : No error (0)
- Answer RRs : 1
- Type d'enregistrement : A
- Adresse IP retournée : 192.168.0.4

Le serveur SOA fait autorité pour le domaine demandé et retourne correctement l'adresse IPv4 du serveur WWW.

**Déduction :** Le serveur SOA possède bien l'enregistrement DNS recherché. Le problème semble venir du résolveur, qui ne dirige probablement pas les requêtes concernant woodytoys.lab vers le serveur SOA.


#### Analyse de la deuxième réponse du serveur SOA (trame 6)

<img width="776" height="516" alt="image" src="https://github.com/user-attachments/assets/8ab381f1-73d8-46a3-a040-ad76e9e44cf1" />

- Transaction ID : 0x06da
- Type de requête : AAAA
- Reply code : No error (0)
- Answer RRs : 0
- Authority RRs : 1

Le serveur SOA répond sans erreur à la requête AAAA mais ne retourne aucune adresse IPv6. Il indique également que soa.woodytoys.lab est le serveur principal de la zone woodytoys.lab.

L'absence d'adresse IPv6 n'empêche pas la résolution du nom en IPv4, comme observé dans la trame 4.


### 2.7 Analyse des logs du résolveur DNS

- **Outil utilisé :** logs de BIND
- **Machine utilisée :** resolver
- **Commande :** `named -g`
- **Output attendu :** Résolution du nom de domaine interne sans erreur NXDOMAIN.
- **Output obtenu :**

```text
resolver priming query complete: success
success resolving 'www.woodytoys.lab/A' after disabling qname minimization due to 'ncache nxdomain'
success resolving 'www.woodytoys.lab/AAAA' after disabling qname minimization due to 'ncache nxdomain'
```

Des messages "network unreachable" concernant des adresses IPv6 ont également été observés.

- **Déduction :** Les messages contenant "ncache nxdomain" indiquent que le résolveur a rencontré des réponses DNS négatives mises en cache pour le domaine interne. Cela renforce l'hypothèse selon laquelle le résolveur ne consulte pas correctement le serveur SOA.

Les logs ont été relevés directement dans la console lors de l'investigation. Ils n'ont pas été conservés dans les fichiers de logs du serveur.

### 2.8 Vérification des ports d'écoute avec netstat

#### Vérification sur le résolveur DNS

- **Outil utilisé :** netstat
- **Machine utilisée :** resolver
- **Commande :** `netstat -ntlup`
- **Output attendu :** Le service named écoute sur le port 53 en TCP et UDP.
- **Output obtenu :** Le processus named (PID 568) écoute sur le port 53 aux adresses 192.168.0.2 et 127.0.0.1, en TCP et UDP.

<img width="880" height="660" alt="image" src="https://github.com/user-attachments/assets/94a6651b-b65e-4f92-9f6c-cb31f006a48c" />

- **Déduction :** Après le redémarrage du service named, le résolveur écoute correctement sur les ports nécessaires au fonctionnement du DNS. Les tests précédents montrent également qu'il répondait aux requêtes avant ce redémarrage. Le problème initial ne semble donc pas provenir d'un problème de port ou d'un service arrêté.


#### Vérification sur le serveur SOA

- **Outil utilisé :** netstat
- **Machine utilisée :** soa
- **Commande :** `netstat -ntlup`
- **Output attendu :** Le service named écoute sur le port 53 en TCP et UDP.
- **Output obtenu :** Le processus named (PID 571) écoute sur le port 53 aux adresses 192.168.0.3 et 127.0.0.1, en TCP et UDP.

<img width="860" height="655" alt="image" src="https://github.com/user-attachments/assets/c062d3b6-8ca1-466a-942e-7895b22437de" />

- **Déduction :** Après le démarrage du service named, le serveur SOA écoute correctement sur le port 53. Les deux serveurs DNS utilisent les ports attendus. Les résultats des tests précédents indiquent que le problème initial ne vient pas des ports d'écoute.


## 3. Identification et description du problème

### Synthèse des indices

- Le ping vers 8.8.8.8 fonctionne, ce qui confirme la connectivité vers Internet.
- Le ping vers google.com fonctionne, ce qui confirme la résolution des noms externes.
- Le résolveur retourne une erreur NXDOMAIN pour www.woodytoys.lab.
- Le serveur SOA retourne correctement l'adresse 192.168.0.4.
- Les captures Wireshark montrent une réponse négative du résolveur et une réponse valide du serveur SOA.
- Les logs du résolveur montrent des messages liés à NXDOMAIN.
- Les deux serveurs DNS écoutent correctement sur le port 53 en TCP et UDP après leur redémarrage.

### Hypothèse

Le problème semble provenir de la configuration du résolveur DNS. Celui-ci ne transmet probablement pas les requêtes concernant la zone woodytoys.lab vers le serveur SOA. Il semble rechercher le domaine interne dans la hiérarchie DNS publique.


### Vérification de l'hypothèse

Sur le serveur resolver, j'ai consulté le fichier de configuration de BIND avec la commande suivante :

`cat /etc/bind/named.conf`

<img width="872" height="479" alt="image" src="https://github.com/user-attachments/assets/c7555823-7ccf-46cc-9cdf-1874b5468bc6" />

On constate que la zone racine est configurée avec le fichier root.hints, mais que la zone woodytoys.lab est absente.

Le résolveur ne dispose donc pas d'une configuration lui permettant de transmettre les requêtes concernant woodytoys.lab au serveur SOA (192.168.0.3).

Cela explique pourquoi les noms de domaine externes sont correctement résolus, contrairement aux noms internes.

L'hypothèse est donc confirmée.



## 4. Proposition de solution

### Modification de la configuration

Avant de modifier le fichier de configuration du résolveur, j'ai effectué une sauvegarde avec la commande :

`cp /etc/bind/named.conf /etc/bind/named.conf.bak`

J'ai ensuite modifié le fichier avec la commande :

`nano /etc/bind/named.conf`

J'ai ajouté la zone suivante à la fin du fichier :

```conf
zone "woodytoys.lab" IN {
    type forward;
    forwarders { 192.168.0.3; };
    forward only;
};
```

<img width="771" height="616" alt="image" src="https://github.com/user-attachments/assets/1874718f-84a2-4c5d-a35d-7458a4a5a842" />

- `type forward` : permet de transmettre les requêtes DNS à un autre serveur.
- `forwarders` : indique l'adresse IP du serveur SOA.
- `forward only` : oblige le résolveur à utiliser le serveur indiqué pour cette zone.

Cette modification permet au résolveur de transmettre les requêtes concernant woodytoys.lab au serveur SOA plutôt que de rechercher ce domaine sur Internet.

### Application de la nouvelle configuration

Après avoir modifié le fichier `/etc/bind/named.conf`, j'ai exécuté les commandes suivantes sur le serveur resolver :

- `named-checkconf` : vérifie la syntaxe du fichier de configuration de BIND.
- `rndc reload` : recharge la configuration du serveur DNS.
- `rndc flush` : vide le cache DNS afin de supprimer les anciennes réponses négatives NXDOMAIN.

J'ai ensuite effectué des tests depuis le poste direction afin de vérifier le bon fonctionnement de la nouvelle configuration.


### Validation de la résolution

#### Test de résolution DNS avec nslookup

- **Machine utilisée :** direction
- **Commande :** `nslookup www.woodytoys.lab`
- **Output attendu :** Le résolveur retourne l'adresse IP 192.168.0.4.
- **Output obtenu :** Le résolveur 192.168.0.2 retourne correctement l'adresse IP 192.168.0.4.

<img width="605" height="256" alt="image" src="https://github.com/user-attachments/assets/cdb2d31c-0095-4db3-9cfd-c7b550e73a1d" />

- **Déduction :** L'erreur NXDOMAIN a disparu. Le résolveur est maintenant capable de résoudre le nom de domaine interne grâce à la modification de sa configuration.


#### Vérification de la connectivité vers le serveur WWW

- **Machine utilisée :** direction
- **Commande :** `ping -c 4 www.woodytoys.lab`
- **Output attendu :** Résolution du nom en 192.168.0.4 et réception des 4 paquets.
- **Output obtenu :** 4 packets transmitted, 4 received, 0% packet loss, time 3058ms.
- **Déduction :** Le nom de domaine est correctement résolu et le serveur WWW est accessible sur le réseau.

#### Vérification de la résolution du serveur MAIL

- **Machine utilisée :** direction
- **Commande :** `nslookup mail.woodytoys.lab`
- **Output attendu :** Le résolveur retourne l'adresse IP 192.168.0.5.
- **Output obtenu :** Le résolveur retourne bien l'adresse IP 192.168.0.5.
- **Déduction :** La correction fonctionne également pour le nom du serveur MAIL.

#### Vérification de la résolution DNS externe

- **Machine utilisée :** direction
- **Commande :** `ping -c 4 google.com`
- **Output attendu :** Résolution du nom google.com et réception des 4 paquets.
- **Output obtenu :** Le nom google.com est résolu en 142.250.102.113 et les 4 paquets reçoivent une réponse.
- **Déduction :** La modification de la configuration du résolveur n'a pas perturbé la résolution des noms de domaine externes.

<img width="878" height="728" alt="image" src="https://github.com/user-attachments/assets/58684b72-4c4f-4fb9-a5bd-dc5ccc3b0f07" />

### Conclusion

Le problème était dû à l'absence de la zone woodytoys.lab dans le fichier de configuration du résolveur DNS.

L'ajout d'une zone de type forward permet maintenant de transmettre les requêtes DNS internes vers le serveur SOA.

Les tests effectués après la correction confirment que les noms de domaine internes testés sont correctement résolus et que la résolution des noms externes fonctionne toujours.


## 5. Compte-rendu de l'utilisation des IAGs

J'ai utilisé ChatGPT comme support pédagogique afin de mieux comprendre certaines notions liées au troubleshooting DNS, d'interpréter les résultats obtenus et de m'aider dans la démarche de résolution du problème.

Je l'ai également utilisé pour structurer mon rapport et améliorer la formulation de mes explications.

Les manipulations, les modifications de configuration et les tests de validation ont été réalisés par moi-même dans GNS3.
