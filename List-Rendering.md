# first example

index.html

```js
  <ul>
    <li v-for='detail in details'>{{ detail }}</li>
  </ul>

  <ul>
    <li v-for='product in products' :key='product.productId'>{{ product.productName }}</li>
  </ul>
```

main.js

```js
  var app = new Vue({
     el: '#app',
     data: {
        details: ['arghun', 'sahand', 'shahla'],
        products: [
           { productCode: 12, productName: 'test1' },
           { productCode: 15, productName: 'test2' },
           { productCode: 13, productName: 'test3' }
        ]
     }
  })
```