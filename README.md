# 🎓 Edunode — Système de Gestion Scolaire

> Application web de gestion scolaire complète, développée avec **Python Flask** et **Microsoft SQL Server**. Elle propose trois espaces distincts : Administrateur, Professeur et Étudiant.

---

## 📸 Aperçu de l'Application

### Page de Connexion
![Page de connexion Edunode](screenshots/login.png)

### Tableau de Bord Administrateur
![Dashboard Admin](screenshots/admin_synthese.png)

### Tableau de Bord Étudiant
![Dashboard Étudiant](screenshots/student_dashboard.png)

---

## 🏗️ Architecture du Projet

```
BDD2_Projet/
│
├── app.py                    # Point d'entrée Flask
├── config.py                 # Configuration (BDD, clé secrète)
├── database.py               # Connexion pyodbc à SQL Server
│
├── models/
│   └── queries.py            # Toutes les requêtes SQL (CRUD complet)
│
├── routes/
│   ├── auth.py               # Routes d'authentification (login/logout)
│   └── dashboards.py         # Routes des tableaux de bord (admin/prof/étudiant)
│
├── templates/
│   ├── base.html             # Template de base (navbar, thème, scripts)
│   ├── login.html            # Page de connexion
│   ├── dashboard_admin.html  # Dashboard administrateur (5 onglets)
│   ├── dashboard_student.html# Dashboard étudiant
│   ├── dashboard_teacher.html# Dashboard professeur
│   └── prof_course_detail.html# Détail d'un cours (prof)
│
├── static/                   # Assets CSS/JS statiques
├── Documentation/
│   └── ScriptSQL.sql         # Script de création de la base de données
└── test_data.sql             # Données de test
```

---

## ⚙️ Fonctionnalités

### 👤 Espace Administrateur
| Fonctionnalité | Détail |
|---|---|
| **Synthèse** | Statistiques globales + graphique répartition par filière |
| **Étudiants** | CRUD complet (créer, modifier, supprimer), export CSV |
| **Professeurs** | CRUD complet (créer, modifier, supprimer) |
| **Classes & Filières** | Liste des classes + CRUD filières (ajouter, supprimer) |
| **Absences** | CRUD absences, basculer justifiée/non, stats en temps réel |

### 👨‍🏫 Espace Professeur
- Liste des cours enseignés avec statistiques
- Détail d'un cours : notes étudiants, classement, distribution
- Saisie de notes par évaluation
- Création d'évaluations (Examen, Exposé, Projet, Rattrapage)

### 👨‍🎓 Espace Étudiant
- Notes par matière avec coefficients
- Moyenne générale, matière forte, matière faible
- Classement dans la classe
- Crédits obtenus

---

## 🛠️ Prérequis

| Technologie | Version minimale |
|---|---|
| Python | 3.10+ |
| Microsoft SQL Server | 2017+ |
| ODBC Driver for SQL Server | 17+ |
| pip | Inclus avec Python |

---

## 🚀 Installation Pas à Pas

### Étape 1 — Cloner le dépôt

```bash
git clone https://github.com/ahmadouniass/Gestion-scolaire.git
cd Gestion-scolaire
```

### Étape 2 — Créer un environnement virtuel Python

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux / macOS
python3 -m venv venv
source venv/bin/activate
```

### Étape 3 — Installer les dépendances

```bash
pip install flask pyodbc
```

> **Dépendances utilisées :**
> - `flask` — Framework web
> - `pyodbc` — Connecteur Python ↔ SQL Server

### Étape 4 — Installer le Driver ODBC SQL Server

Téléchargez et installez **ODBC Driver 17 for SQL Server** depuis Microsoft :

🔗 [https://learn.microsoft.com/fr-fr/sql/connect/odbc/download-odbc-driver-for-sql-server](https://learn.microsoft.com/fr-fr/sql/connect/odbc/download-odbc-driver-for-sql-server)

Vérifiez l'installation via **Administrateur de sources de données ODBC** (Windows) ou :

```bash
# Linux
odbcinst -j
```

---

## 🗄️ Configuration de la Base de Données SQL Server

### Étape 5 — Créer l'instance SQL Server

1. Installez **SQL Server Express** (gratuit) ou SQL Server Developer depuis :
   🔗 [https://www.microsoft.com/fr-fr/sql-server/sql-server-downloads](https://www.microsoft.com/fr-fr/sql-server/sql-server-downloads)

2. Lors de l'installation, notez :
   - Le **nom de l'instance** (ex: `.\SQLEXPRESS` ou `.\BDD2_PROJET`)
   - Le mode d'authentification choisi (**SQL Server** recommandé)

### Étape 6 — Créer la base de données et les tables

Ouvrez **SQL Server Management Studio (SSMS)** ou **Azure Data Studio**, puis exécutez dans l'ordre :

```sql
-- 1. Créer la base
CREATE DATABASE BDD2_Projet;
GO
USE BDD2_Projet;
GO
```

Ensuite, exécutez le script complet de création des tables :

```bash
# Dans SSMS : Fichier > Ouvrir > Documentation/ScriptSQL.sql
# Puis F5 pour exécuter
```

### Étape 7 — Créer un utilisateur SQL Server pour l'application

```sql
-- Créer l'utilisateur
CREATE LOGIN UserFlask WITH PASSWORD = 'ISE2_2026';
USE BDD2_Projet;
CREATE USER UserFlask FOR LOGIN UserFlask;

