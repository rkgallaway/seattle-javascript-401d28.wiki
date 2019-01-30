### Siobhan's presentation: where is Siobhan?

### code review:

* scss:  &. .counter.positive example
* 

### Travis and testing
* NO UI testing
* focus on units
### index.js is the scaffolding - the 'rebar'
* the 'money' is in the app.js with other components brought in (possibly)
#### in class at 10:35 am
```
import React from 'react';

class Thing extends React.Component{
 render
}

export default Thing;
```
more examples:
```
<> =<React.fragment>
//also

export default props{

 return(
  <>
   <Thing />
  </>
 );
}
```
### dependencies
* enzyme
* enzyme-adapter-react-16
* --- naming convention important
* setupTests.js

```
// 'bootstrap' for all tests
import Enzyme, {shallow, render, mount} from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';

Enzyme.configure({adapter: new Adapter() });

global.shallow = shallow;
global.render = render;
global.mount = mount;
global.rootDirectory = __dirname;
'''

```
```
import React from 'react';
import renderer from 'react-test-renderer';

import Thing from '../../../components/thing';

describe ('<Thing />, () => {
 it('is Alive', () => {
  let app = shallow(<Thing />);
  expect(component.find('span').exists()).toBeTruthy();
 });

 it('changes state on a click', () =>{
  let component = mount(<Thing />);
  let button = component.find('button');
  button.simulate('click');
  expect(component.state('stuff')).toBe(false);
  expect(component.find('span').text()).toContain('false');
 });

it('renders correctly', () =>{
 const tree = renderer.crete(<Thing />).toJson();
 expect(tree).toMatchSnapSHot();
});
```
## AWS
* S3
* buckets are like directories
* accept defaults / uncheck boxes / upload into bucket 
* double check everythin gset to false
* actions . make public

#### AWS to gitignore...
* use cloudfront -will do an automated process
