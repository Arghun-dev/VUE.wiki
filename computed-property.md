for example we want to show `arghun mousanezhad` which `arghun` and `mousanezhad` are completely separated values

index.html

```js
<p>{{ firstName }} {{ lastName }}</p>

OR

<p>{{ title }}</p>
```

main.js

```js
var app = new Vue({
   data: {
      firstName: 'arghun',
      lastName: 'mousanezhad'
   },
   computed: {
      title() {
         return this.firstName + ' ' + this.lastName
      }
   }
})
```