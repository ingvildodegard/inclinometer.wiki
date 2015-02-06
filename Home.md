Welcome to the inclinometer wiki!

* I GitBash: heroku login
* ingvild.odegard@lyse.net
* heroku create
* heroku apps:rename xxxx
* Liste alle apper på heroku: heroku apps 
* Slette appen appname: heroku apps:destroy --app appname
* git push heroku master
* heroku open
* [logging](https://devcenter.heroku.com/articles/logging)
* heroku logs --tail
* sett konfig variable: heroku config:set TIMES=5
* se på env variable: heroku config
* la til database: heroku config: heroku addons:add heroku-postgresql:hobby-dev
* postgres - port 5432
* koble til database: heroku pg:psql
* create table test_table(id integer, name text);
* insert into test_table values (1, 'hello database);
* ssh-keygen -t rsa
* npm init oppretter package.json
* for å sjekk om alle avhengigheter er riktige kan du kjøre følgende: rm -rf node_modules; npm install --production, og deretter prøve å starte med foreman web start
* Ikke sjekk node_modules inn i git
* [mongodb](mongodb)

Har ikke gjort: 
* Kjørt lokalt med foreman
https://devcenter.heroku.com/articles/how-heroku-works
Nyttig lesning: 
* [https://devcenter.heroku.com/articles/node-best-practices#specify-a-start-script](https://devcenter.heroku.com/articles/node-best-practices#specify-a-start-script)
* [https://devcenter.heroku.com/articles/how-heroku-works](https://devcenter.heroku.com/articles/how-heroku-works)