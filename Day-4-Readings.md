# 11 - Feb - 2019

* Node.JS
  * Relies on asynchronous code in order to stay fast - utilizes callbacks
  * Defining Error First Callbacks
    * The first argument of the callback needs to be the 'err' callback.
    * The second is for any successful callback of data.

* FS - File System
  * To use **require('fs')**
     * Asynchronous (multiple events occurring) version is prone to error Vs. synchronous version

* Promises
  * An action that will be completed at some point and produce a value. 
    * (promise.resolve) used with '.then'
    * can also be used as a constructor function
