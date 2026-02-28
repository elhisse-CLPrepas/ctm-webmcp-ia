# WebMCP et le web agentique

## Quand les sites web commencent à parler aux intelligences artificielles

Pendant des années, nous avons connu un Internet pensé pour l’œil humain.

Nous ouvrions une page.
Nous lisions un texte.
Nous cherchions un bouton.
Nous remplissions un formulaire.
Nous naviguions par essais successifs.

Ce modèle est en train d’évoluer.

Une nouvelle couche du web apparaît.
Elle reste peu connue du grand public.
Pourtant elle peut transformer la manière dont les sites seront consultés, compris et utilisés dans les années qui viennent.

Cette couche porte un nom large : **le web agentique**.

## Le web agentique, qu’est-ce que c’est ?

Le web agentique désigne un Internet dans lequel des **agents IA** ne se contentent plus de lire le contenu des sites.
Ils peuvent aussi interagir avec eux pour accomplir des tâches au nom de l’utilisateur : chercher, comparer, choisir, remplir et parfois exécuter des actions. ([Chrome for Developers][1])

Autrement dit, le web n’est plus seulement un espace de consultation.
Il devient un espace d’**interaction assistée par IA**.

Ce changement est profond.

Il signifie qu’un site web n’est plus seulement lu par des humains.
Il commence aussi à être lu et utilisé par des systèmes intelligents capables d’agir.

## Le rôle du MCP

Pour comprendre cette évolution, il faut passer par une notion centrale : le **Model Context Protocol**, ou **MCP**.

Le MCP est un standard ouvert qui permet à des applications d’IA de se connecter à des systèmes externes : fichiers, bases de données, moteurs de recherche, outils, workflows. La documentation officielle présente le MCP comme une sorte de **port USB-C pour l’IA**. ([Model Context Protocol][2])

L’idée est simple.

Au lieu de créer une intégration différente pour chaque outil et pour chaque assistant IA, on cherche un langage commun.

MCP est ce langage commun.

## WebMCP : la rencontre entre le site web et l’agent IA

Le **WebMCP** pousse cette logique plus loin.

Il ne s’agit plus seulement de connecter une IA à un outil externe.
Il s’agit de permettre à un **site web lui-même** d’exposer des capacités exploitables par un agent.

Chrome a annoncé **WebMCP en early preview le 10 février 2026**. Le projet vise à fournir une manière standard d’exposer des outils structurés afin que des agents IA puissent agir sur un site avec plus de vitesse, de précision et de fiabilité. ([Chrome for Developers][1])

Concrètement, cela veut dire qu’un site peut dire à un agent :

* voici comment rechercher un produit
* voici comment remplir un formulaire
* voici comment déposer un ticket
* voici comment réserver proprement un service

Au lieu de deviner l’interface comme un humain, l’agent reçoit une structure claire.

## Pourquoi cela change la nature du web

Jusqu’ici, un agent devait souvent observer la page, repérer les boutons, les champs, les menus puis imiter les gestes d’un utilisateur.

Cette méthode fonctionne parfois.
Mais elle reste lente, fragile et incertaine.

WebMCP veut remplacer cette logique de bricolage par une logique d’**interaction structurée**.

Chrome décrit deux mécanismes :

* une **API déclarative** pour les actions standard définies dans le HTML
* une **API impérative** pour les interactions complexes gérées en JavaScript ([Chrome for Developers][1])

Le site ne devient plus seulement une interface visuelle.
Il devient aussi un **système d’actions compréhensible par les agents**.

## Pourquoi beaucoup de sites paraissent plus “fragiles”

C’est ici que le sujet devient sensible.

Quand un site devient mieux compréhensible par des machines, il donne parfois l’impression d’être plus exposé.

Cette impression n’est pas absurde.

Elle vient du fait que le web moderne tend à produire des formats plus lisibles pour les IA :

* contenu simplifié
* structure mieux organisée
* documents convertibles en markdown
* fichiers racine destinés aux LLM
* signaux de politique d’usage

Le site reste le même pour l’humain.
Mais pour la machine, il devient plus transparent.

## `llms.txt` et la lisibilité pour les modèles

Un exemple important est **`/llms.txt`**.

