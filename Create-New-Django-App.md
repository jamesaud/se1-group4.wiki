Download https://github.com/jamesaud/django-starter-app, unzip, and place the folder into jmatcher subfolder of the project. It should be in the same directory as users & templates folder.

Steps to registering the new app in our project:

1) edit the 'apps.py' file and change the name from:

>name = 'YOURPROJECTNAME'.django-starter-app'

to

>>name = 'jmatcher.django-starter-app'

or to whatever your app name will be.  

2) edit the class name in 'apps.py'. Change from 'DjangoStarterAppConfig' to whatever you want to name your app.

Here's an example of steps 1 and 2, and changing the app from 'django-starter-app' to 'employers':

<a href="https://ibb.co/ic6AVa"><img src="https://preview.ibb.co/kZZKOv/employers.png" alt="employers" border="0" /></a>

3) Open up 'settings/config/common.py'. You should see a variable calls 'LOCAL_APPS'. Add your newly created app here.

<a href="https://ibb.co/jW48GF"><img src="https://preview.ibb.co/hCBoGF/Add_To_Local_Apps.png" alt="Add To Local Apps" border="0" /></a>

4) Open up 'settings/urls.py'. Provide routing for your app here.

<a href="https://ibb.co/cB1NbF"><img src="https://preview.ibb.co/ia6oGF/urls.png" alt="urls" border="0" /></a>


You can now visit the index page of your app, available at:


domain:8000/url

in our example case, for me it is localhost:8000/employers

(will update this later with more explicit details)