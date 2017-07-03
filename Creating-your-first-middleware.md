Middleware is specific to a plugin. In this tutorial, we will learn how to create a middleware for the `http` plugin. Start off like always by installing dependencies:

```bash
npm i -S leverage leverage-plugin-http
```

Now that we have our dependencies, we can write our middleware:

```js
/*
 * Let's import the base middleware definition
 */
import { Middleware } from 'leverage-js'

/*
 * And now we can extend the base definition to create our
 *  own middleware.
 */
class MyMiddleware extends Middleware {
  /*
   * We are required to create a constructor
   */
  constructor () {
    /*
     * We must call the base definition's constructor
     */
    super()

    /*
     * And now we can configure our middleware
     */
    this.config = {
      /*
       * Our middleware is going to be for the `http` plugin,
       *  so we should specify that type.
       */
      type: 'http'
 
      /*
       * We'll also configure options for the `http` type
       */
      http: {
        /*
         * This part is specific to the http plugin. We are
         *  going to tell the plugin that we have a middleware
         *  function that is going to modify the express server.
         */
        custom: this.customMiddleware
      }
    }
  }

  /*
   * And let's create our middleware callback for the `http` type.
   *  Here is where things get specific to the `http` plugin. This
   *  callback is going to take two arguments: An express app instance,
   *  and a HTTP server instance.
   */
  customMiddleware (app, server) {
    /*
     * Let's have the express server respond to `/ping` requests
     */
    app.get('/ping', (request, response) => {
      response.send('Pong!')
    })
  }
}
```

Great, we have our middleware. Now let's combine that with the `http` plugin to
see it in action!

```js
/*
 * Now we will also import Leverage's manager
 */
import { manager, Middleware } from 'leverage-js'

/*
 * And we import our `http` plugin
 */
import http from 'leverage-plugin-http'

class MyMiddleware extends Middleware {
  constructor () {
    super()

    this.config = {
      type: 'http'

      http: {
        custom: this.customMiddleware
      }
    }
  }

  customMiddleware (app, server) {
    app.get('/ping', (request, response) => {
      response.send('Pong!')
    })
  }
}

/*
 * Load our plugin into the manager
 */
manager.plugin(http)

/*
 * Now we can load an instance of our middleware!
 */
manager.middleware(new MyMiddleware())

/*
 * Lastly, tell the `http` plugin to listen on a port
 */
http.listen(3000)
```

Run that and open up [localhost:3000/ping](http://localhost:3000/ping) to see it working!

Next: [#](#)