# Technical Documentation

## Sequence diagram per use cases

## Renderer (playground) loads page

```
   renderer                browser                       server
      |--- open page --------->|                            |
      |                        |--- playground up (plgnd) ->|
      |                        |<- playground full update --|
      |<-- renders creatures---|                            |
```

## programmer loads page

```
  programmer                browser                      server
      |--- open page --------->|                            |
      |                        |--- programmer up --------->|
      |                        |<-- object full update------|
      |<- show code ids list --|                            |
```

## programmer selects code to edit

```
   programmer                browser                      server
      |---- click code id ---->|
      |                        |--- request code ---------->|
      |                        |<----- source code ---------|
      |<- show code in editor -|
```
## programmer pushes updated code

```
  programmer           programmer browser                server         renderer browsers     other programmer browsers
      |--- click  "click" ---->|                            |                    |                     |
      |                        |---- code update (cd) ----->|                    |                     |
      |                        |                            |- code update(cd) ->|                     |
      |                        |<--- object full update ----|----------- object full update ---------->|
```


## Socket IO ids

The id and the list of members of the data object should be self explanatory.

### code update

* emitter: public/programmerjs/receptiontransmission.js
* receivers: public/paysagerenderer.js app.js
* data
    {playgroundId: playgroundid,
    objectId: objectid, 
    mediatype: mediatype,
    client: client,
    code: code}

### objects full update

* emitter: app.js
* receivers: public/programmerjs/receptiontransmission.js
* data
    * playgroundId
    * objectIds

### playground full update

See `code update`.

* emitter: app.js
* receivers: public/paysagerenderer.js
* data
    {ObjectId: code}

### playground up

* emitter: public/paysagerenderer.js
* receivers: app.js
* data (flat)
    * playgroundId

### programmer up

* emitter: public/programmerjs/receptiontransmission.js
* receiver: app.js
* data (flat)
    * playgroundId

### request code

* emitter: public/programmerjs/receptiontransmission.js
* receiver: app.js
* data
    * playgroundId
    * objectId

### source code

* emitter: app.js
* receivers: public/programmerjs/receptiontransmission.js
* data
    * playgroundId
    * objectId
    * code

