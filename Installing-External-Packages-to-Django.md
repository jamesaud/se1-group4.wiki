'Open up the 'compose/django/dockerfile-dev' file.

On the line before "WORKDIR /app", add your command you would like to install, for example:

"RUN pip install django-private-chat"

<a href="https://ibb.co/kSQhbF"><img src="https://image.ibb.co/cy98GF/dockerfile.png" alt="dockerfile" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>upload photo</a><br />

Always pre-append your command with 'RUN'.

Now, in the jmatcher folder, in your terminal run:

docker-compose -f dev.yml up --build django

This will run the server, but first will rebuild the django app to include the new dependencies.