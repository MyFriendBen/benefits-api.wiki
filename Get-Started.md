# Get Started

The following are instructions on how to set up the development environment.

## Backend

### Clone

1. Run: `git clone https://github.com/Gary-Community-Ventures/benefits-api.git`

### Install Dependencies

1. Run: `python -m venv venv`
1. Activate the virtual environment. It differs by operating system, so instructions are: https://python.land/virtual-environments/virtualenv
1. Run: `pip install -r requirements.txt`

### Set Up Database

1. Download PostgreSQL: https://www.postgresql.org/download/
1. Login to pgadmin
1. Create a new user and password: https://www.guru99.com/postgresql-create-alter-add-user.html
1. Create a database and give the user permissions.

### Environment Variables

1. Create a `.env` file
1. Add the following environment variables:
   - `SECRET_KEY`: A random string that is used for hashing
   - `DB_NAME`: The name that you gave the database
   - `DB_USER`: The name of the user that has access to the database
   - `DB_PASS`: The password of the user that has access to the database
   - `DJANGO_DEBUG`: Turns the backend into debug mode. Set to `True` while developing 
   - `GOOGLE_APPLICATION_CREDENTIALS`: A Google service account with access to spreadsheets and translate
   - `ALLOW_TRANSLATION_IMPORT`: Set to `True`. This is to prevent you from importing translations into prod from another environment
   - `FRONTEND_DOMAIN`: The domain of the frontend that the API is serving (probably http://localhost:3000 while developing)
   - `POLICY_ENGINE_CLIENT_ID`: 
   - `POLICY_ENGINE_CLIENT_SECRET`: 
   - `SENDGRID` [OPTIONAL]: A SendGrid API key if you want to send emails
   - `TWILIO_SID` [OPTIONAL]: The Twilio SID if you want to send texts
   - `TWILIO_TOKEN` [OPTIONAL]: The Twilio token if you want to send texts
   - `TWILIO_PHONE_NUMBER` [OPTIONAL]: The Twilio phone number if you want to send texts
   - `HUBSPOT` [OPTIONAL]: The HubSpot token if you want to send contacts to HubSpot
   - `BREVO_API_KEY` [OPTIONAL]: The Brevo token if you want to send contacts to Brevo







