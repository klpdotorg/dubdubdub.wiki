Notes on doing a fresh setup on an Ubuntu 12.04 64-bit box:

sudo apt-get update && sudo apt-get upgrade

To fix weird locale issues (if postgres refuses to create UTF-8 dbs):

    update-locale         
    sudo locale-gen
  
Also see Sajjad's notes at: https://gist.github.com/geohacker/8782207

Add Postgres to sources (for 9.3): https://wiki.postgresql.org/wiki/Apt

    sudo apt-get install postgresql-9.3-postgis-2.1
    sudo apt-get install postgresql-server-dev-9.3

    apt-get install python-setuptools
    apt-get install build-essential
    apt-get install python2.7-dev
    apt-get install libjpeg-dev

    sudo easy_install pip
    sudo pip install virtualenv

    cd ~
    mkdir envs
    cd envs
    virtualenv dubdubdub

Add lines to .bashrc to auto-enable virtualenv and cd into /vagrant

Create postgres user called 'klp' with pass 'klp'

Create .pgpass file at /var/lib/postgresql/.pgpass as follows:
    
    localhost:5432:*:klp:klp

chown it to user postgres and chmod 600

Import databases: 
  Download all db backups from s3 
  For each db: 

    createdb -O klp -E UTF8 <db_name>
    psql <db_name> < <backup_filename>


