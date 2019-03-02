# 2-Mar-19

* **Event-Driven Programming (Node.js)**
  * EventEmitter Class
    * const EventEmitter = require('events').EventEmitter;
      const myEventEmitter = new EventEmitter;
    * Be specific when removing event listeners; can use:
      * removeListener()
      * removeAllEventListeners()