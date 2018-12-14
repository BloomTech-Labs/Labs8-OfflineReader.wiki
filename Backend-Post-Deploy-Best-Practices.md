1. Did you make any model changes to any apps in the Django project? 
    - Be sure to run `python manage.py makemigrations` before you push up to Github, then be sure to go and do a migration on the prod server after changes get deployed.
2. Did you add any new environment variables to your local .env file? 
    - Be sure to mimic them appropriately in the Heroku Settings UI under config variables.
3. Is new code deployed to the backend? 
    - Log into Heroku and check the server logs to make sure nothing unusual is happening during server start or running. Hop on the web or iOS client and make sure the backend responds to things like logging in and requesting user pages.
