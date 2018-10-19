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
