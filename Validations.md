# Validations

Validations are how MFB detects changes to a program. When testing a program, if a program is displaying the correct eligibility and value, the admin can mark that program as a validation. If the value of that program changes in the future, than you would be notified about it when you run the `validate` command.

## Admin

### Accessing the admin view:

To access the admin view add `?admin=true` to the end of the url on any results page. This will do the following of things:
- Show all programs regardless of eligibility.
- Show the validations associated with that screen.
- Add a login box that the admin can use to mark validations.

Example: https://screener.myfriendben.org/e9e2a906-d689-4198-a37f-78ef703d9c0f/results/benefits?admin=true
![image](https://github.com/user-attachments/assets/4261ee19-7918-432c-adaf-61ae08701a3f)

### Login

To login, enter your email and password used in the Django admin.

_The user must be a staff user to create or delete validations_

_You must log in every time you visit the admin page. If the login box does not say "You are logged in", than you are not logged in._

### Creating a validation

To create a validations follow these steps:
1. Create a screen you want to test a program for.
1. Go to the admin view on the results page.
1. Login.
1. Click "More Info" on the program that you want to validate.
1. If the value is correct, click the "Create Validation" button.

__The screen must be marked as a test to create a validation_

### Remove a validation

To remove a validation, click "Remove Validation" on the program page (the same button used to create the validation).

Sometimes a change in value is expected. To mark a validation as such, remove the validation, and then add it again.

### What things mean

The banner that says "This screen is frozen. Changes you make will not be saved." means that if you go back and edit the screen, than those changes will not be reflected in the results, and will be reverted if you refresh the page. This is to prevent the situation where someone creates a validation, and then someone edits the screen resulting in a different results value.

The green highlighted program boxes mean that a validation passed, while the red highlighted program box means that the validation failed.

The validations category is all of the validations for that screen.

The "Estimated Savings" (and "Estimated Annual Value" on the program page) on the validations follows this structure:

`[old_value] => [new_value]`
- `old_value`: the value when the validation was created
- `new_value`: the value right now

![image](https://github.com/user-attachments/assets/e7e59943-8531-428e-9cdb-f8b94da56bf6)

## Scripts

### Run validations

To check if any of the validations have changes run the following script `python manage.py validate`

The output is structured like:

`[url] [external_name] [old_value] => [new_value]`
- `url`: a url taking you to the program page of the validated program (make sure to configure the `FRONTEND_DOMAIN` environment variable)
- `external_name`: the `external_name` on the program model
- `old_value`: the value when the validation was created
- `new_value`: the value right now

_Skipped means that the program is not active in this environment_
![image](https://github.com/user-attachments/assets/d50fdfaf-0628-4a2b-8835-730655b26c93)

There are a couple of flags available:
- `-p` or `--program`: run the validations for a specific program
- `--hide-skipped`: don't display the skipped programs
- `-s` or `--sheet-id`: Add results to a Google sheet

To use the Google Sheets integration:
1. Share the spreadsheet you want the integration to use with your Google Service account.
1. Run the validate command with `-s` set to the [spreadsheet id](https://developers.google.com/sheets/api/guides/concepts#:~:text=https%3A//docs.google.com/spreadsheets/d/spreadsheetId/edit%23gid%3D0).
1. View the validations in the Google Sheet.
![image](https://github.com/user-attachments/assets/08a5b68d-e6cd-4a14-ae3d-9c9969cc0f02)


### Pull validations form another environment

You may want to get the validations from the production environment on your development environment this can be done with `python manage.py pull_validations -d [domain_of_environment]`

The `domain_of_environment` is the same domain of the Django admin in the environment that you want to pull from (remove the trailing slash).

You will be prompted for a `API Key:`. The API key can be any token that has access to the screen endpoint in the environment you are pulling from.

Notes:
- Screens will be updated when a screen is pulled that already exists.
- If there are multiple validations on a screen, than they will be attached to the same screen in the local environment.
- It might fail, if the environments are different versions.

## Brief technical overview

- All validation logic is in the [validations](https://github.com/Gary-Community-Ventures/benefits-api/tree/main/validations) app.
- Validations are stored using the model in [validation/models](https://github.com/Gary-Community-Ventures/benefits-api/blob/main/validations/models.py)
- The following endpoints are available:
  - `GET api/validations/`: list all validations
    - `?program_name=[program_name]`: will optionally list validations for a specific program
  - `POST api/validations/`: create a new validation
  - `GET api/validations/[id]`: get a specific validation
  - `DELETE api/validations/[id]`: delete a specific validation
- The code for the scripts is located in [validations/management/commands](https://github.com/Gary-Community-Ventures/benefits-api/tree/main/validations/management/commands)