-- Donner les droits nécessaires
ALTER ROLE db_datareader ADD MEMBER UserFlask;
ALTER ROLE db_datawriter ADD MEMBER UserFlask;
GRANT EXECUTE TO UserFlask;
GO
```

### Étape 8 — Insérer les données de test (optionnel)

```sql
-- Dans SSMS, exécutez :
-- test_data.sql
```

Cela crée :
| Rôle | Email | Mot de passe |
|---|---|---|
| Administrateur | `admin1@ecole.com` | `1234` |
| Étudiant | `etudiant1@ecole.com` | `1234` |
| Étudiant | `etudiant2@ecole.com` | `1234` |
| Professeur | `professeur1@ecole.com` | `1234` |

---

## 🔧 Configuration de l'Application Flask

### Étape 9 — Modifier `config.py`

```python
class Config:
    SECRET_KEY = 'votre_clé_secrète_ici'

    # Nom de l'instance SQL Server (ex: .\SQLEXPRESS ou .\BDD2_PROJET)
    SQL_SERVER  = os.environ.get('SQL_SERVER')  or '.\\BDD2_PROJET'

    # Nom de la base de données
    SQL_DATABASE = os.environ.get('SQL_DATABASE') or 'BDD2_Projet'

    # Compte SQL Server créé à l'étape 7
    SQL_UID = os.environ.get('SQL_UID') or 'UserFlask'
    SQL_PWD = os.environ.get('SQL_PWD') or 'ISE2_2026'
```

> **Astuce** : Pour utiliser **Windows Authentication** (sans login/mot de passe SQL), laissez `SQL_UID` et `SQL_PWD` vides et la chaîne de connexion utilisera `Trusted_Connection=yes` automatiquement.

### Étape 10 — Vérifier la connexion

```python
# Testez la connexion depuis Python :
python -c "from database import get_db_connection; conn = get_db_connection(); print('OK' if conn else 'ERREUR')"
```

---

## ▶️ Lancer l'Application

```bash
# Mode développement (rechargement automatique)
python app.py
```

Accédez ensuite à : **[http://127.0.0.1:5000](http://127.0.0.1:5000)**

```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

---

## 🌐 Déploiement en Production

### Option A — Serveur Windows avec Waitress

```bash
pip install waitress

# Lancer avec waitress (WSGI production)
waitress-serve --host=0.0.0.0 --port=8080 app:app
```

### Option B — Serveur Linux avec Gunicorn + Nginx

```bash
pip install gunicorn

# Lancer Gunicorn
gunicorn -w 4 -b 0.0.0.0:8000 app:app
```

Configuration Nginx (exemple) :

```nginx
server {
    listen 80;
    server_name votre-domaine.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Option C — Variables d'environnement (production sécurisée)

Ne jamais mettre les mots de passe en clair dans le code. Utilisez des variables d'environnement :

```bash
# Windows (PowerShell)
$env:SQL_SERVER   = ".\SQLEXPRESS"
$env:SQL_DATABASE = "BDD2_Projet"
$env:SQL_UID      = "UserFlask"
$env:SQL_PWD      = "VotreMotDePasseSecurisé"
$env:SECRET_KEY   = "une_clé_aléatoire_très_longue"

# Linux / macOS
export SQL_SERVER="localhost\SQLEXPRESS"
export SQL_DATABASE="BDD2_Projet"
export SQL_UID="UserFlask"
export SQL_PWD="VotreMotDePasseSecurisé"
export SECRET_KEY="une_clé_aléatoire_très_longue"
```

---

## 🗃️ Schéma de la Base de Données

```
Utilisateur (idUtilisateur, Email, MotDePasse, Role)
    │
    ├── Etudiant (idEtudiant, Matricule, Nom, Prenom, Sexe, DateNaissance, ...)
    │       └── Inscription (idInscription, AnneeAcademique, Classe, Redoublant)
    │               ├── Note (Note, Valide, Session)
    │               └── Absences (DateSeance, NbHeure, Justifier)
    │
    ├── Professeur (idProfesseur, NomProfesseur, Grade, Statut, ...)
    │       └── Enseignement (Programme, ModeCours)
    │               ├── Evaluation (TypeEvaluation, Coefficient, DateEvaluation)
    │               └── Absences
    │
    └── Administrateur (idAdministrateur, Nom, TypeAdmin, ...)