Il s’agit d’une proposition publiée le **3 septembre 2024** par Jeremy Howard. Le principe est de placer à la racine d’un site un fichier Markdown donnant un résumé du site, des indications utiles et des liens vers les ressources que l’on souhaite rendre facilement exploitables par les LLM. ([llms-txt][3])

Le document explique clairement que les fenêtres de contexte des modèles sont trop petites pour absorber efficacement des sites entiers, et que convertir du HTML complexe en texte simple est difficile et imprécis. D’où l’intérêt d’un point d’entrée plus propre. ([llms-txt][3])

Autrement dit, `llms.txt` sert de **guide de lecture pour l’IA**.

## Markdown for Agents : le web devient plus digestible pour les IA

Autre signe fort : Cloudflare a annoncé **Markdown for Agents** le **12 février 2026**.

Le principe est simple : si un agent demande une page avec l’en-tête `Accept: text/markdown`, Cloudflare peut convertir le HTML en Markdown à la volée. Cloudflare explique que les agents et crawlers IA demandent de plus en plus de données structurées dans un web historiquement conçu pour les humains. ([The Cloudflare Blog][4])

Cloudflare ajoute même des en-têtes comme `content-signal` pour indiquer comment le contenu peut être utilisé, et fournit des indicateurs sur le volume de tokens du document retourné. ([The Cloudflare Blog][4])

Le message est clair :

le web ne parle plus seulement HTML aux navigateurs.
Il commence aussi à parler Markdown aux agents.

## Ce qu’il faut comprendre sans exagération

Il faut rester juste.

**WebMCP n’est pas une fuite de données par nature.**
Ce n’est pas une porte secrète ouverte aux IA.

Dans sa philosophie, WebMCP permet au propriétaire du site de **définir volontairement** des actions structurées pour les agents. Le risque n’est donc pas uniquement technique. Il est aussi stratégique : qu’est-ce que je rends visible, actionnable, interprétable et exploitable ? ([Chrome for Developers][1])

La vraie question n’est pas seulement :
“Mon site est-il protégé ?”

La vraie question devient aussi :
“Que suis-je en train de rendre lisible à des systèmes automatiques ?”

## Pourquoi ce sujet concerne bientôt tout le monde

Le grand public pourrait croire que cela ne regarde que les développeurs.

Ce serait une erreur.

Demain, de plus en plus d’utilisateurs demanderont à une IA :

* de réserver
* d’acheter
* de comparer
* de répondre
* de remplir
* de filtrer
* de classer

Les sites qui sauront dialoguer correctement avec ces agents auront un avantage.

Les autres risquent d’être moins visibles, moins exploitables et moins fluides.

## Une nouvelle étape du web

Le web des premières années était un web de pages.

Le web des plateformes est devenu un web d’applications.

Le web agentique devient un web de **coopération entre humains, sites et intelligences artificielles**.

WebMCP en est un signal fort.
`llms.txt` en est un autre.
Markdown for Agents en est un autre encore.

Le mouvement d’ensemble est déjà visible.

La question n’est plus de savoir si cette transition existe.
La vraie question est de savoir qui va la comprendre assez tôt pour s’y préparer intelligemment.

## Conclusion

Nous entrons dans une phase où les sites ne seront plus seulement visités.
Ils seront aussi interrogés, interprétés et activés par des agents IA.

Cela ouvre des opportunités immenses en productivité, en automatisation et en qualité d’expérience.

Mais cela impose aussi une nouvelle discipline.

Rendre un site plus utile aux IA demande de choisir avec soin :

* ce que l’on expose
* ce que l’on structure
* ce que l’on autorise
* ce que l’on veut laisser comprendre du site

Le web agentique n’est pas un détail technique.
C’est peut-être le début d’un nouvel âge d’Internet.

[1]: https://developer.chrome.com/blog/webmcp-epp "WebMCP is available for early preview  |  Blog  |  Chrome for Developers"
[2]: https://modelcontextprotocol.io/ "What is the Model Context Protocol (MCP)? - Model Context Protocol"
[3]: https://llmstxt.org/ "The /llms.txt file – llms-txt"
[4]: https://blog.cloudflare.com/markdown-for-agents/ "Introducing Markdown for Agents"
