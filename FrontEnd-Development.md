# Front End Development
_**Note**: Refer to [File Structure](https://github.com/johnenrickplenos/artteestic/wiki/File-Structure) to know where to place the files_
## Modules, Components, and Helpers

```
<template>
  <div>

  </div>
</template>
<script>
export default{
  data(){

  },
  props: {

  },
  methods: {

  }
}
</script>
<style scoped>

</style>

```

### Creating Modules
To create a module, create a _.vue_ file with vue template content.


### Creating component
To create a component, just create a _.vue_ file with vue template content. Be sure to comment the props and methods that provides interface to other _components_. Always make sure that components have documentation in wiki

### Creating a Helper
There are two ways to create helper, edit the `quick_helper` or create a new helper file.  
```
import Vue from 'vue'
Vue.mixin({
  methods: {
    sampleHelper(){
      return 'hello world'
    }
  }
})
```
#### Quick Helper
Quick helper are helpers that are short not-so-complex function. Just edit the `quick_helper` and add new method with `Vue.mixin`
#### New Helper
To create a new helper, create a new js file and use [Vue Mixin](https://vuejs.org/v2/guide/mixins.html) to add a new method that can be called by all vue instances. Then include the new helper with [Routing Helper](#routng-helpers)

## Advance

### Routing
#### Creating a route
To create a route for module, just edit the  `module_routes.js`.

#### Routing helpers
To route a helper, just edit helpers.js

