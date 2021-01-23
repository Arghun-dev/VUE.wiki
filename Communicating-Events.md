Imagine we have a button inside a component, and we want to increment a cart value outside of that component, every time user clicks the button,

So, we call that function `addToCart()` inside of my component (products component), and I want to `update the product` every time `addToCart()` function calls, 


```js
Vue.compoent('product', {
   ...
   addToCart() {
      this.$emit('add-to-cart')
   }
})
```

```js
<product :premium="premium" @add-to-cart="updateCart"></product>
```

```js
var app = new Vue({
   ...
   data: { 
      cart: 0
   },
   methods: {
      updateCart() {
         this.cart += 1
      }
   }
})
```

