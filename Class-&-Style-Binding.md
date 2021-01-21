index.html

```js
<ul>
   <li v-for='variant in variants' :key='variant.id'>
     <div :style="{ backgroundColor: variant.color, width: '10px', height: '10px' }"></div>
   </li>
</ul>
```

**Note**: always remember use in `:style` => `""` insted of `''`

main.js

```js
var app = new Vue({
  el: '#app',
  data: {
    variants: [
       { id: 1, color: 'green', text: 'green' },
       { id: 2, color: 'red', text: 'red' }
    ]
  }
})
```

# Style Binding

index.html

```js
<h1 :style="{ color: color, fontSize: fontSize }"></h1>
```

main.js

```js
data: {
  color: 'red',
  fontSize: '13px'
}
```

# Style Bindings (Objects)

index.html

```js
<span :style="styleObject">...</span>
```

main.js

```js
data: {
  styleObject: {
    color: 'red',
    fontSize: '12px'
  }
}
```

# Style Bindings (Arrays)

index.html

```js
  <h1 :style="[styleObject, styleObject2]">...</h1>
  <button :disabled="!inStock">Add To Cart</button>
```

main.js

```js
data: {
  styleObject: {
     color: 'red',
     fontSize: '12px'
  },
  styleObject2: {
     margin: '5px',
     padding: '10px'
  },
  inStock: false
}
```

# add class conditionally

we want to change the background color of a button to grey when it's disable

index.html

```js
  <h1 :style="[styleObject, styleObject2]">...</h1>
  <button :disabled="!inStock" :class="{ disabledButton: !inStock }">Add To Cart</button>
```

styles.css

```js
disabledButton {
  background-color: '#ddd'
}
```

main.js

```js
data: {
  styleObject: {
     color: 'red',
     fontSize: '12px'
  },
  styleObject2: {
     margin: '5px',
     padding: '10px'
  },
  inStock: false
}
```

# Class Bindings (Conditionals)

```js
<div :class="[isActive ? 'activeClass' : '']"></div>

data: {
  isActive: true,
  activeClass: 'active'
}
```