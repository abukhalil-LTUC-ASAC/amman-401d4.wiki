# Context does matter
In react, this piece of work allows you to bypass all children till the very end to use any information, but only to the children of a provider block, and multiple provider blocks could exist and have exclusive content but why would you do that?

Now the fun part involves trying to manipulate the state context variables from the children upwards. This, in hindsight, was best used with react hooks instead of normal functions passed down as [I have just discovered](https://blog.logrocket.com/use-hooks-and-context-not-react-and-redux/). Using reducer with context _reduces_ the amount of code needed to handle state changes and allows `useEffect()` blocks to detect it automatically.

## Regarding [context hell](https://codethrasher.com/post/2019-08-02-the-path-to-hell/)
Any hell of type, you might encounter irl or at code, usually involves complexities and over engineered work. This specific hell could be well understood through [this GitHub issue](https://github.com/facebook/react/issues/14620), just grab some popcorns while analyzing what went wrong and how was it fixed.

It is generally said, context providers can be nested, and be exclusive but generally should not be so! [ProviorPack](https://dev.to/horusgoul/say-goodbye-to-provider-hell-with-react-component-pack-6ib) is the solution to go with.

## Cookies and such
This part is totally about functionality and connection with the backend and should be explored in [technicality and implementation](https://www.npmjs.com/package/react-cookies).