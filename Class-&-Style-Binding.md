index.html

```js
<ul>
   <li v-for='variant in variants' :key='variant.id'>
     <div :style='{ backgroundColor: variant.color, width: '10px', height: '10px' }'></div>
   </li>
</ul>
```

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