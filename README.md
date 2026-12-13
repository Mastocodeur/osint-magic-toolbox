# 🕵️‍♂️ OSINT - Open Source Intelligence Toolbox

## 📖 Table des Matières

- 🔍[Définition de l'OSINT](#définition-de-losint)
- [🧰 Outils OSINT Essentiels](#outils-osint-essentiels)
  - [🌐 Recherches en ligne](#recherches-en-ligne)
  - [🕵️ Google Dorks](#google-dorks)
  - [🖼️ Recherche par image et Analyse d'image & métadonnées](#recherche-par-image-et-analyse-dimage--métadonnées)
  - [🎵 Fichiers Audio & MP3](#fichiers-audio--mp3)
  - [👤 Recherche sur pseudonymes et Pivot RS](#recherche-sur-pseudonymes-et-pivot-rs)
  - [🧩 Décryptage & décodage](#décryptage--décodage)
  - [🗺️ Autres outils utiles](#autres-outils-utiles)
- [✅ Bonnes pratiques OSINT](#bonnes-pratiques-osint)
- [🎓 Plateformes d'entraînement](#plateformes-dentraînement)
- [📚 Sitographie](#sitographie)


## Définition de l'OSINT

 
L'OSINT (Open Source Intelligence) est une pratique qui consiste à collecter et analyser des informations accessibles au public pour en tirer des renseignements exploitables. Ces informations peuvent provenir de diverses sources telles que des sites web, des réseaux sociaux, des forums, des bases de données publiques, des rapports gouvernementaux, des publications académiques et des archives. 

L'OSINT est souvent utilisé dans les domaines :
* de la cybersécurité
* du renseignement militaire 
* de l'investigation privée
* par les entreprises pour des analyses de marché et la veille concurrentielle.

## Outils OSINT Essentiels
### Recherches en ligne

* [Google Search](https://www.google.com) : Le moteur de recherche le plus utilisé au monde. 
	
```bash	
Astuce : Utiliser la navigation privée et formuler les requêtes en anglais pour de meilleurs résultats.
```

* [Bing](https://www.bing.com) : Moteur de recherche développé par Microsoft.

* [Mojeek](https://www.mojeek.com) : Moteur indépendant qui ne trace pas ses utilisateurs. 

* [DuckDuckGo](https://duckduckgo.com) : Recherches anonymes, sans suivi ni personnalisation. 

*  [Wolfram Alpha](https://www.wolframalpha.com) : Moteur de réponses computationnelles avancées.

* [Yandex](https://yandex.com/) : Moteur de recherche d'origine russe

* [Aol](https://search.aol.com) : Moteur de recherche d'origine américaine

* [IntelX](https://intelx.io/) : Moteur de recherche OSINT


### Google Dorks

Les **Google Dorks** sont des requêtes avancées permettant d’exploiter les opérateurs de recherche Google pour trouver des informations spécifiques non visibles via une recherche classique.

#### 🔧 Exemples d'opérateurs utiles :

- `site:` – Recherche sur un site spécifique  
  `site:instagram.com intext:"elonmusk"`

- `intext:` – Recherche d’un mot dans le contenu des pages  
  `intext:"confidentiel"`

- `intitle:` – Recherche dans le titre des pages  
  `intitle:"index of /admin"`

- `filetype:` – Recherche de types de fichiers spécifiques  
  `filetype:pdf "rapport financier"`

- `inurl:` – Recherche de mots-clés dans les URL  
  `inurl:"/login"`

- `cache:` – Affiche la version en cache d’une page  
  `cache:example.com`


#### Ressources :
- [Google Hacking Database (GHDB)](https://www.exploit-db.com/google-hacking-database)

- [Cheat Sheet Google Dorks](https://www.googlehackingdb.com/)

- [Google Hacking](https://repository.root-me.org/Exploitation%20-%20Web/FR%20-%20Le%20Piratage%20avec%20Google.pdf)


### Recherche par image et Analyse d'image & métadonnées

Ce qu’il faut retenir dans la recherche par image, c’est que parfois ça se joue au pixel prêt dans la recherche :

- [Google Images](https://images.google.com) – L'un des moteurs les plus utilisés pour la recherche d’images.
- [Yandex Images](https://yandex.com/images/) – Très performant pour retrouver des visages, objets et lieux.
- [TinEye](https://tineye.com) – Recherche d’images par empreinte numérique (hash), très utile pour traquer les copies.
- [Bing Visual Search](https://www.bing.com/visualsearch) – Recherche d'objets ou de scènes via l'image.


* [Aperi'Solve](https://www.aperisolve.com/) : Métadonnées, couches, hash, texte caché. Fournit un rapport complet sur les métas data et les données cachées d’une image.

* [Steghide (Linux)](https://www.geeksforgeeks.org/how-to-install-steghide-tool-in-linux/) : Quand les fichiers sont trop gros, ils ne passent pas sur Aperi'Solve.

	Lien de tuto : https://linuxhint.com/steghide-beginners-tutorial/

	```bash
	# Installation
	sudo apt-get install steghide -y
	# Permet d’extraire tout docs cachés dans une image
	steghide extract -sf image.jpeg 
	```



* [ExifTool](https://exif.tools/)

* ExifTool (Linux) : 

	```bash
	sudo apt install libimage-exiftool-perl
	exiftool -UserComment="Texte ou code" image.png
	
	# (Exemple) Pour insérer des exif dans un fichier : 
	
	exiftool -UserComment="526574726f757665206d6f6920696369203a2034382e3837323938393739313736393136342c20322e33343038333435323232383835323134" le_fraudeur_en_cavale.png    

	# OU

	exiftool -UserComment="MzpzZ4XdsAcHixN" le_fraudeur_en_cavale.png
	```



* [zsteg](https://github.com/zed-0xff/zsteg), binwalk, steghide : Outils de stéganographie.


### Fichiers Audio & MP3

* [TagMP3](https://tagmp3.net/) : Voir l'image stockée dans un fichier audio.

* [MP3Tag](https://www.mp3tag.de/en/dodownload64.html) : Logiciel de gestion des tags + Meilleur logiciel pour association et dissociation d'image dans un mp3

* [OnlineConverter]( https://www.onlineconverter.com/add-image-to-mp3) : Insérer une image dans un mp3

### Recherche sur pseudonymes et Pivot RS

Le Pivot RS (Pivot de Réseaux Sociaux) est une technique d’investigation OSINT qui consiste à exploiter une information trouvée sur un réseau social pour naviguer vers d'autres données ou plateformes associées, afin de reconstituer l’identité numérique d’une cible.

* [Sherlock Linux](https://github.com/sherlock-project/sherlock) : Script Python pour rechercher un pseudo sur des centaines de plateformes.

	Pour l'installation : https://sherlockproject.xyz/installation


	```bash
	sudo apt install sherlock
	sherlock user123
	```

* [What's My Name](https://whatsmyname.app/) : Alternative web à Sherlock.

* [Name Check Up](https://namecheckup.com/)

* [UserSearch](https://usersearch.com/) : Recherche de pseudonymes, d'adresses e-mail et de numéros de téléphone avec des sources de données premium intégrées dans une même plateforme. Certaines recherches de pseudonymes sont accessibles sans compte ; l'accès complet nécessite un compte et les données premium sont payantes.

* L'ensemble des Réseaux Sociaux :
	* Facebook
	* X (anciennement Twitter)
	* Instagram
	* LinkedIn
	* Mastodon
	* Pinterest
	* Discord
	* Reddit

* Les plateformes/applications ayant un site : 
	* Strava
	* Spotify
	* ....

### Décryptage & décodage

* [CyberChef](https://gchq.github.io/CyberChef/) : permet de très facilement appliquer des fonctions d'encodage, décodage, compression, décompression, chiffrement et déchiffrement sur une donnée.

* [dCode](https://www.dcode.fr/) : Déchiffrement, stéganographie, cryptanalyse.

* [ConvertString - Hex](https://www.convertstring.com/fr/EncodeDecode/HexDecode) : Déchiffrement/Chiffrement hexadécimal

* [LaToileScoute Decodeur](https://latoilescoute.net/decodeur) : Toute sorte de codage


### Autres outils utiles

* [Sunders](https://sunders.uber.space/) : Accès aux caméras IP ouvertes dans le monde.

* [RebaseData](https://www.rebasedata.com/convert-csv-to-sqlite-online) : Convertir CSV en base SQLite.

* [ASCII Art Generator](https://patorjk.com/software/taag/#p=display&f=Graffiti&t=Type%20Something)

* [What 3 words](https://what3words.com/) : Lieu décrit avec 3 mots. Associer n'importe quelle adresse à 3 mots précis.



## Bonnes pratiques OSINT

* Toujours croiser les sources.

* Utiliser des VPN (Proton VPN par exemple) et naviguer en privé.

* Rester éthique et légal dans les investigations.

* Garder une trace des outils et méthodes utilisés pour faciliter la rédaction de rapports.

## Plateformes d'entraînement
L’objectif des challenges OSINT est de découvrir les outils et techniques de collecte d’informations à travers des cas pratiques.

Plateformes recommandées :

* [OSINTOPIA](https://ozint.eu/)
* [OZINT - CyberSécurité](https://cybersecurite.forge.apps.education.fr/cyber/4.Sites_challenges/OZINT/)
* [OSINT-FR](https://osintfr.com/)
* [The Osint Project](https://the-osint-project.fr/)

Conseils : 

	Ne pas hésitez à rejoindre les Discords associés à ces plateformes pour pouvoir échanger les bests pratices et avoir de l'aide quand on est bloqué.

## Sitographie

* https://guardia.school/boite-a-outils/quest-ce-que-losint.html
* https://github.com/NotLoBi/NotLoBi
* https://start.me/p/rxRbpo/cti
* https://www.youtube.com/watch?v=rTCwJFkuxvI






























