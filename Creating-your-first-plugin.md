Plugins are a way for us to define how a component is handled. In this tutorial, we will recreate the `leverage-plugin-http` plugin! One thing to note is that a plugin will deal with a component's internal `__config__` object which holds all the configuration data for that component.

First things first, we need to install Leverage:

```bash
npm i -S leverage
```

Now, we can get on to writing our plugin:

```js
/*
 * We'll start by importing the base plugin definition and
 *  Leverage's internal http server.
 */
import { server, Plugin } from 'leverage-js'

/*
 * Now, we can extend the base plugin definition to create
 *  our own.
 */
class MyPlugin extends Plugin {
  /*
   * We are required to create a constructor for
   *  configuration.
   */
  constructor () {
    /*
     * We must also call the base plugin definition's
     *  constructor.
     */
    super()

    /*
     * And now we can configure our plugin
     */
    this.config = {
      /*
       * Our plugin will be handling components with the
       *  `http` type.
       */
      type: 'http',

      /*
       * Plugins are required to specify an identifier (key)
       *  value in its components' configuration. Here we will
       *  use the component's path for the identifier.
       */
      http: {
        identifier: 'path'
      }
    }
  }

  /*
   * And now we can define what happens when an `http` component
   *  is loaded.
   */
  http (component) {
    /*
     * We will configure Leverage's internal server to handle this
     */
    server.verb(component.__config__.http.type, component.__config__.http.method, component.http)
  }

  /*
   * We'll also add a method to start the server listening on a port
   */
  listen (port) {
    server.listen(port)
  }
}
```

To see our plugin working, we can load it into Leverage's manager and add a component!

```js
/*
 * This time we will import the manager and base Component definition
 */
import { manager, server, Plugin, Component } from 'leverage-js'

class MyPlugin extends Plugin {
  constructor () {
    super()

    this.config = {
      type: 'http',
      http: {
        identifier: 'path'
      }
    }
  }

  http (component) {
    server.verb(component.__config__.http.type, component.__config__.http.method, component.http)
  }

  listen (port) {
    server.listen(port)
  }
}

/*
 * We'll create a simple component
 */
class MyComponent extends Component {
  constructor () {
    super()
  
    this.config = {
      type: 'http',
      http: {
        path: '/',
        method: 'get'
      }
    }
  }
 
  http (request, response) {
    response.send('Hello World')
  }
}

/*
 * Create an instance of our plugin
 */
const http = new MyPlugin()

/*
 * Now to load a new instance of our plugin into the manager
 */
manager.plugin(http)

/*
 * And load a new instance of our component
 */
manager.add(new MyComponent())

/*
 * Lastly, we start the plugin listening on a port
 */
http.listen(3000)
```

Start it up and head on over to [localhost:3000](http://localhost:3000) to see it working!