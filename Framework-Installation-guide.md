# Framework Installation
> Require: Follow the steps for the <a href="https://github.com/aaronmed/play-framework-vacations/wiki/Database-Installation-guide"> Database Installation guide</a>

1. Download the version 1.4.5 of Play Framework from here: <a href="https://www.playframework.com/releases"> Play Framework </a>

2. You need to have at least Java 8 installed

3. Now you have different options

***
1. Go to the command line, access the project folder and run

`play run`

***

1. Preparing the project to be executed from <a href="https://www.eclipse.org/downloads/">Eclipse</a>

`play eclipsify`

2. Now you have to open the project on Eclipse and run the rental-vacational.launch
***

Finally, enter to the file application.conf that is on the "conf" folder

Change this:
    `db.default=mysql://root@localhost/db_vacations`

To this:
    `db.default=mysql://user:passwrd@localhost/database_name`

After all, in <a href="http://localhost:9000/home">localhost:9000/home</a> you will have deployed the project