# MySQL

I use MySQL to store data for the webapp.  The webapp store the configuration into the database.  The interface retrieves the configuration information from the database.

## Current issue with the MySQL component.

The first time starting the MySQL component, it takes 5 or 6 minutes to initialize and start.  However every time after the first, it takes more than 10 minutes.  Scouring the internet, I found several people had this same problem, but as far as I could tell, nobody understood why.  I narrowed it down to this command: 'mysqld --initialize-insecure --default-time-zone=SYSTEM'.  This command takes more than 10 minutes when the database exists.  Much less when it doesn't.  The command is called from docker-entrypoint.sh.  I believe that this command should only be called if the database does not exist.  It is an initialization command and there should be no need to call it more than once.  However, docker-entrypoint.sh does not check for an existing database.  I will do some more testing and maybe come up with a fix for this later.