Filiere (idFiliere, NomFiliere, Description)
    └── Classe (idClasse, NomClasse)

Matiere (idMatiere, NomMatiere)
    └── Programme (Classe, Matiere, AnneeAcademique, Semestre, Credit)

AnneeAcademique (idAnneeacademique, Libelle, DateDebut, DateFin)
```

---

## 🔐 Système d'Authentification

Le système utilise les **sessions Flask** pour la gestion des rôles.

| Rôle | Accès |
|---|---|
| `admin` | Dashboard admin complet (CRUD étudiants, profs, filières, absences) |
| `professeur` | Cours, évaluations, saisie de notes |
| `etudiant` | Notes, classement, statistiques personnelles |

Chaque route protégée utilise le décorateur `@role_required('role')` :

```python
@dashboards_bp.route('/admin/students')
@role_required('admin')
def admin_students():
    ...
```

---

## 🐛 Résolution des Problèmes Courants

### ❌ `pyodbc.Error: ('IM002', '...Data source name not found...')`

**Cause** : Le driver ODBC n'est pas installé ou mal configuré.

**Solution** :
1. Installez ODBC Driver 17 for SQL Server
2. Vérifiez le nom exact du driver dans `config.py` :
   ```python
   # Le nom exact doit correspondre à ce qui est installé
   "DRIVER={ODBC Driver 17 for SQL Server}"
   ```

### ❌ `pyodbc.OperationalError: ('08001', '...Login failed...')`

**Cause** : Mauvais nom d'utilisateur ou mot de passe SQL.

**Solution** :
1. Vérifiez que le login `UserFlask` existe dans SQL Server
2. Activez l'**authentification SQL Server** dans les propriétés du serveur SSMS

### ❌ `BuildError: Could not build url for endpoint...`

**Cause** : Une route est manquante ou le décorateur `role_required` ne préserve pas les noms de fonctions.

**Solution** : Assurez-vous que `functools.wraps` est utilisé dans le décorateur :
```python
import functools

def role_required(role):
    def decorator(f):
        @functools.wraps(f)   # ← Indispensable !
        def wrapped_function(*args, **kwargs):
            ...
        return wrapped_function
    return decorator
```

### ❌ `werkzeug.routing.exceptions.MethodNotAllowed`

**Cause** : Envoi d'une requête POST sur une route GET (ou vice-versa).

**Solution** : Vérifiez que les formulaires HTML utilisent `method="POST"` et que la route Flask accepte `methods=['POST']`.

---

## 📋 Routes de l'API

### Authentification
| Méthode | Route | Description |
|---|---|---|
| GET/POST | `/login` | Page de connexion |
| GET | `/logout` | Déconnexion |

### Administrateur
| Méthode | Route | Description |
|---|---|---|
| GET | `/admin/students` | Dashboard admin |
| GET | `/admin/export_students` | Export CSV étudiants |
| POST | `/admin/add_student` | Créer un étudiant |
| POST | `/admin/edit_student/<id>` | Modifier un étudiant |
| POST | `/admin/delete_student/<id>` | Supprimer un étudiant |
| POST | `/admin/add_teacher` | Créer un professeur |
| POST | `/admin/edit_teacher/<id>` | Modifier un professeur |
| POST | `/admin/delete_teacher/<id>` | Supprimer un professeur |
| POST | `/admin/add_filiere` | Créer une filière |
| POST | `/admin/delete_filiere/<id>` | Supprimer une filière |
| POST | `/admin/add_absence` | Enregistrer une absence |
| POST | `/admin/delete_absence/<id>` | Supprimer une absence |
| POST | `/admin/toggle_absence/<id>` | Basculer justification |

### Professeur
| Méthode | Route | Description |
|---|---|---|
| GET | `/prof/courses` | Dashboard professeur |
| GET | `/prof/course/<id>` | Détail d'un cours |
| POST | `/prof/course/<id>/add_evaluation` | Créer une évaluation |
| POST | `/prof/evaluation/<id>/saisie_notes` | Saisir des notes |

### Étudiant
| Méthode | Route | Description |
|---|---|---|
| GET | `/student/notes` | Dashboard étudiant |
| POST | `/student/update_profile` | Mettre à jour le profil |

---

## 👥 Équipe & Contexte

Projet développé dans le cadre du cours **BDD2** (Bases de Données 2).

- **Stack** : Python 3 · Flask · SQL Server · HTML/CSS/JavaScript
- **Design** : Mode clair/sombre, responsive, DataTables, Chart.js

---

## 📄 Licence

Ce projet est à usage pédagogique. Tous droits réservés.
