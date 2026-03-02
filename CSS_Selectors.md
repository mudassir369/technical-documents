# CSS Selectors
CSS selectors are used to select HTML elements so you can apply styles to them.

## Basic Selectors
### 1. Element Selector

Selects all elements of a given type.
```bash
p {
  color: blue;
}
```

Selects all `<p>` tags.

### 2. ID Selector (#)

Selects a single element with a specific id.

```bash
#header {
  background-color: yellow;
}
```
```bash
<div id="header">Hello</div>
```

ID must be unique in the page.

### 3. Class Selector (.)

Selects elements with a specific class.
```bash
.box {
  border: 1px solid black;
}
```
```bash
<div class="box">Item</div>
```

Multiple elements can use the same class.

### 4. Universal Selector (*)

Selects all elements.
```bash
* {
  margin: 0;
  padding: 0;
}
```

Used for reset styles.

## Grouping Selector

### 1. Group Selector (,)

Apply same style to multiple selectors.

```bash
h1, h2, h3 {
  color: red;
}
```

## Combinator Selectors

These define relationships between elements.

### 1. Descendant Selector (space)

```bash
div p {
  color: green;
}
```

Selects all `<p>` inside `<div>` (at any depth)

### 2. Child Selector (>)

```bash
div > p {
  color: orange;
}
```

Selects only direct child `<p>` of `<div>`

### 3. Adjacent Sibling Selector (+)

```bash
h1 + p {
  color: purple;
}
```

Selects the first `<p>` immediately after `<h1>`

## Pseudo-Class Selectors

Select elements in a specific state.

### 1. Hover
```bash
button:hover {
  background-color: green;
}
```

### 2. Active
```bash
button:active{
    background-color: yellow;
}
```


