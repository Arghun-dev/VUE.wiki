index.html

```js
<p v-if='inStock'>in stock</p>
<p v-else>out of stock</p>
```


main.js

```js
var app = new Vue({
  el: '#app',
  data: {
     inStock: true
  }
})
```