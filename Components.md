```js
Vue.component('NameOfComponent', {
   props: [message],
   template: `
    <div>
     <h1>I'm a component</h1>
     <h2>Aren't I beautiful?</h2>
    </div>
   `,
   data() {
      return {
         ... => Returns a fresh data object for each component
      }
   }
})
``` 

**The second object is called `options` object**

**The component has a template property which specifies the your component structure**

**back ticks will allow us to add another element**

**component template should contain exactly one root element => so just like React.js we should wrap the sibling elements inside a `div`**

# How can a component access outside data? 

Just like `React.js` we should use `props` to pass `data` to the child component

in order to access `props` we use `props` property of the options object

```js
Vue.component('NameOfComponent', {
   props: [message],
   template: `<div>{{ message }}</div>`,
   data() {
      return {
         ... => Returns a fresh data object for each component
      }
   }
})
``` 

**when to use `props` it is recommended to use `props validation`**

**in order to do that we can convert our props array into props object**

```js
Vue.component('NameOfComponent', {
   props: {
     message: {
        type: String,
        required: true,
        default: 'Hi'
     }
   },
   template: `<div>{{ message }}</div>`,
   data() {
      return {
         ... => Returns a fresh data object for each component
      }
   }
})
``` 