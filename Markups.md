# Markups in specified versions

## 1.0.0

```
const copy = require('clipboard-utility')

// Message is the result of operation, that can represent success or error structure.
const { message } = copy('test')

// Copy message and as a callback get result.
copy('test', ({ type, value }) => {
  if (type === 'error') {
    console.error(value)
  }
})
```

## 1.0.2

```
const copy = require('clipboard-utility')

// Result of operation, that can represent success or error structure.
const result = copy('test')

// Copy message and as a callback get result.
copy('test', ({ type, value }) => {
  if (type === 'error') {
    console.error(value)
  }
})
```

## 1.0.3


There are 2 ways to use that.

> Use destructuring to get properties

`const { success, value } = require('clipboard-utility')`

> Use callback to provide an action, after copy process is done

```
copy('reloadToURL', ({ success, value }) => {
  if (!success) {
    // early quit
  }

  // e.g
  history.push({ pathname: value })
})
```
