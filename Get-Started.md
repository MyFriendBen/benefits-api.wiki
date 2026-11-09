# Get Started

The following are instructions on how to set up your development environment.

## Backend

### Clone

1. `cd` into the directory that you want to have the project in
1. Run: `git clone https://github.com/MyFriendBen/benefits-api.git`
1. `cd` into the cloned repo

### Install Dependencies

- Make sure you have python installed before you begin
- The version 3.12 has been working for me with the full setup process
- Recommend to use `pyenv` for easy version management: https://github.com/pyenv/pyenv

1. Run: `python -m venv venv` or if using pyenv, determine the global python version set using `pyenv which python` then use that path to run `{path} -m venv venv`. Keep the name `venv/` at the repo root; `make setup` and the pre-commit hook look for it there.
1. Activate the virtual environment. It differs by operating system, so instructions are: https://python.land/virtual-environments/virtualenv
1. Run: `make setup`. This installs `requirements-dev.txt` (the app's dependencies plus black and pre-commit) and turns on a pre-commit hook that runs black on staged Python files. To skip the hook, run `pip install -r requirements-dev.txt` instead. See "Pre-commit hook" in the [README](https://github.com/MyFriendBen/benefits-api#pre-commit-hook).
    1. You may have to set up your database first (see steps below) in order for all of the dependencies to install successfully

### Set Up Database

1. Download PostgreSQL: https://www.postgresql.org/download/
1. Download the GUI tool pgAdmin and create an account / log in
1. Create a new server (with Host 'localhost')
1. Create a new user and password: https://www.guru99.com/postgresql-create-alter-add-user.html
1. Create a database named `benefits_db` and give the user permissions.

### Heroku CLI

1. `brew install heroku/brew/heroku`
1. `heroku login`
1. You should be all set to run migrations in staging

### Environment Variables

1. Create a `.env` file in the `benefits-api` directory
1. Add the following environment variables (see: "Backend ENV Vars" in our 1Password Engineering vault)
   - `SECRET_KEY`: A random string that is used for hashing
   - `DB_NAME`: The name that you gave the database
   - `DB_USER`: The name of the user that has access to the database
   - `DB_PASS`: The password of the user that has access to the database
   - `DJANGO_DEBUG`: Turns the backend into debug mode. Set to `True` while developing 
   - `GOOGLE_APPLICATION_CREDENTIALS`: A Google service account with access to spreadsheets and translate
   - `ALLOW_TRANSLATION_IMPORT`: Set to `True`. This is to prevent you from importing translations into prod from another environment
   - `FRONTEND_DOMAIN`: The domain of the frontend that the API is serving (probably http://localhost:3000 while developing)
   - `POLICY_ENGINE_CLIENT_ID`: The client ID for the Policy Engine API
   - `POLICY_ENGINE_CLIENT_SECRET`: The Policy Engine API token
   - `HUD_API_TOKEN`: Token for the AMI income limit API (Visit https://www.huduser.gov/hudapi/public/register, Sign up for an account, Select "Income Limits" and "Fair Market Rent" Datasets, Log in and click "Create New Token", Copy your token here)
   - `SENDGRID` [OPTIONAL]: A SendGrid API key if you want to send emails
   - `EMAIL_FROM` [OPTIONAL]: The email you want to send emails from
   - `TWILIO_SID` [OPTIONAL]: The Twilio SID if you want to send texts
   - `TWILIO_TOKEN` [OPTIONAL]: The Twilio token if you want to send texts
   - `TWILIO_PHONE_NUMBER` [OPTIONAL]: The Twilio phone number if you want to send texts
   - `HUBSPOT_CENTRAL` [OPTIONAL]: The HubSpot token if you want to send contacts to HubSpot
   - `BREVO_API_KEY` [OPTIONAL]: The Brevo token if you want to send contacts to Brevo
   - `REDIS_URL` [OPTIONAL]: set this equal to `redis://127.0.0.1:6379/1` for testing the Redis cache locally. Without it, the API uses an in-memory cache
   - `REWIRING_AMERICA_API_KEY`
   - `GOOGLE_MAPS_API_KEY`
   - `DEV_API_KEY`
   - `AI_SERVICE_URL`
   - `AI_SERVICE_TOKEN`

Note: You will need to get some of these values from a dev. They should be able to share certain values (such as the `GOOGLE_APPLICATION_CREDENTIALS`) with you via 1password.

### Run Some Commands

1. Run: `python manage.py migrate`
1. Run: `python manage.py createsuperuser` and create an admin account.
1. Run: `python manage.py runserver`

### Admin Portal Setup

**Add a new auth token for your user**
1. Go to http://localhost:8000/admin/authtoken/tokenproxy/
1. Click the `+` in the top right
1. Select the user that you just created > Save
1. Copy the API key for later use as the `REACT_APP_API_KEY` in the frontend `benefits-calculator` .env file

**Add a new placeholder white label**
1. Go to http://localhost:8000/admin/screener/whitelabel/
1. Click on the `+`
1. Add a white label with the name `Default` and the code `_default`
1. Hit Save

### More Commands

1. Go to https://github.com/MyFriendBen/mfb-translations/tree/main/translations
1. Download the most recent json file, or clone the repo
1. Run: `python manage.py bulk_import < path/to/the/file/that/you/just/downloaded.json`
1. If the above command throws an error than run it again. IDK why, but it worked for me the second time
1. Run: `python manage.py add_config --all`
1. Run: `python manage.py runserver` again if you stopped the server

## Frontend

See `benefits-calculator` [README](https://github.com/MyFriendBen/benefits-calculator#set-up-benefits-calculator-front-end-part).