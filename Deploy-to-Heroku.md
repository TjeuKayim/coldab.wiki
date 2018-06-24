## Use CLI
```
heroku git:remote -a coldab
heroku addons:create heroku-postgresql
heroku auth:token
```
## Add Maven goal
```
HEROKU_API_KEY=(...)
mvn heroku:deploy
```