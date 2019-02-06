### Read
* [worlds easiest guide to redux](https://medium.freecodecamp.org/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6)
* [testing with redux and enzyme](https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9)
* [testing reducers](https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1)
### Watch
* [Abramov Tutorials](https://egghead.io/courses/getting-started-with-redux)
### Bookmark
* [Redux Docs](https://redux.js.org/)
* [enzyme-redux](https://www.npmjs.com/package/enzyme-redux)
* [middleware tests with a mock store](https://github.com/codefellows/seattle-javascript-401n4/blob/master/lectures/36-asynchronous-actions/demos/todo/client/src/app/middleware/__test__/reporter.test.js)

1st reading... not an article.  a BOOK
* Redux is a predictable state container for JavaScript apps.

#### testing dependency examples:
```
"dependencies": {
    "babel-preset-es2015": "^6.18.0",
    "babel-preset-react": "^6.16.0",
    "babel-preset-stage-0": "^6.16.0",
    "react": "^15.4.1",
    "react-dom": "^15.4.1",
    "react-redux": "^5.0.1",
    "redux": "^3.6.0"
  },
  "devDependencies": {
    "babel-jest": "^18.0.0",
    "babel-loader": "^6.2.10",
    "babel-plugin-transform-decorators-legacy": "^1.3.4",
    "enzyme": "^2.7.0",
    "jest": "^18.1.0",
    "react-addons-test-utils": "^15.4.1",
    "react-test-renderer": "^15.4.1",
    "redux-mock-store": "^1.2.1",
    "webpack": "^1.14.0",
    "webpack-dev-server": "^1.16.2"
  }
```
#### original submission was made last week when readings were out of order... and this made absolutely no sense. making a bit more sense now everything below is new:
### Reading notes:
### redux principle #1:
* One application STATE OBJECT managed by ONE STORE
### redux principle #2:
* The only way to change the state is to emit an action, an object describing what happened
### redux principle #3:
* To specify how the state tree is transformed by actions, you write pure reducers
## Redux is a predictable state container for JavaScript apps
* assists with state management
* redux like tossing state up into the air and knowing that it can be pulled in when needed (kindof)
* bank / cahier / vault analogy
  * Bank vault = redux store
  * state = money
  * 'Have a single source of truth: The state of your whole application is stored in an object tree within a single Redux store.'
* only way to change state is with an action
#### create store:
```
import { createStore } from "redux"; //an import from the redux library
const store = createStore();  // an incomplete solution - for now.
```
#### redux exports a function
```
export default (state) => {
  return state
}
```
### testing:
* not really understanding, will need explanation and practice...
#### example a:
```
describe('>>>H O M E --- Shallow Render REACT COMPONENTS',()=>{
    let wrapper
     const output = 10

    beforeEach(()=>{
        wrapper = shallow(<Home output={output}/>)
        
    })

    it('+++ render the DUMB component', () => {
       expect(wrapper.length).toEqual(1)
    });
      
    it('+++ contains output', () => {
        expect(wrapper.find('input[placeholder="Output"]').prop('value')).toEqual(output)
    });
    
});
```
#### example b:
```
//*******************************************************************************************************
describe('>>>H O M E --- REACT-REDUX (Mount + wrapping in <Provider>)',()=>{
    const initialState = {output:10}
    const mockStore = configureStore()
    let store,wrapper

    beforeEach(()=>{
        store = mockStore(initialState)
        wrapper = mount( <Provider store={store}><ConnectedHome /></Provider> )
    })


    it('+++ render the connected(SMART) component', () => {
       expect(wrapper.find(ConnectedHome).length).toEqual(1)
    });

    it('+++ check Prop matches with initialState', () => {
       expect(wrapper.find(Home).prop('output')).toEqual(initialState.output)
    });

    it('+++ check action on dispatching ', () => {
        let action
        store.dispatch(addInputs(500))
        store.dispatch(subtractInputs(100))
        action = store.getActions()
        expect(action[0].type).toBe("ADD_INPUTS")
        expect(action[1].type).toBe("SUBTRACT_INPUTS")
    });

});
```
#### snapshot:
// Snapshot for Home React Component
describe('>>>H O M E --- Snapshot',()=>{
    it('+++capturing Snapshot of Home', () => {
        const renderedValue =  renderer.create(<Home output={10}/>).toJSON()
        expect(renderedValue).toMatchSnapshot();
    });
});
```
