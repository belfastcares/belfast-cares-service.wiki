Deploy from development : https://dashboard.heroku.com/apps/belfastcares/deploy/github

reset database
```
heroku pg:reset DATABASE --app belfastcares --confirm belfastcares

heroku run bash --app belfastcares

python manage.py migrate
python manage.py loaddata web_app/fixtures/initial_data.json
```

Restart Server