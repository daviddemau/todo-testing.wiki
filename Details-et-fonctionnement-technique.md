Entrons maintenant dans les détails techniques du projet. 

### Description du fonctionnement général de l'application

Une difficulté majeure dans le travail d'un développeur est de reprendre un code existant. De nombreux programmes suivent une structure anarchique qui rend leur maintenance compliquée sur le long terme. C'est une des raisons pour laquelle des frameworks spécifiques ont été élaborés. Notre application respecte par exemple l'architecture MVC. (**Model - View - Controller**) Cela nous a permis d'en comprendre le fonctionnement rapidement, de faciliter la correction des bugs et d'assurer une maintenance avec l'introduction de tests unitaires. 

Essayons de comprendre cette architecture et son mode d'application dans notre programme. 

* Tout d'abord, le _View_ a accès au DOM et s'occupe de tout le rendu visuel. Les évènements provoqués par l'utilisateur comme les clics ou la presse de certaines touches du clavier sont enregistrés dans le _View_ puis redistribués dans les autres parties de l'application pour transmettre l'information.  Par exemple lorsqu'un utilisateur entre une nouvelle tâche dans l'input en haut de la liste, le _View_ va notifier le _Controller_ avec un évènement qui va à son tour modifier le _Model_. 

* Le _Model_ est l'endroit où toutes les données sont stockées. Il peut communiquer avec une BDD ou d'autres espaces de stockage comme le localStorage du navigateur. Dans notre application il contient la liste des tâches et un certain nombre de méthodes comme des filtres pour afficher le status des tâches. (complétées/actives) 

* Le _Controller_ gère la transition des informations entre le _Model_ et le _View_. Prenons l'exemple de la fonction de création d'une tâche. Quand l'utilisateur appuie sur la touche 'Entrée' dans le _View_, un évènement est envoyé vers le _Controller_ qui va ensuite modifier le _Model_ en ajoutant une tâche à ce dernier. Il se charge également d'indiquer au _View_ de vider le champs d'ajout de tâche. Ceci est un bel exemple du rôle de chef d'orchestre du _Controller_.  

Voici la méthode 'addItem' du _Controller_ pour illustrer le propos ci-dessus:  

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

Le nom de ce test ou 'spec' est: 'should add a new todo to the view'. Il doit donc vérifier que le _View_ prenne bien en compte l'ajout d'une nouvelle tâche. Pour cela, on va introduire un nouveau _Model_ et _View_ vide, puis ajouter une tâche dans chacun de ces éléments. Lorsque la méthode 'view.render' est appelée, elle doit contenir la nouvelle tâche uniquement. Le résultat attendu par le test est introduit par la méthode 'expect'. 

Voila comment fonctionne un test unitaire. Nous en avons créé pour les fonctionnalités à tester pour assurer le bon fonctionnement de l'application. De nouveaux tests doivent être ajoutés régulièrement, souvent en même temps que le développement de nouvelles fonctionnalités. 








