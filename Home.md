What is Ninety?
---------------

**Ninety** is an MVVM-flavor web application framework built as a [function graph](https://github.com/1e14/1e14/wiki/Key-Concepts#function-graph).

> The name "ninety" comes from the fact that Ninety looks at the app 'from the side', focusing on data flow, and avoiding HTML and CSS altogether.

Getting Started
---------------

First, get the npm package:

`npm i ninety`

Then render a text directly to the DOM:

```javascript
import {createDomDiffApplier} from "ninety";
const renderer = createDomDiffApplier();
renderer.i.d_diff({
  del: {},
  set: {
    "body.childNodes.0:span.innerText": "Hello World!"
  }
});
```