# Generate random color
```javascript
    const randomColor = (e) => {
      const hex = Math
        .floor(Math.random() * 16777215)
        .toString(16)
      e.target.setAttribute(
        'style',
        'background-color: #' + hex
      )
    }
```