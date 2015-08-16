The below creates a new remote which you can push server code to

     heroku create
The below pushes whatever committed changes into the heroku master branch online

    git push heroku master
The below ensures scalability

    heroku ps:scale web=1
To use the server in a browser window...
    
    heroku open
To open the app locally...
    
    heroku local web