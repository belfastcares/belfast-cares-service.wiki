#download pycharm ide - community edition
https://www.jetbrains.com/pycharm/download/download-thanks.html?platform=windows&code=PCC

# ensure you have python already installed and then install pip
wget https://bootstrap.pypa.io/get-pip.py
pip install -upgrade pip
pip install virtualenv

# step 1
git clone https://github.com/apoclyps/HackTheHub.git

# Mac Setup
brew install heroku
brew install postgresql
brew services start postgresql

# for Linux Distros
#wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh
# sudo apt-get install sudo apt-get install python-dev libpq-dev python-dev

# Create Virtual Enviroment & Install Deps
virtualenv hackathon-env
source hackathon-env/bin/activate

pip install -r requirements.txt

# Create local database
psql hackathon
CREATE USER djangodbuser WITH PASSWORD 'hellokittyislandadventure69';

# Add to ~/.bash_profile
export DATABASE_URL='postgres:/djangodbuser:hellokittyislandadventure69@localhost:5431/hackathon'

# You may have to modify settings.py to revert the engine back to the default postgres
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'hackathon',
        'USER': 'djangodbuser',
        'PASSWORD': 'hellokittyislandadventure69',
        'HOST': 'localhost',
        'PORT': '',
    }
}

# Setup local server
createdb hackathon
python manage.py migrate
python manage.py collectstatic

# create local admin user
python manage.py createsuperuser

# configure local data within ~/.bash_profile
export DATABASE_URL='postgres://djangodbuser:hellokittyislandadventure69@localhost:5432/hackathon'

# Run local server
python manage.py runserver
#starts server on localhost:8000

# Connect to heroku
heroku local  #enter credentials
heroku local web #runs server

#Deplyoing Build to Heroku
heroku git:remote -a hackthehub
git push heroku master
heroku open #example app available at : https://hackthehub.herokuapp.com/

#Connecto th Heroku DB
heroku pg:psql

# Updating heroku remotely
heroku run python manage.py migrate
#use a strong password or i'll slap ya!
heroku run pything manage.py createsuperuser

# IF ALL GOES WRONG with postgresql
dropdb 'hackathon'

brew services list postgresql
brew services stop postgresql
brew uninstall postgresql