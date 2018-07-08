# Welcome to the react-redux-todo wiki!

This is a Sample App with CRUD operations to understand React, Redux and implementations. 
## First about the React App.
This React App consists of multiple components :
   * App Component
       * Header Component
             This displays the simple header title.
       * Input Component
             This consists of an input textbox for the user to enter todo and a "Add Todo" submit button.
       * TodoItem Component 
             This component is responsible for displaying a single todo object with various edit, delete controls.
       * Footer Component
             This displays a simple footer title. 

## Next about Redux
   Redux consists of 3 things: Store, Actions, Reducers
### Store   
The application state is maintained in a safe vault in Store. Here the application state is mainly the list of todos. 

### Actions and ActionCreators
3 of them: 
* ADD_TASK
* DELETE_TASK
* EDIT_TASK

### Reducers
This consists of reducer implementation for all the above 3 operations. The reducer takes the input current state and action, and returns a new state for the store.

## REACT-REDUX integration
react-redux package glues the react and redux frameworks together. This contains a connect(..) method which takes 

`export const AppList = connect(
  mapStateToProps,
  mapDispatchToProps
)(App);`

mapStateToProps = this maps the redux store states as props for react components
mapDispatchToProps = this maps the operations that need to be invoked on the todo items like edit,delete, add. i.e. methods or functions to operate on

Usually container components (called smart components) make use of the connect(..) to connect to the redux store and pass down states as props to children components(called dumb components).

This following code tells there is a redux store used in your app. 
> 
`ReactDOM.render(
    <Provider store={store}>
        <AppList/>
    </Provider>,        
    document.getElementById('root')
);`
> 

## Storage
Finally, this stores the todos in localstorage and passes to redux store on start of the app and stores the todo changes thru' subscribe(..) method of redux store. 
At some point as time permits, a REST API or graphql served API will serve the todos with a MERN stack.

As a phased approach, first I created the react app with todos stored in a plain in memory array. So, you might find some commented code which I intenionally left out and not removed. Later I added Redux for state management. 