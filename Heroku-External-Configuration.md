We can externalize global variables in a Heroku environment

For example: The following code depends on the global variable `TIMES`

    app.get('/', function(request, response) {
      var result = ''
      var times = process.env.TIMES || 5
      for (i=0; i < times; i++)
        result += cool();
      response.send(result);
    });
To set up `TIMES`

    heroku local
will set up an `.env` file...and here we can store some configs

    TIMES = 2
From Terminal we can set this value to 2000 via:

    heroku config:set TIMES=2000
and we can always look back at the values:

    heroku config