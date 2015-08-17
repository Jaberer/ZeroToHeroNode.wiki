Heroku has some functionality in allowing third-party services "Add-on" to the application...

[PaperTrails](https://devcenter.heroku.com/articles/papertrail) is an example that provides complete logging access, exceeding past the 1500 lines of logging limit default

    heroku addons:create papertrail
We can see our addons here

    heroku addons
To see our addon working
    heroku addon:open papertrail
