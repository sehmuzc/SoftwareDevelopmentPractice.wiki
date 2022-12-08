Python is a popular programming language that is widely used in web development, including for building and running Django projects. In Django, Python is used for writing the code that defines the logic and behavior of the application.

Here are some of the most commonly used Python commands in a Django project:

**django-admin startproject**

This command is used to create a new Django project. It creates a new directory with the specified project name and initializes the project with the necessary files and directories.

**python manage.py runserver**

When you run the python manage.py runserver command, the Django development server is started and listens for HTTP requests on the specified host and port. By default, the server listens on localhost (127.0.0.1) on port 8000. You can specify a different host and/or port by using the --host and --port options, respectively.For example, you can run the python manage.py runserver --host 0.0.0.0 --port 8080 command to start the Django development server and listen for HTTP requests on all available network interfaces on port 8080.

**python manage.py makemigrations & python manage.py migrate**

These 2 commands are  used to generate migration files for the Django models and apply those migrations to the database. Whenever you update something on your models do not forget to use these 2 commands.

**python manage.py createsuperuser**

This command is used to create a new administrator user for the Django project. This user is used for the admin menu and you will need this a lot when you are developing.

# Image Operations
Here are example commands that can be used for image attributes.

` user = User.objects.filter(username='sehmuzcacina').first()`

 `user.profile.image`

 `user.profile.image.width`

 `user.profile.image.url`

--------
Pillow has been installed inside the project with the command below. The Pillow library contains basic image processing functionality. It provides a wide range of functions and classes for manipulating, reading, and writing images in various formats.

`>pip install Pillow`

