* environnement correctement configure : VSCodium
* lancer le baskend : Flask
* lancer le frontend : React 


# 1. Configurer l'Environnement



### Prerequis

- Python et pip 
- Node.js et nmp


### Les dependances Backend

`cd backend`
`python -m venv venv; venv\Scripts\activate`
`pip isnstall Flask; pip install Flask-SQLAlchemy`
`pip freeze > requirements.txt`
`pip install -r requirements.txt`



Creer la base de donnees

- `flask shell`
`from app import db
db.create_all()
exit()
`



### Les dependances Frontend






# Tester l'Application


Backend
-------


Frontend
--------

