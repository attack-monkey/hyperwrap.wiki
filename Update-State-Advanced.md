*Coming soon*

## Basics

To update state, specify the node in the state object to update, followed by the value.

```javascript

updateState('deep/nested/thing', newValue);

```

*Adding nodes* - Use the above syntax. If parent nodes aren't created yet, they will be created for you.

*Deleting nodes* - Make the `newValue` undefined. Any parent node clean up will also be taken care of.

## Updating without rerendering

By default hyperwrap will rerender your React app on state change.

If however you are making multiple state changes at once - this is not ideal.

Instead pass the  `{ rerender: false }` flag to stop the app from rerendering...

```javascript

updateState('deep/nested/thing', newValue, {rerender: false});

```

## Updating multiple nodes at once

The following can be used to update multiple state nodes, before re-rendering...

```javascript

updateMulti([
  { node: 'deep/nested/thing', updateValue: newValue1 },
  { node: 'another/deep/nested/thing', updateValue: newValue2 }
]);

```
Again, if you don't want to rerender after the state updates - pass the `{ rerender: false }` flag.

e.g.

```javascript

updateMulti([
  { node: 'deep/nested/thing', updateValue: newValue1 },
  { node: 'another/deep/nested/thing', updateValue: newValue2 }
], {
  rerender: false
});

```