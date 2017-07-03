Creating a service is actually very simple. The only configuration that a service needs is a `name` and it  **must** be unique.

Let's create a service that acts as a state store. First, we should install Leverage and the `http` plugin to test that our new service works:

```bash
npm i -S leverage-js leverage-plugin-http
```

Now, we can write our service:

```js
/*
 * Let's start by importing the base Service definition
 *  from Leverage.
 */
import { Service } from 'leverage-js'

/*
 * Now, we can extend the base definition to create
 *  our own.
 */
class MyService extends Service {
  /*
   * We are required to write the constructor to do
   *  configuration for our service.
   */
  constructor () {
    /*
     * We are required to call the base definition's
     *  constructor.
     */
    super()

    /*
     * Now we should do the configuration for our
     *  service.
     */
    this.config = {
      /*
       * Here we will set the service's name to
       *  be `store`. Any components that use this
       *  service will reference it with
       *  `this.services.store`.
       */
      name: 'store'
    }


    /*
     * Our service is going to manage a number
     */
    this.number = 0
  }
}
```

Our service definition looks good, let's plug it into the manager
so we can use it in a component should we see fit:

```js
/*
 * Let's also import the manager this time so we can
 *  load our service.
 */
import { manager, Component } from 'leverage-js'

class MyService extends Service {
  constructor () {
    super()
    this.config = {
      name: 'store'
    }

    this.number = 0
  }
}

/*
 * Let's load a new instance of our service
 */
manager.service(new MyService())
```

And that's it for our service! To see that it's working, let's
take the component from [the previous tutorial](https://github.com/jakehamilton/leverage/wiki/Creating-your-first-component) and update it to use this new service:

```js
/*
 * Let's also import the base Component definition this time
 */
import { manager, Component, Service } from 'leverage-js'

/*
 * We will also import the `http` plugin since our
 *  component needs it to be loaded.
 */
import http from 'leverage-plugin-http'

class MyService extends Service {
  constructor () {
    super()
    this.config = {
      name: 'store'
    }

    this.number = 0
  }
}

/*
 * Here is the component from our last tutorial, but
 *  with a twist to let our service shine.
 */
class MyComponent extends Component {
  constructor () {
     super()

     this.config = {
       type: 'http',
       dependencies: {
         /*
          * Let's make sure we have access to our
          *  store service.
          */
         services: ['store']
       },
       http: {
         /*
          * We will update our path to accept
          *  a number (ie. `/123`)
          */
         path: '/:number',
         method: 'get'
       }
    }
  }

  http (request, response) {
    /*
     * Get the number from the url and sanitize it
     */
    let number = parseInt(request.params.number)

    if (Number.isNaN(number)) {
      number = 0
    }

    /*
     * Update our value in our store
     */
    this.services.store.number += number

    /*
     * Send the result back
     */
    response.json({
      number: this.services.store.number
    })
  }
}

manager.service(new MyService())

/*
 * Plugin our `http` plugin
 */
manager.plugin(http)

/*
 * Load our component
 */
manager.add(new MyComponent())

/*
 * Tell our `http` plugin to listen on a port
 */
http.listen(3000)
```

Head on over to [localhost:3000/1](http://localhost:3000/1) to see if it worked!

Next: [Create your first middleware](https://github.com/jakehamilton/leverage/wiki/Creating-your-first-middleware)