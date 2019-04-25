## 24-Apr-19
* **Components**  accept inputs (called “props”) and return React elements describing what should appear on the 
  screen.
     `function Welcome(props) {
     return <h1>Hello, {props.name}</h1>;
     }`
 
    Or when using ES6:
`class Welcome extends React.Component {`
  `render() {`
    `return <h1>Hello, {this.props.name}</h1>;`
  `}`
`}`
 * How To Convert a Function into a Class for React:
`Create an ES6 class, with the same name, that extends React.Component.

Add a single empty method to it called render().

Move the body of the function into the render() method.

Replace props with this.props in the render() body.

Delete the remaining empty function declaration.`

  * Handling Events in React
     * React events are named using camelCase, rather than lowercase.
     * With JSX you pass a function as the event handler, rather than a string.

  * `<button onClick={activateLasers}>`
  `Activate Lasers`
`</button>`