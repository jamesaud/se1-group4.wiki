If there are errors, migrations aren't working, and all seems lost, don't worry. We can easily reset the databases in 1-2 minutes. Warning - you'll lose all your database data, including users and superusers. But we are developing locally so it's not too big of an issue.


0) In your project directory run:

>docker-compose -f dev.yml rm

This removes all running and non-running containers for our project. It's important to do this step before continuing. 

1) In your docker terminal, type:

>docker volume ls

You should see "jmatcher_postgres_backup_dev" and "jmatcher_postgres_data_dev". If there are any more volumes (especially ones with a sequence of random characters), you may want to delete them as well as they are temporary volumes.

Run:

>docker volume rm jmatcher_postgres_backup_dev jmatcher_postgres_data_dev

If it says they are currently in use, go back and do step 1.

2) That's it. You should see your migrations being applied again when you restart your server with:

>docker-compose -f dev.yml up

