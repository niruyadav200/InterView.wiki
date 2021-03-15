**React**: - is a java script library for building user interface.

**props** allow you to pass data from a parent (wrapping) component to a child (embedded) component.

**State**: State is managed from inside a component.

setState() schedules an update to a component’s state object. When state changes, the component responds by re-rendering.

**State**: is used to change the component, well, state from within. Changes to state also trigger an UI update.

{**props.children**}:-what ever between opening and closing tag our component.
ReatHooks:- 
Component: - it conation pieces of  code. Think code manageable, reuse our component

**Refs:** Refs provide way to access DOM nodes or react elements created in render method.

`class MyComponent extends React.Component {`
  `constructor(props) {`
    `super(props);`
    `this.myRef = React.createRef();`
  `}`
  `render() {`
    `return <div ref={this.myRef} />;`
  `}`
`} `

**Accessing Refs**
`const node = this.myRef.current;`

React Router
React-router-dom is required for web development. It wraps react-router and there for uses it as a dependency.

`This.props.history.push('cardInfo');`
`this.props.match.params.id`
`<li><Link to={{`
`pathname: '/post',`
`hash: '#submit',`
`search: '?name=nira'`
`}}>Post</Link></li>`

`<BrowserRouter>`
	`<Route path="/" extact component="payeeuser"/>`
	`<Route path="/" extact render={()=><h1>payeeuser</h1>}/>`
	`{this.state.auth ? <Route path="/admin" component="admin"/>:null}`
	`<Route path="/post/:id" component={post}></Route>`
	`<Redirect from="admin" to="/"/>`
`</BrowserRouter>`

Lazy Loading For React 16.6
`const Blogs = React.lazy(()=>`
`import('./Blog/Blog')`
`);`

`<Route path="/blog" render={()=> (`
`<Suspense fallback={<div>lazy loading</div>}>`
`<Blogs></Blogs>`
`</Suspense>`
`)}></Route>`





useState is used for react 16.8(for react hooks)



Real Dom : - ShouldComponentUpdate() ->  Render is called


**Redux**:- 
**Store**:- Stores entire application state
**Component**: wants to manpulate app state.
Dispatch
**Action**: predefined information (possibly with pay load)
**Reducers**:  Receive action and update state. (pure sync functions)Can be multiple . Combined reducers
(the store triggers all subscriptions when state update -  )
(pass update state as props to component).

getDerivedStateFromProp

**Class- based- stateful**
	• Access props via this pops
	• Manage internal state
	• Use life cycle method

**Functional - stateless**
	• Receive props as argument
	• No internal state
	• No life cycle methods

**React.PureComponent** is similar to React.Component. The difference between them is that React.Component doesn’t implement shouldComponentUpdate(), but React.PureComponent implements it with a shallow prop and state comparison.

From <https://reactjs.org/docs/react-api.html> 

**React Life Cycle:**

	• **Mounting**
		a. Constructor()
		b. Static getDerivedStateFromProp
		c. Render()
		d. componentDidMount()

	• **Update**:
		a. Static getDerivedStateFromProps()
		b. ShouldComponentUpdate()
		c. Render()
		d. getSnapshotBeforeUpdate()
		e. componentDidUpdate()

	• **Unmounting**:
		a. componentWillUnmount()

Errorhandling:
	1. Static getDerivedstateFromError()
	2. componentDidCatch()

**HOC (High order component)** High order component is function that takes component and return a new component.
`const EnhancedComponent = higherOrderComponent(WrappedComponent);`

**Context**
context provides a way to pass data through the component tree with out having to pass porps down manually at every level.

`const ThemeContext = React.createContext('light');`

`class App extends React.Component {`
  `render() {`
    `return (`
      `<ThemeContext.Provider value="dark">`
        `<Toolbar />`
      `</ThemeContext.Provider>`
    `);`
  `}`
`}`
`function Toolbar(props) {`
  `return (`
    `<div>`
      `<ThemedButton />`
    `</div>`
  `);`
`}`

`class ThemedButton extends React.Component {``
  `static contextType = ThemeContext;`
  `render() {`
    `return <Button theme={this.context} />;`
  `}`
`}`
`<MyContext.Consumer>`
  `{value => /* render something based on the context value */}`
`</MyContext.Consumer>`

**Fragments**

Fragment let you group list of children with out adding extra nodes to the DOM.

`render() {`
  `return (`
    `<React.Fragment>`
      `<ChildA />`
      `<ChildB />`
      `<ChildC />`
    `</React.Fragment>`
  `);`
`}`


**ShadowDom**: the shadow dom is browser technology designed primarily for scoping variable and css in web component.

**VirtualDom**: Virtual Dom is concept implemented by libraries in java script on top browser api.

Pure

Route rendering props:
Components should be used when you have an existing components that you want render.

Render: which takes inline finction, should only be used when you have to pass in scope variable to the component you want render.

The APIs of **useCallback and useMemo** look similar. They both take in a function and an array of dependencies.

useCallback(fn, deps);
useMemo(fn, deps);
**So what is the difference? useCallback** returns its function uncalled so you can call it later, while useMemo calls its function and returns the result.


`function foo() {`
  `return 'bar';`
`}`
`const memoizedCallback = useCallback(foo, []);`
`const memoizedResult = useMemo(foo, []);`
`memoizedCallback;`
`// ƒ foo() {`
`//   return 'bar';`
`// }`
`memoizedResult; // 'bar'`
`memoizedCallback(); // 'bar'`
`memoizedResult(); // 🔴 TypeError`

**Pure Component**

Now the Pure Component doesn't re-render because of the props and state in it (actually we don't have any) don't change but the Component and the Functional Component re-renders whenever the parent component re-renders.

You can use React.memo for functional components it's similar to Pure Component

Implement shouldComponentUpdate with Component to avoid unnecessary re-renders

https://dev.to/ashwin_mothilal/difference-between-pure-component-and-functional-component-51mi

**export default function(){}** 
can be used when the function doesn't have a name. There can only be one default export in a file. The alternative is a named export.

**In default export** the naming of import is completely independent and we can use any name we like.

then you can import that default export by omitting the curly braces:

Index and keys

https://robinpokorny.medium.com/index-as-a-key-is-an-anti-pattern-e0349aece318




