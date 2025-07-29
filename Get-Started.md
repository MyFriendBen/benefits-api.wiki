# Get Started

The following are instructions on how to set up the development environment.

## Backend

### Clone

1. `cd` into the directory that you want to have the project in
1. Run: `git clone https://github.com/Gary-Community-Ventures/benefits-api.git`
1. `cd` into the cloned repo

### Install Dependencies

1. Run: `python -m venv venv`
1. Activate the virtual environment. It differs by operating system, so instructions are: https://python.land/virtual-environments/virtualenv
1. Run: `pip install -r requirements.txt`
    1. You may have to set up your database first (see steps below) in order for all of the dependencies to install successfully

### Set Up Database

1. Download PostgreSQL: https://www.postgresql.org/download/
1. Login to pgadmin
1. Create a new user and password: https://www.guru99.com/postgresql-create-alter-add-user.html
1. Create a database and give the user permissions.

### Environment Variables

1. Create a `.env` file
1. Copy/paste the content of "Backend ENV Vars" from our Engineering vault in 1Password

### Run Some Commands

1. Run: `python manage.py migrate`
1. Run: `python manage.py createsuperuser` and create an admin account.
1. Run: `python manage.py runserver`

### Some Admin Stuff

1. Go to http://localhost:8000/admin/authtoken/tokenproxy/
1. Click the `+` in the top right
1. Select the user that you just created
1. Copy the API key for later
1. Go to http://localhost:8000/admin/screener/whitelabel/
1. Click on the `+`
1. Add a white label with the name `Default` and the code `_default`

### More Commands

1. Go to https://github.com/Gary-Community-Ventures/mfb-translations/tree/main/translations
1. Download the most recent json file, or clone the repo
1. Run: `python manage.py bulk_import < path/to/the/file/that/you/just/downloaded.json`
1. If the above command throws an error than run it again. IDK why, but it worked for me the second time
1. Run: `python manage.py add_config --all`
1. Run: `python manage.py runserver` again if you stopped the server

## Frontend

See benefits-calculator [README](https://github.com/Gary-Community-Ventures/benefits-calculator?tab=readme-ov-file#set-up-benefits-calculator-front-end-part)