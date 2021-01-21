# click event

index.html

```js
  <button v-on:click='cart += 1'>Add Cart</button>
  <p>{{ cart }}</p>
```

main.js

```js
var app = new Vue({
  el: '#app',
  data: {
    cart: 0
  }
})
```

# writing function (methods)

index.html

```js
  <button v-on:click='addToCart'>Add Cart</button>

  <p>{{ cart }}</p>
```

main.js

```js
var app = new Vue({
  el: '#app',
  data: {
    cart: 0
  },
  methods: {
    addToCart: function() {
      this.cart += 1
    }
  }
})
```