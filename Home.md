# Welcome to the ACA-bot-project wiki!

1. First of all, you need to [install virtualenv and virtualenvwrapper](https://github.com/mikakost/ACA-bot-project/wiki/Virtualenv)
2. Now we need to install a Django with 
> pip install django
3. Start new project an run it
> django-admin.py startproject project_name

> cd project name

> python manage.py runserver

Note, that if you have non-applied migration, your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions. To apply them run
> python manage.py migrate
