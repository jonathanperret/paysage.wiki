# Technical Documentation

## Socket IO ids

The id and the list of members of the data object should be self explanatory.

### code update

* emitter: public/programmer.js
* receivers: public/paysagerenderer.js app.js
* data
    * playgroundId
    * codeId
    * code

### objects full update

* emitter: app.js
* receivers: public/programmer.js
* data
    * playgroundId
    * objectIds

### playground full update

See `code update`.

* emitter: app.js
* receivers: public/paysagerenderer.js
* data
    * key is codeId, value is code

### playground up

* emitter: public/paysagerenderer.js
* receivers: app.js
* data (flat)
    * playgroundId

### programmer up

* emitter: public/programmer.js
* receiver: app.js
* data (flat)
    * playgroundId

### request code

* emitter: public/programmer.js
* receiver: app.js
* data
    * playgroundId
    * objectId

### source code

* emitter: app.js
* receivers: public/programmer.js
* data
    * playgroundId
    * objectId
    * code

