
Requires:
Python 3
Postgres + User with createdb permissions
Database URL in bash profile

```
git clone https://github.com/belfastcares/belfast-cares-service.git
cd belfast-cares-service
git checkout development
virtualenv -p python3 hackathon-env
source hackathon-env/bin/activate
pip install -r requirements.txt
dropdb hackathon
createdb hackathon
python manage.py migrate
python manage.py loaddata web_app/fixtures/initial_data.json
python manage.py runserver
```

The Django server should now be available at http://localhost:8000