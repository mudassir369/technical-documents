# Truthy and Falsy Values in JavaScript

In JavaScript, every value is secretly either true or false under the hood. When JavaScript needs to make a yes/no decision (like in an `if` statement), it looks at your value and asks "is this something or nothing?"

- Truthy -> "there's something here" -> treated as `true`

- Falsy -> "this is empty, zero, or absent" -> treated as `false`

---

## The Falsy Values (Only 8)

JavaScript has exactly 8 falsy values — everything else is truthy.

| Value | Type | Notes |
|---|---|---|
| `false` | Boolean | The literal false |
| `0` | Number | Zero |
| `-0` | Number | Negative zero |
| `0n` | BigInt | BigInt zero |
| `""` / `''` / ` `` ` | String | Empty string |
| `null` | Null | Intentional absence of value |
| `undefined` | Undefined | Uninitialized variable |
| `NaN` | Number | Not a Number |

```js
if (0)         console.log("runs"); 
if ("")        console.log("runs"); 
if (null)      console.log("runs"); 
if (undefined) console.log("runs"); 
if (NaN)       console.log("runs"); 
```

---

## Everything Else is Truthy

Some values that *surprise* developers:

```js
if ([])          console.log("runs"); 
if ("0")         console.log("runs"); 
if ("false")     console.log("runs"); 
if ({})          console.log("runs"); 
if (-1)          console.log("runs"); 
if (Infinity)    console.log("runs"); 
```

---

## How JavaScript convert to Boolean

Use `Boolean()` or `!!` to explicitly check a value's truthiness:

```js
Boolean(0);      // false
Boolean("");     // false
Boolean([]);     // true
Boolean({});     // true

!!"hello";       // true
!!null;          // false
!!0;             // false
!!"0";           // true  
```

---

## The `==` vs `===` Trap

Loose equality `==` triggers type coercion and can produce confusing results:

```js
0 == false        // true  
"" == false       // true
null == false     // false null only == undefined
null == undefined // true
[] == false       // true  
```

**Rule of thumb:** Always use `===` (strict equality) to avoid coercion surprises.

---


The most common bugs come from forgetting that `[]`, `{}`, `"0"`, and `"false"` are all **truthy**, and that `0` and `""` are **falsy**.