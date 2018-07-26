Rentrons maintenant dans les détails techniques du projet. 

### Description du fonctionnement général de l'application

L'application est codée en HTML/CSS et JavaScript. 

Une difficulté majeure du travail de développeur est de reprendre un code existant. De nombreux programmes suivent une structure anarchique qui empêche une collaboration efficace de plusieurs développeurs pour les améliorer et les maintenir sur le long terme. C'est une des raisons pour laquelle des structures spécifiques ont été créées et notre application todo-list respecte une _design pattern_ largement répandue: l'architecture MVC. (**Modèle - Vue - Controlleur**) Cela nous a permis d'en comprendre le fonctionnement rapidement et faciliter la correction des bugs puis la mise en place de tests avec Jasmine. 

Essayons de comprendre cette architecture. 

* Tout d'abord, la partie de l'application _Vue_ a accès au DOM et s'occupe de tout le rendu visuel. Les évènements provoqués par l'utilisateur comme les cliques ou la presse de certaines touches du clavier sont enregistrés dans le _View_ puis redistribués dans les autres parties de l'application pour transmettre l'information.  Par exemple lorsqu'un utilisateur entre une nouvelle tâche dans l'input en haut de la liste, le _Vue_ va notifier le _Controlleur_ avec un évènement qui va à son tour modifier le Modèle_. 

* Le _Modèle_ est l'endroit ou toutes les données sont stockées. Il peut communiquer avec une BDD ou d'autres espaces de stockage comme le localStorage du navigateur. Dans notre application il contient la liste des tâches et un certains nombre de méthodes pour agir dessus, comme des filtres pour montrer les tâches actives ou complétées. 

* Le _Controlleur_ gère la transition des informations entre le _Modèle_ et le _Vue_. Prenons l'exemple de la création d'une tâche. Quand l'utilisateur appuie sur la touche 'Entrée' dans le champs d'ajout de tâches, cet évènement est envoyé vers le _Controlleur_ qui va modifier le _Modèle_ en ajoutant une tâche à ce dernier. Le _Controlleur_ se charge également de commander le _Vue_ de vider le champs d'ajout de tâche. C'est un bel exemple du rôle de chef d'orchestre du _Controlleur_.  Voici la méthode 'addItem' du _Controlleur_ appelée lors de l'évènement d'ajout d'une tâche: 

```
	Controller.prototype.addItem = function (title) {
		var self = this;

		if (title.trim() === '') {
			return;
		}

		self.model.create(title, function () {
			self.view.render('clearNewTodo');
			self._filter(true);
		});
	};
```


### Ajout de tests unitaires

Nous avons fait appel à la bibliothèque de tests Jasmine pour s'assurer du bon fonctionnement de l'application et éviter les bugs présents ou futurs. 

La rédaction des tests est facilitée par la syntaxe claire de Jasmine expliquée en détail dans [la documentation officielle](https://jasmine.github.io/tutorials/your_first_suite). 

Prenons l'exemple de ...







