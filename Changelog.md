## 0.4.0

- Change to return values sent to onChange handler</strong></p>

In previous versions of react-super-select.  When onChange was fired and no values were set.  The onChange callback would be called with an empty array
```js
[]
```

As of v0.4.0, when the user has not made any selections, the onChange handler will be called with 
```js
undefined
```


## 0.1.14

- Added the initialValue property so the control can be instantiated with a selected value

