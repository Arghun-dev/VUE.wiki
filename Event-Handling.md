# v-on:click OR @click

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
    addToCart() {
      this.cart += 1
    }
  }
})
```

# @mouseover

index.html
```js
<img v-bind:src='image' />
<ul>
  <li v-for='variant in variants' :key='variant.id'>
    <p @mouseover='updateProduct(variant.url)'>{{ variant.name }}</p>
  </li>
</ul>
```

main.js
```js
var app = new Vue({
  el: '#app',
  data: {
    image: './assets/socks/green.png',
    variants: [
       { id: 1, name: 'green', url: './assets/socks/green.png' },
       { id: 2, name: 'blue', url: './assets/socks/blue.png' }
    ]
  },
  methods: {
    updateProducts(variantUrl) {
       this.image = variantUrl
    }
  }
})
```

@submit, @keyup.enter and so on...