* environnement correctement configure : VSCodium
* lancer le backend : Flask
* lancer le frontend : React 


# 1. Configurer l'Environnement



### Prerequis

- Python et pip 
- Node.js et nmp


### Les dependances Backend

> ```cd backend
> python -m venv venv; venv\Scripts\activate
> pip isnstall Flask; pip install Flask-SQLAlchemy
> pip freeze > requirements.txt
> pip install -r requirements.txt
> ```



```
cd backend
python app.py
```




> Creer la base de donnees

> - `flask shell`

> ```from app import db
> db.create_all()
> exit()
> ```

> lancer l'application

> - `flask run`

Le backend devrait maintenant être disponible sur http://127.0.0.1:5000.




### Les dependances Frontend


> - `cd frontend`

> Installez les dépendances Node.js

> - `npm install`

> Démarrez le serveur de développement React

> - `npm start`

# Tester l'Application


Backend
-------

Postman ou curl pour effectuer des requêtes HTTP.

`curl http://127.0.0.1:5000/api/albums
`
Vous devriez recevoir une réponse JSON contenant la liste des albums


Frontend
--------

Pour tester votre application, vous devez d'abord vous assurer que votre environnement de développement est correctement configuré, puis lancer le backend (Flask) et le frontend (React) de manière à ce qu'ils fonctionnent ensemble. Voici les étapes détaillées pour tester votre application Jukebox.
1. Configurer l'Environnement
Prérequis

    Python et pip installés sur votre machine.
    Node.js et npm installés sur votre machine.

Installer les Dépendances Backend

    Ouvrez votre terminal et naviguez vers le répertoire backend.

    Créez un environnement virtuel (optionnel mais recommandé).

    sh

python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate

Installez les dépendances à partir du fichier requirements.txt.

sh

pip install -r requirements.txt

Si vous n'avez pas encore créé le fichier requirements.txt, ajoutez-y les dépendances suivantes :

Flask
Flask-SQLAlchemy

Créez la base de données SQLite.

sh

flask shell

Dans le shell interactif, exécutez :

python

from app import db
db.create_all()
exit()

Démarrez le serveur Flask.

sh

    flask run

    Le backend devrait maintenant être disponible sur http://127.0.0.1:5000.

Installer les Dépendances Frontend

    Ouvrez un nouveau terminal et naviguez vers le répertoire frontend.

    Installez les dépendances Node.js.

    sh

npm install

Démarrez le serveur de développement React.

sh

    npm start

    Le frontend devrait maintenant être disponible sur http://localhost:3000.

2. Tester l'Application
Backend

    Testez les endpoints API pour vous assurer qu'ils fonctionnent. Vous pouvez utiliser un outil comme Postman ou curl pour effectuer des requêtes HTTP.
        Par exemple, pour tester l'obtention de tous les albums :

    sh

    curl http://127.0.0.1:5000/api/albums

    Vous devriez recevoir une réponse JSON contenant la liste des albums.

Frontend

    Ouvrez votre navigateur et allez à http://localhost:3000.
    Vous devriez voir l'interface utilisateur de votre application Jukebox.
    Testez les différentes fonctionnalités :
        Affichage des albums et des morceaux.
        Entrée d'un code de morceau et ajout à la playlist.
        Affichage de la playlist mise à jour.
