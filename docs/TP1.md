# TP1 — Préparation des interfaces

## Partie 2 · Organisation du projet

Dans Android Studio, créer le projet avec **Empty Views Activity**, en **Java**, avec des interfaces **XML**. Conserver les noms d’activités et de layouts de la fiche de conception. Pour chaque fichier Java ou XML écrit par le groupe, prévoir dès sa création un commentaire d’en-tête indiquant le projet, le nom du fichier, son rôle et les noms et prénoms des étudiants qui l’ont effectivement développé. Le groupe attribuera les responsabilités avant l’implémentation.

| Activité Java | Layout XML | Rôle à montrer dans le TP1 |
| --- | --- | --- |
| ConnexionActivity | activity_connexion.xml | Ouvrir l’espace du rôle choisi pour la démonstration. |
| MainActivity | activity_main.xml | Afficher et actualiser la liste des incidents. |
| SignalementActivity | activity_signalement.xml | Saisir une description, un lieu, une catégorie et une urgence. |
| DetailIncidentActivity | activity_detail_incident.xml | Consulter l’état, l’historique et les photos d’exemple. |
| CarteIncidentsActivity | activity_carte_incidents.xml | Présenter des emplacements fictifs et ouvrir une fiche. |
| NotificationsActivity | activity_notifications.xml | Sélectionner une notification fictive pour ouvrir l’incident associé. |
| AdministrationActivity | activity_administration.xml | Valider, refuser ou attribuer un signalement de démonstration. |
| InterventionsActivity | activity_interventions.xml | Voir les interventions assignées et actualiser leur état. |
| StatistiquesActivity | activity_statistiques.xml | Compter les incidents résolus dans la collection fictive. |

Les fichiers d’activité portent l’extension .java. Les layouts vont dans res/layout. Prévoir les textes dans res/values/strings.xml, les couleurs dans res/values/colors.xml, et les images et formes dans res/drawable. Appliquer le même thème à tous les écrans.

## Partie 3 · Scénario à démontrer

**Jeu d’essai fictif.** INC-01 est un lampadaire en panne place du Marché, signalé avec une urgence moyenne. INC-02 est une fuite d’eau rue des Écoles, déjà assignée et d’urgence élevée. INC-03 est un dépôt de déchets avenue du Parc, résolu. Initialiser la collection en Java pour la démonstration.

1. Le citoyen ouvre la liste. Une ListView reliée à un ArrayAdapter affiche les trois incidents. Sélectionner INC-02 ouvre sa fiche par Intent explicite. Transmettre l’identifiant avec putExtra et le lire avec getStringExtra. Le bouton Retour ramène à la liste.
2. Depuis la Toolbar, le menu d’options propose « Signaler » et « Actualiser ». Le premier ouvre le formulaire, le second recharge l’affichage de la collection en mémoire. Dans le formulaire, utiliser EditText pour la description et le lieu, Spinner pour la catégorie, RadioButton pour l’urgence et Button pour envoyer. Une description vide doit afficher une erreur et conserver les autres saisies.
3. Le citoyen ajoute un quatrième incident. Après le retour, son signalement apparaît dans la liste. Depuis une ligne de l’espace administrateur, un PopupMenu propose « Valider » ou « Refuser ». Un AlertDialog demande confirmation avant le refus. Annuler conserve l’état initial.
4. L’administrateur attribue INC-01 à un technicien. Celui-ci le passe à « En cours », puis « Résolu ». En revenant sur la fiche, le citoyen retrouve le nouvel état. Utiliser des images fictives dans les ImageView avant/après.
5. Afficher les libellés avec TextView, utiliser au moins deux conteneurs, par exemple ConstraintLayout sur l’accueil et LinearLayout dans le formulaire. Créer une ressource shape pour le fond du badge d’état. Conserver un libellé lisible en plus de la couleur.
6. Utiliser des écouteurs de clic et de sélection pour les boutons, les lignes et les menus. Si le groupe ajoute la planification manuelle d’une intervention, utiliser DatePickerDialog et TimePickerDialog pour saisir son créneau. Le scénario décrit ci-dessus utilise des événements déjà datés.

## Vérifications à effectuer après le développement

- Ouvrir successivement deux identifiants différents et vérifier que chacun affiche sa propre description. Vérifier les retours depuis la liste, la carte et les notifications.
- Ajouter un incident, actualiser la liste et vérifier qu’il apparaît une seule fois. Confirmer puis annuler une opération sur deux cas distincts et comparer les états.
- Sur SignalementActivity, instrumenter onStart, onResume, onPause, onStop et onDestroy. Passer en arrière-plan, revenir et faire pivoter l’écran avec une saisie en cours. Consigner la séquence réellement observée et vérifier que la description, la catégorie et l’urgence sont conservées.
- Vérifier la lisibilité en portrait et paysage, les deux actions du menu, le PopupMenu et l’AlertDialog. Produire l’APK puis tester son installation avant toute remise.

La persistance, le traitement asynchrone, le réseau et les API natives relèvent des étapes suivantes du projet global. Le TP1 prévoit des données fictives. Aucun résultat d’essai ni APK n’est encore disponible.
