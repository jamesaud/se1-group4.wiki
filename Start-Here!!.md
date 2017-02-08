Okay, let's get up and running. These are going to be the steps we take:

#### Steps

1. Install Docker

2. Clone the Project

3. Build the project with Docker

4. Run the project

---

5. Running Commands & Initialize a SuperUser

6. Extra Commands

#### 1. Docker

Install docker for Mac (stable version) at:  https://docs.docker.com/docker-for-mac/

When it's done installing, there should be a whale at the top by your Wifi bar. Click on the whale and it should say Docker is running.

Test it is running by going to your terminal and running >docker
It should give a list of commands available.

Or Windows: https://docs.docker.com/docker-for-windows/     
(I've had a few problems with docker for windows but hopefully it is resolved)

**What is docker?** Without getting into too many details - think of docker as a linux environment for your code to run in. This is handled by the Docker Daemon: Using an extended metaphor, pretend the Docker Daemon is a Gameboy. 

_Images:_ Now, we might want to use different environments with different settings to run our code in. For example, we might want to run our code in Ubuntu OR we might want to run it on Debian. It's kind of like a VM. These different environment states are called "Images". Think of an Image as a GameBoy Cartridge (Ubuntu = Pokemon, Debian = PacMan). When you insert it into the Gameboy, it simply boots up and you can play - similarly, when you give the Docker Daemon a Docker Image, it boots it up.

Let's say we've got Java code that we want to run in a Java environment. We could use an Ubuntu-Java Image, which would have all of the java runtime requirements preinstalled for us. That's nice. So our host machine (your Mac) might not have Java installed, but since we are running within the Ubuntu-Java environment, all of our code is executed properly!

_Containers:_ Let's consider this scenario: say you have 4 friends over and you all want to play Mario Kart together, each on your own Gameboy. You've only got one game! However, let's pretend all you need to do is insert the game and turn on your Gameboy in order to play - after that, you can take the game out of the Gameboy and it still runs. For all of you to play, you can just pass the game to your friend, who can insert the game and turn on his gameboy, who can pass it to the next friend and so on. 

A container is the state of the Gameboy after putting in the game and turning the gameboy on. This means we are creating a "Container" based on an "Image". In fact, Images are stateless - they only exist as they are once they are built and can't be changed. 

Containers have state and are disposable. That means I can run my Java code in the container, and delete the container afterwards (turning the Gameboy off). To create a new container, I would have to run it from the image again and re-execute my Java code. Why is this useful? Perhaps I want to test my Java code with 10 different versions of Java - all I have to do is run 10 containers to execute the code, each based on an Ubuntu-Java image with a different version of java installed. When I'm done, I delete all the containers to clean up. 

This is as far as I'll go in explaining Docker. Docker images are very useful; take a look at some popular images at https://hub.docker.com/explore/

How does this fit into our project? You could install Django directly on your machine, install Posgres, configurations, etc. However, using Docker we can just spin up containers that _are in a state to run our project code_.

Moreover, there is a feature in Docker called 'volumes'. It let's us mount a folder from our host machine into the container: think of it as a shared folder. When you change a file inside the container, it affects the file on the host machine. When you change a file on the host machine in the mounted folder, it changes inside the container. This is super useful because we can run our code in a container environment, and output the changes on our host machine via the mounted folder. We can also use our host machine IDE to edit code, and then run the code inside the container.

So how do you make a docker image? That's where we use something called a "Dockerfile". Dockerfile is simply the shell commands used to reach a machine state. When you build an image, you build from a Dockerfile (it runs the commands and saves the machine state in an image).


#### 2. Clone the Project

Clone and enter the django project

>git clone https://github.com/jamesaud/se1-group4/

>cd se1-group4/jmatcher


#### 3. Building the Images

Okay, let's build are images. Remember, the images are stateless - they are just a isolated machine states to create containers from.

In the django project folder, do the following.

This command creates the images we need: one for django and one for postgres. In production, we use the docker-compose.yml file in our project directory. In development, we use the dev.yml file - that's what the -f in the command below says to do. 


>docker-compose -f dev.yml build

The above step make take a while. Don't worry, after we build the images once, everything will be much faster.


#### 4. Running Our Project (creating and starting containers)

Run the following command to start up our containers:

>docker-compose -f dev.yml up

After a lot of output, it should say that the development server is running on localhost:8000. Visit localhost:8000 and you should be good to go!

#### 5. Commands & Creating a Superuser

Open up a new terminal tab as the current one is displaying output from our containers.

We can't log into the admin page at localhost:8000/admin without creating a superuser. Normally we would use the command:

>python manage.py createsuperuser (not gonna work)

However, we aren't running in our local machine, we are running in a Docker Container! In order to run any any command inside the django container, you must pre-append the command with:

>docker-compose -f dev.yml run django [command]

Confusing? A little. We are saying to run a command in the django container, as specified in our dev.yml file. You don't need to fully understand it; just make sure before any command you want to run with Django, you pre-append it with the above.

So to create SuperUser, we do:

>docker-compose -f dev.yml run django python manage.py createsuperuser

Finish the instructions outputted to finish creating it. 

You can now log in at localhost:8000/admin

#### 5. More Commands

**DB Migrations**

Any time you make a change to a model, you need to run 2 commands: 'python manage.py makemigrations' and 'python manage.py migrate'.

With Docker, we do:

>docker-compose -f dev.yml run django python manage.py makemigrations

>docker-compose -f dev.yml run django python manage.py migrate

**Django Interactive Shell**

Make sure you explicitly import to run any code (eg. 'from jmatcher.myapp.models import Job')

>docker-compose -f dev.yml run django python manage.py shell

##### Even More Commands

**See Running containers**

With your project running, run the command:

>docker ps

You should see an output of all your running containers.

**Mailhog Container**

The last column of the output you should see is 'name'. jmatcher_django_1 & jmatcher_postgres_1 make sense. What's this 'jmatcher_mailhog_1' container that's running? It's actually our mailserver we can use for development. When you sign up for an account from the signup page, the email is sent to this service in development instead of an actual email address. The output tells us it's available at port 8025. Let's visit it in our browser:

>localhost:8025

Pretty neat!


**Jumping Inside Containers**
Let's take a look at the 'jmatcher_django_1' container. It's running on an Image called 'jmatcher_django' (2nd column). How do we know what that images machine state actually looks like? Well, our old friend the Dockerfile that was used to build it is in 'compose/django/Dockerfile-dev'. If you open it up, you'll see the exact commands we used to create the state.

I mentioned containers are kind of like Virtual Machines. Let's jump inside our container and see what it looks like.

Run:

>docker exec -it jmatcher_django_1 /bin/bash

-it: attach our terminal to the container (I think?)
- /bin/bash: the command we run in the container

Hmm. Something just changed.

>ls

It looks like we are in the same folder. Something is suspicious.

>pwd

The path is different! That's because we are in the django docker container, which is Ubunbtu!

>cd /

>ls

You should see the Ubuntu file system. That's pretty neat. You can make any changes you want without affect the host machine (except to the shared folder).

>exit

Takes us back out.



