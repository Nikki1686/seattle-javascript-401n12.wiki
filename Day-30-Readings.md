**# Redux**

* Redux is a predictable state container for JavaScript apps. It helps you write applications that behave 
  consistently, run in different environments (client, server, and native), and are easy to test.
* **Actions** are payloads of information that send data from your application to your store. They are the only source of information for the store. You send them to the store using `store.dispatch()`.
  * Actions must have a type property that indicates the type of action being performed. Types should typically be 
    defined as string constants.
* **Action creators** are exactly that—functions that create actions.
  * Action creators simply return an action
* **Reducers** specify how the application's state changes in response to actions sent to the store.

