Rentrons maintenant dans les détails techniques du projet. 

### Description du fonctionnement général de l'application

Une difficulté majeure dans le travail d'un développeur est de reprendre un code existant. De nombreux programmes suivent une structure anarchique qui rend leur maintenance compliquée sur le long terme. C'est une des raisons pour laquelle des frameworks spécifiques ont été élaborés et notre application todo-list respecte un _design pattern_ répandu: l'achitecture MVC. (**Modèle - View - Controlleur**) Cela nous a permis d'en comprendre le fonctionnement rapidement et faciliter la correction des bugs puis la mise en place des tests unitaires.  

Essayons de comprendre cette architecture et surtout comment elle est utilisée dans notre application. 

* Tout d'abord, la partie de l'application _View_ a accès au DOM et s'occupe de tout le rendu visuel. Les évènements provoqués par l'utilisateur comme les cliques ou la presse de certaines touches du clavier sont enregistrés dans le _View_ puis redistribués dans les autres parties de l'application pour transmettre l'information.  Par exemple lorsqu'un utilisateur entre une nouvelle tâche dans l'input en haut de la liste, le _View_ va notifier le _Controlleur_ avec un évènement qui va à son tour modifier le Modèle_. 

* Le _Modèle_ est l'endroit ou toutes les données sont stockées. Il peut communiquer avec une BDD ou d'autres espaces de stockage comme le localStorage du navigateur. Dans notre application il contient la liste des tâches et un certains nombre de méthodes pour agir dessus, comme des filtres pour montrer les tâches actives ou complétées. 

* Le _Controlleur_ gère la transition des informations entre le _Modèle_ et le _View_. Prenons l'exemple de la création d'une tâche. Quand l'utilisateur appuie sur la touche 'Entrée' dans le champs d'ajout de tâches, cet évènement est envoyé vers le _Controlleur_ qui va modifier le _Modèle_ en ajoutant une tâche à ce dernier. Le _Controlleur_ se charge également de commander le _View_ de vider le champs d'ajout de tâche. C'est un bel exemple du rôle de chef d'orchestre du _Controlleur_.  Voici la méthode 'addItem' du _Controlleur_ appelée lors de l'évènement d'ajout d'une tâche: 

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


### Le principe des tests unitaires

Nous avons fait appel à la bibliothèque de tests Jasmine pour s'assurer du bon fonctionnement de l'application et éviter les bugs présents ou futurs. Les tests sont rédigés en JavaScript et sont contenus dans le fichier 'ControllerSpec.js'. Il suffit d'ouvrir SpecRunner.html dans un navigateur pour avoir accès aux résultats des tests. 

La rédaction des tests est facilitée par la syntaxe claire de Jasmine expliquée en détail dans [la documentation officielle](https://jasmine.github.io/tutorials/your_first_suite). 

Prenons l'exemple du test suivant: 

```
		it('should add a new todo to the view', function () {
			setUpModel([]);

			subject.setView('');

			model.read.and.callFake(function (callback) {
				callback([{
					title: 'a new todo',
					completed: false
				}]);
			});

			view.trigger('newTodo', 'a new todo');

			expect(model.read).toHaveBeenCalled();
			expect(view.render).toHaveBeenCalledWith('showEntries', [{
				title: 'a new todo',
				completed: false
			}]);
		});
```

Le nom de ce test ou 'spec' est: 'should add a new todo to the view'. Il doit donc vérifier que le _View_ prenne bien en compte l'ajout d'une nouvelle tâche. Pour cela, on va introduire un nouveau _Modèle_ et _View_ vide, puis ajouter une tâche dans chacun de ces éléments. Lorsque la méthode 'view.render' est appelée, elle doit contenir la nouvelle tâche uniquement. Le résultat attendu par le test est introduit par la méthode 'expect'. 

Voila comment fonctionne un test unitaire. Nous en avons créé pour les fonctionnalités à tester pour assurer le bon fonctionnement de l'application. De nouveaux tests doivent être ajoutés régulièrement, souvent en même temps que le développement de nouvelles fonctionnalités. 








