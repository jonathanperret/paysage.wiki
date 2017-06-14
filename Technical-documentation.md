
### Socket IO events and messages 

The id and the list of members of the data object should be self explanatory.

#### code update

* **trigger**: an user click on the [Go live!] button to send a new code.
* emitter: public/programmerjs/receptiontransmission.js (Programmer)
* receivers: public/paysagerenderer.js app.js (Server)
* data
    {playgroundId: playgroundid,
    objectId: objectid, 
    mediatype: mediatype,
    client: client,
    code: code}

#### objects full update

* **trigger**: the server receive a _"code update"_ from a Programmer page and must then send a new list to the programmer pages
* emitter: app.js
* receivers: public/programmerjs/receptiontransmission.js
* data
    * playgroundId
    * objectIds

#### playground full update

See `code update`.

* **trigger**: 
* emitter: app.js
* receivers: public/paysagerenderer.js
* data
    {ObjectId: code}

#### playground up

* **trigger**: a new Playground is opened in a browser and alert the server that it is up and what is its ID
* emitter: public/paysagerenderer.js
* receivers: app.js
* data (flat)
    * playgroundId

#### programmer up

* **trigger**: a new Programmer is opened in a browser and alert the server that it is up and what Playground it is targeting
* emitter: public/programmerjs/receptiontransmission.js
* receiver: app.js
* data (flat)
    * playgroundId

#### request code 

* **trigger**: an user click on a code object link from the code object list to get it in their Programmer
* emitter: public/programmerjs/receptiontransmission.js
* receiver: app.js
* data
    * playgroundId
    * objectId

#### source code

* **trigger**: the server receive a _"request code"_ message from a Programmer page
* emitter: app.js
* receivers: public/programmerjs/receptiontransmission.js
* data
    * playgroundId
    * objectId
    * code

## Sequence diagram per use cases

### Renderer (playground) loads page

```
   renderer                browser                       server
      |--- open page --------->|                            |
      |                        |--- playground up (plgnd) ->|
      |                        |<- playground full update --|
      |<-- renders creatures---|                            |
```

### programmer loads page

```
  programmer                browser                      server
      |--- open page --------->|                            |
      |                        |--- programmer up --------->|
      |                        |<-- object full update------|
      |<- show code ids list --|                            |
```

### programmer selects code to edit

```
   programmer                browser                      server
      |---- click code id ---->|
      |                        |--- request code ---------->|
      |                        |<----- source code ---------|
      |<- show code in editor -|
```
### programmer pushes updated code

```
  programmer           programmer browser                server         renderer browsers     other programmer browsers
      |--- click  "click" ---->|                            |                    |                     |
      |                        |---- code update (cd) ----->|                    |                     |
      |                        |                            |- code update(cd) ->|                     |
      |                        |<--- object full update ----|----------- object full update ---------->|
```

