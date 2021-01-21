# first example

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

# second example

index.html

```js
  <p v-if='inventory > 10'>in stock</p>
  <p v-if='inventory <= 10 && inventory > 0'>Almost sold out</p>
  <p v-else>out of stock</p>
```

main.js

```js
  var app = new Vue({
    el: '#app',
    data: {
       inventory: 100
    }
  })
```