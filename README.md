# Luc Griffon

Développeur Python back & infra · fondateur de [DevHub Community](https://devhub-community.fr/) · menuisier (Brevet de Maîtrise en cours)

Je construis des services Python en production (bots, APIs, moteurs de calcul, plateforme d'hébergement) et je les exploite moi-même sur mon homelab Proxmox.

**Je cherche une alternance BTS SIO SLAM, dès que possible.**

> [!IMPORTANT]
> **L'essentiel de mon travail est dans des dépôts privés.**
> Ce qui est visible en public ici, ce sont surtout mes premiers projets : ils ne reflètent plus mon niveau actuel.
> Si vous envisagez de me recruter, [contactez-moi](#contact) : je vous ouvre un accès en lecture aux dépôts qui vous intéressent.

---

## Projets actuels

| Projet | Ce que c'est | Stack | Code |
|---|---|---|---|
| **[EVE Toolkit](https://eve-toolkit.com/)** | Outils de calcul pour EVE Online branchés sur le compte du joueur. Un collecteur relit tout le marché sous quotas (68 régions, 1,58 M d'ordres suivis), les moteurs classent le trading à l'ISK/heure réellement encaissable. Fitting, fabrication, itinéraires, SSO. ~52 000 lignes de Python. | Python · aiohttp · SQLite · NumPy · OAuth2/SSO · Caddy · Proxmox | 🔒 sur demande |
| **[DevHub Community](https://devhub-community.fr/)** | Les outils du serveur Discord que j'ai fondé (~500 membres), développés quasiment seul : site Django 5 bilingue (XP, shop, recrutement, panel admin), bot modulaire, déployeur automatique avec contrôle de santé et retour arrière. | Django · discord.py · MariaDB · systemd | 🌐 [vitrine publique du site](https://github.com/devhub-community-staff/site-web-devhub-community) (i18n, SEO, rendu Markdown maison)<br>🔒 le reste sur demande |
| **Hébergement de bots** | Exécuter le code des membres sans lui donner plus que nécessaire : panel Django (OAuth2 PKCE), worker gVisor piloté en mTLS, abonnement fail-closed signé HMAC, secrets chiffrés. | Django · Docker · gVisor · mTLS · iptables | 🔒 sur demande |
| **algo-battle** | Arène de chars pilotés par programme : serveur autoritaire FastAPI, simulation à 60 FPS. Support de 3 concours de dev sur DevHub. | Python · FastAPI | 🔒 sur demande |
| **Upzy League** | Premier projet client, livré : site de ligue esport et bot Discord reliés (auth Discord, tournois, classements, tickets synchronisés). | Django · PostgreSQL · discord.py | 🔒 sur demande |
| **[CollaBot](https://github.com/devhub-community-staff/collabot)** | Bot Discord construit à plusieurs, pensé pour les débutants : chaque membre contribue par fork, branche et pull request relue. J'ai posé le socle et le cadre de contribution. | Python · discord.py · Codespaces | ✅ public |

## À propos de mes dépôts publics

Ils datent de mes débuts et je les laisse en ligne pour l'historique, pas comme vitrine :

- **bot_discord_devhub** : ancienne version du bot DevHub, complètement dépassée par celle qui tourne aujourd'hui dans l'organisation [devhub-community-staff](https://github.com/devhub-community-staff).
- **char** : l'ancêtre d'algo-battle.
- **entretient**, **learning_japonais**, **camera**… : scripts d'apprentissage et expérimentations.

## Ma façon de travailler

Branches courtes, relecture, déploiement prudent, et j'exploite ce que je livre.
J'utilise beaucoup l'IA pour développer : elle fait gagner un temps énorme, mais la conception, la relecture et la maintenance en prod restent les miennes.

## Stack

**Back** : Python · Django · FastAPI · aiohttp · asyncio · discord.py
**Infra** : Proxmox (LXC / VM) · Linux · Docker · gVisor · systemd · Caddy · Nginx · Gunicorn
**Données** : PostgreSQL · MariaDB · SQLite
**Sécurité** : OAuth2 / PKCE · SSO · mTLS · HMAC · isolation de conteneurs
**Méthode** : Git · pull requests & review · CI/CD maison

## Contact

- Email : [griffonluc7@gmail.com](mailto:griffonluc7@gmail.com)
- Portfolio et CV : **[gricatan.github.io/luc-griffon](https://gricatan.github.io/luc-griffon/)**
- Discord : [message privé](https://discord.com/users/1099052688441884794)

📍 Gleizé (Rhône)
