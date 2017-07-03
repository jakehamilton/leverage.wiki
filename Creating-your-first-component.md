Before you can create a component, you must have a plugin that supports the kind of component you are going to write. Here we will be making an HTTP component, so we will use the `leverage-plugin-http` plugin.

Install Leverage and our plugin:

```bash
npm i -S leverage leverage-plugin-http
```

Now we can write our component:

```js
/*
 * Import the base component definition from Leverage. By
 *  extending this, we can create our own route.
 */
import { Component } from 'leverage-js'

/*
 * We will also import our `http` plugin
 */
import http from 'leverage-plugin-http'

/*
 * Extend the base component definition to create our own
 *  component.
 */
class MyComponent extends Component {
  /*
   * We must make a constructor to provision our component
   *  with its configuration.
   */
  constructor () {
     /*
      * And we must call the base component definition's
      *  constructor.
      */
     super()

     /*
      * We can now configure our component using the
      *  `config` property.
      */
     this.config = {
       /*
        * Set the type of the component. This can be either
        *  a string or an array of strings if you want
        *  to use this definition for multiple types.
        *  Here we are going to use the `http` type.
        */
       type: 'http',
       
       /*
        * We can now configure options for the http
        *  http plugin to use when this component is loaded.
        */
       http: {
         /*
          * The `http` plugin requires a path and a method
          */
         path: '/',
         method: 'get'
       }
    }
  }

  /*
   * We may also register a callback using the name of the
   *  type of request we want to handle. Here, we are going
   *  to create a callback for the `http` type. In this
   *  case, the callback will take a `request` object and a
   *  `response` object as its arguments.
   */
  http (request, response) {
    /*
     * Let's write "Hello World" to the response
     */
    response.send('Hello World')
  }
}
```

Now, if we want to actually use this component then we must tell
Leverage's manager about it and the plugin needed to handle this
kind of route. With only a few modifications to our code, this can
be achieved:

```js
/*
 * We now also import the `manager` from Leverage
 */
import { manager, Component } from 'leverage-js'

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
 * The first step is to configure our manager to use
 *  our `http` plugin.
 */
manager.plugin(http)

/*
 * Next, we add a new instance of our component to the
 *  manager.
 */
manager.add(new MyComponent())

/*
 * Finally, we can tell our `http` plugin that it
 *  should listen on a port.
 */
http.listen(3000)
```

Run that and head on over to [localhost:3000](http://localhost:3000) to see the result!

Next: [Creating your first service](https://github.com/jakehamilton/leverage/wiki/Creating-your-first-service)