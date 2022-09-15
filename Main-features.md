# Main features

Docs WIP

<br />

## AdvancedClient Class

This is the client class you will use.

### Constructor

```js
Client(opt: ClientOptions)
```

### `.init()`

Intizialise the client.

### `.commands` && `.guildCommands`

Collections of the commands.

### `.configs.*`

All configurations files.

<br />

## Setup tests / Temporary code

In the folder `./tests` (editable in the managerConfig file) you can create files with temporary code or tests. You can easily create one.

### 1) Create a *.js file (any name)

```js
module.exports = {
  test: (client) => {
    // code
  },
}
```

Export an object containing a "test" function. You can get the client with it and write all your code in this function.

### 2) Test configuration

```js
module.exports = {
  name: "name",
}
```

You can set a name by adding the "name" property to the object.


