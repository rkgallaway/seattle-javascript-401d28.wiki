### Read
* [static rendering - enzyme](https://airbnb.io/enzyme/docs/api/shallow.html)
* [shallow mounting - enzyme](https://airbnb.io/enzyme/docs/api/render.html)
* [full mounting - enzyme](https://airbnb.io/enzyme/docs/api/mount.html)
* [snapshot testing](https://jestjs.io/docs/en/snapshot-testing)
* [deploying react apps to aws cloudfront](https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e)
* [ci in react/aws](https://medium.freecodecamp.org/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c)
### Skim
* [selenium](https://www.seleniumhq.org/)
* [web driver](https://webdriver.io/)
* [nightmare](http://www.nightmarejs.org/)
### Bookmark
* [enzyme](https://airbnb.io/enzyme/docs/api/)
* [nightmare](http://www.nightmarejs.org/)
* [AWS](https://aws.amazon.com/)

#### code example:
```
import { shallow } from 'enzyme';
import sinon from 'sinon';
import Foo from './Foo';

describe('<MyComponent />', () => {
  it('renders three <Foo /> components', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find(Foo)).to.have.lengthOf(3);
  });

  it('renders an `.icon-star`', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find('.icon-star')).to.have.lengthOf(1);
  });

  it('renders children when passed in', () => {
    const wrapper = shallow((
      <MyComponent>
        <div className="unique" />
      </MyComponent>
    ));
    expect(wrapper.contains(<div className="unique" />)).to.equal(true);
  });

  it('simulates click events', () => {
    const onButtonClick = sinon.spy();
    const wrapper = shallow(<Foo onButtonClick={onButtonClick} />);
    wrapper.find('button').simulate('click');
    expect(onButtonClick).to.have.property('callCount', 1);
  });
});
```