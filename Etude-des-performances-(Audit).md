Imaginons que nous voulions développer notre application dans le futur. Quelles seraient les erreurs à éviter? Comment multiplier des fonctionnalités utiles sans altérer l'expérience utilisateur? Nous avons réalisé un audit d’une plateforme concurrente, http://todolistme.net/ pour tenter de répondre à ces questions. 

### Analyse 

Le test effectué dans l’onglet ‘Network’ de la console de Google Chrome nous révèle des informations importantes. Voici les résultats de la performance globale lors du chargement de la page d'accueil de l’application: (les caches ont été enlevés pour simuler une première visite, et la connection est en WIFI)

* **DOMContent loaded**: 1.86s
* **Load time**: 3.27 s

Conclusion: Le temps de chargement total est supérieur à 3 secondes, ce qui est trop important pour une simple application de todo-list. 

***

Effectuons le même test en simulant le chargement sur un smartphone en connection 3G: (option ‘Fast 3G’)

* **DOMContent loaded**: 5.22 s
* **Load time**: 9.24 s

Conclusion: Le temps de chargement par page de plus de 9 secondes empêche une bonne expérience utilisateur sur un smartphone équipé de ce genre de connection. 

***

Le test de performance dans la console de Google nous permet d’analyser les performances individuelles de chaque élément de l’application. Examinons les causes de ces longs temps de chargement:   

1. Tout d’abord, les images sont les ressources les plus longues à charger. Les sept temps de chargement les plus importants sont occupés par des images. (environ 2.2 secondes au total pour ces 7 images) Par exemple le seul fond d’écran texture.png prend à lui tout seul 558 ms à charger. 

1. Globalement, la connection entre les réseaux sociaux et l’application consomme beaucoup de temps de chargement. Par exemple, le téléchargement du bouton Like de Facebook consomme 287 ms.  Les plugins de Twitter et Google Plus sont également longs à charger avec des appels vers des CDN ou autre fichiers téléchargés. 

1. L’interface utilisateur et plus généralement l’architecture du site (certains effets, icônes et autres éléments) provient de la ressource externe jQuery UI. Le fichier jquery-ui.js est l’élément le plus lourd à télécharger avec plus de 18000 lignes de code. (155 KB) Le choix de faire appel à un template extérieur est pratique pour créer une interface fonctionnelle mais ralentit considérablement l’application. 

1. Les pubs prennent également du temps à charger, et sont à séparer du temps de chargement de l’application. On peut donc enlever environ 200 ms de chargement, ce qui n’est pas négligeable. 


### Recommendations si l’on voulait développer notre application todo-list

**Images**
* Tout d’abord, nous n’aurons pas besoin de ces nombreuses images. (plus de 20 fichiers png) Surtout que ces dernières peuvent souvent être remplacées par du code HTML et CSS. On pense à tous les boutons et surtout à ce fond d’écran texture.png. Si on devait absolument intégrer des images, on pourrait s’arranger pour utiliser uniquement le format SVG. On pourrait utiliser un compresseur comme [Imagecompressor](https://imagecompressor.com/) pour les images les plus lourdes. 

**Interface** 
* Selon moi, le but d’une application todo-list est de se concentrer sur sa liste de choses à faire en évitant les distractions extérieures. Pour cela, je propose de ne pas mettre en place les fonctionnalités de liaison avec les réseaux sociaux. Les liens externes dans le footer sont autant de distractions supprimables également. Ces améliorations seraient bénéfiques à l’expérience utilisateur avec une vitesse de chargement plus importante ainsi qu’une interface plus ‘propre’. 

**Ressources externes**
* Nous pouvons éviter de faire appel à des ressources trop lourdes comme jQuery UI.  Dans notre application, nous chargeons bien quelques fichiers externes pour assurer l’architecture MVC, mais ils sont bien moins lourds. 
