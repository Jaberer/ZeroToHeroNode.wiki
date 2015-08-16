It is imperative to note that any initialization of a "node project" must have a `package.json` present

    {
      "name": "node-js-getting-started",
      "version": "0.1.4",
      ...
      "dependencies": {
        "ejs": "^2.3.1",
        "express": "~4.9.x"
      },
      ...
      "engines": {
        "node": "0.12.2"
      },
    }
We can create one pretty easily using `npm`

    npm init
to install the dependencies...

    npm install