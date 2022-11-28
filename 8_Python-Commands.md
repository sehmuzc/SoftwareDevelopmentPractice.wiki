# Image Operations
Here are example commands that can be used for image attributes.

` user = User.objects.filter(username='sehmuzcacina').first()`

 `user.profile.image`

 `user.profile.image.width`

 `user.profile.image.url`

--------
# Requirements.Txt File

`pip freeze` command shows the list of all the modules that has been installed for the project.

`pip freeze > requirements.txt`
This command creates a requirements.txt file including the modules installed for the project.
