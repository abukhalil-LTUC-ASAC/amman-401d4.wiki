# Single Minded Focus
Since the topics we will be going through relates to [single page apps (SPA's)](https://blog.pshrmn.com/how-single-page-applications-work/), we will be discussing how routing solves many problems arising from having SPA's with little to no helpful way to redisplay a content without redoing steps from `A -> Z`.

## Routing with Browser & Hash
- BrowserRouter is coupled with backend servers to handle requests (dynamic requests).
- HashRouter is the simple version that is used for static websites (fixed requests).

## Starting out
As shown below, router starts on the `ReacDOM.render` level, and can only house a single child so might as well start at the very top.
```
import { BrowserRouter } from 'react-router-dom';

ReactDOM.render((
  <BrowserRouter>
    <App />
  </BrowserRouter>
), document.getElementById('root'));
```
And from there, the path is taken into consideration and renders any component conditionally using the `<Route exact path='/' component={Home}/>` at any child level. This commonly paired with a `<switch>` tag and having all `<Route>`'s inside. Import with `import { Switch, Route } from 'react-router-dom'`

## Links and Params
params that comes from a `<Route>` can be accessed using `match.params.[var]` on the rendered component level. And Linking other pages is done easily with `<li><Link to='/'>Home</Link></li>` [but you might wonder why not use <a>](https://stackoverflow.com/questions/43087007/react-link-vs-a-tag-and-arrow-function)
## Other questions
You might have noticed it is not easy at all trying to pass states from child to parent, one way we discussed last time was using callbacks, another is using the more efficient but big library of redux. 

The child of a wrapped component takes in the wrapper's state and props, while maintaining own states and renders itself effectively. Chaining components in a way could be explained to be similar to chaining functions, and eventually be called [Higher-Order Components](https://reactjs.org/docs/higher-order-components.html).

And finally, a trick can a parent use to share all props with it’s children is using [React.Children](https://stackoverflow.com/questions/32370994/how-to-pass-props-to-this-props-children) to map all possible children, and clone valid children along with props property.
