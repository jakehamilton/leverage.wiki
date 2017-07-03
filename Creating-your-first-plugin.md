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
      identifier: 'path'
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
}
```