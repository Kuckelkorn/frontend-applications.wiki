# Svelte

## What is Svelte

Svelte is a frameworking tool that enables the developer to write more efficient coding just like the industry standard of React, Vue and Angular. The framework you use is dependant on own preference. The reason I chose for Svelte is because Svelte is becoming more and more popular in the industry, React is still leading but because this is a more peronal project I wanted to learn Svelte instead of React. I also believe it is easier to write and understand.

Before making this application I watched this video from Brad Traversy as a starting point for Svelte.
[Link to video](https://www.youtube.com/watch?v=3TVy6GdtNuQ)

## How did I apply Svelte?

First I started with cloning my previous repository from the last course about Frontend Data. There I already initialised Svelte but without using it. It mostly was vanillaJS so I had to rewrite most of that code or at least copy them into svelte files. Svelte makes use of components just like other frameworks.

So for starters I copied all the data from my index.html to fit in a svelte file.
for example when making a form. Instead of writing in html it is possible to use the same syntax like in the code example below.

```javascript
<section>
  <form on:submit|preventDefault={findRecipes}>
    <input bind:value={ingredient} id="ingredient" type="text" name="ingredient">
    <button type="submit"> Find recipe</button>
  </form>
</section>
```

Ofcourse this isn't evreything in a svelte file. A svelte file is structured with a script tag at the top level. Where your javascript lives and to import other svelte components or stores.

So for the same svelte file as in the example above let's see how the file really looks.

```javascript
<script>
  import {RecipeStore} from '../stores/recipeStore'
  let ingredient = ''

  function findRecipes(){
    const apiKEY = API_KEY
    const recipe = fetch("https://api.spoonacular.com/recipes/complexSearch?apiKey=" + apiKEY + "&query=" + ingredient + "&number=4")
    
    recipe
      .then(response => response.json())
      .then(data => {
        data = data.results
        return data
      })
      .then(data => {
        RecipeStore.update((currentData) => {
          currentData = data
          return currentData
        })
      })
  }
</script>

<section>
  <form on:submit|preventDefault={findRecipes}>
    <input bind:value={ingredient} id="ingredient" type="text" name="ingredient">
    <button type="submit"> Find recipe</button>
  </form>
</section>
```

One more thing I would like to explain about is stores. In React one would make use of states. In svelte one can use a store to store database like data. By using stores it is possible to use that store over your entire site when calling the store instead of either rerouting the data from all the components to the top level app. Or pasting all the data in every file however that would overcomplicate things.

example from a stores file and how to import it for your component.

Example of a store file

```javascript
import {writable} from "svelte/store";

export const MenuStore = writable([
  
```

This is a empty database that can be filled from a an external data coming from an API. When using a store make sure it is writeable.

Importing the file in a component.

```javascript
<script>
  import Chart from "./Chart.svelte";
  import { TasteStore } from "../stores/tasteStore";

  let show
  function checkStore(store){
    if (store.length === 0) {
      show = 'hidden'
      return show
    } else {
      show = 'show'
      return show
    }
  }
  $: checkStore($TasteStore)
  
</script>
```
