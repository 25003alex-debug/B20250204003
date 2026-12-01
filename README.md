# Website Portofóliu Pessoál (Django + MySQL/MariaDB)

## Rekezitu
- Python 3.12 ba leten
- MariaDB 10.11 ba leten (rekomenda 11.4 LTS) ka MySQL 8.4 ba leten
- MariaDB 10.4 husi XAMPP **la serve**

## Instalasaun (Windows)

### 1. Instala MariaDB foun
1. Download husi https://mariadb.org/download/ (11.4 LTS, Windows MSI).
2. Bainhira instala, kria password ba root no hili **port 3307**.

### 2. Kria database
Loke "MariaDB Command Prompt" husi versaun foun (Start menu):

    mysql -u root -p -P 3307
    CREATE DATABASE db_portfolio CHARACTER SET utf8mb4;
    exit

### 3. Tau projetu
Extract ZIP iha `C:\portfolio_project\`. Depois loke CMD:

    cd C:\portfolio_project\portfolio_tetun
    ..\venv\Scripts\activate
    pip install -r requirements.txt

(Se la iha venv: `python -m venv venv` depois `venv\Scripts\activate`.)

### 4. Hatama password database
Loke `config\settings.py`, buka `DATABASES`, hakerek password iha aspas ikus:

    "PASSWORD": os.environ.get("DB_PASSWORD", "ita_nia_password"),

Se port la'ós 3307, muda mós `PORT`.

### 5. Kria tabela, admin no hahú website

    python manage.py migrate
    python manage.py createsuperuser
    python manage.py seed_demo
    python manage.py runserver

`seed_demo` opsionál: hatama dadus **ezemplu** de'it.

- Website: http://127.0.0.1:8000/
- Admin:   http://127.0.0.1:8000/admin/

## Oinsá uza Admin
Admin uza lian Portugés (Django la iha tradusaun Tetun).
1. **Perfil**: troka naran, títulu, fotografia, biografia, email, telefone.
2. **Edukasaun, Abilidade, Projetu, Esperiénsia**: adisiona, edita, hamoos.
3. **Mensajen visitante**: lee mensajen, depois marka "lee ona".
4. Logout: botão iha parte leten.

Menu "Experience" mosu de'it se iha dadus esperiénsia.

## Estrutura
    config/        konfigurasaun (settings, urls)
    portfolio/     models, views, forms, admin, tests
    templates/     pájina HTML
    static/        CSS, JavaScript, Bootstrap 5.3.3 (la presiza internet)
    media/         fotografia ne'ebé upload

## Testa

    python manage.py test portfolio

## Erru baibain
| Erru | Solusaun |
|------|----------|
| `MariaDB 10.11 or later is required` | Sei liga ba XAMPP. Verifika PORT = 3307 |
| `Access denied for user 'root'` | Password iha settings.py sala |
| `Can't connect to server` | Servisu MariaDB seidauk la'o (loke Windows Services) |
| `Unknown database` | Halo pasu 2 |

## Nota
Konfigurasaun ne'e ba komputadór lokál. Molok publika iha internet: troka `SECRET_KEY`,
tau `DEBUG = False`, ajusta `ALLOWED_HOSTS`, no konfigura servidór ba static/media.
