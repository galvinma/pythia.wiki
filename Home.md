### Board ###

* https://trello.com/b/dOa48WoC/pythia

### Virtual Environments and Installing Requirements ###

* http://docs.python-guide.org/en/latest/dev/virtualenvs/

##### Example Commands ######

* mkvirtualenv pythia -a /home/galvinma/Workspace/pythia/
* pip install -r /path/to/requirements.txt
* To install psycog2: sudo apt install libpq-dev python-dev

### Postgres Integration ###

Fresh install for a linux user:
- local_user_account is the current OS account.

* sudo apt-get install postgresql postgresql-contrib
* sudo service postgresql start
* sudo su - postgres
* psql
* CREATE USER admin;
* ALTER ROLE admin WITH PASSWORD 'password';
* ALTER ROLE admin WITH SUPERUSER;
* CREATE USER local_user_account;
* ALTER ROLE local_user_account WITH PASSWORD 'password';
* ALTER ROLE local_user_account WITH SUPERUSER;
* CREATE DATABASE pythia;
