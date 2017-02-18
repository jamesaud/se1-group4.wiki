'Open up the 'compose/django/dockerfile-dev' file.

On the line before "WORKDIR /app", add your command you would like to install, for example:

"RUN pip install django-private-chat"

Always pre-append your command with 'RUN'.


Now, in the jmatcher folder, run:

docker-compose -f dev.yml up --build django