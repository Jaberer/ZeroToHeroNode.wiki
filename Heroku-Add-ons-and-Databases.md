I never really understood this feature... Why would you use a Heroku Add-on when databases are literally.... honestly though...
I guess it's good for easier development and installation onto the server? Whatever...

    heroku addons:create heroku-postgresql:hobby-dev
Adds a `Heroku Postgres Starter Tier` dev database to the app

then we need to edit our `dependencies` in our `package.json`
    
    <b>"pg": "4.x",<b>

after 
    
    npm install
we can use the following code in our app (ie. `index.js`)

var pg = require('pg');

    app.get('/db', function (request, response) {
      pg.connect(process.env.DATABASE_URL, function(err, client, done) {
        client.query('SELECT * FROM test_table', function(err, result) {
          done();
          if (err)
           { console.error(err); response.send("Error " + err); }
          else
           { response.render('pages/db', {results: result.rows} ); }
        });
      });
    })

Whoo! SQL Relational databases are so cool, isn't that a sexy query??
Selects all from `test_table` when you access `pages/db`

Now we need to deploy to heroku live

   heroku pg:psql

We can do the same for Dynamo or Mongo!