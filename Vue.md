## 0. In case of vue not being recognised as a global command

Make sure you have Yarn bin in your path, read [here](https://github.com/vuejs/vue-cli/issues/347#issuecomment-552093986)

## 1. Transitions only work in certain cases

Vue provides a transition wrapper component, allowing you to add entering/leaving transitions for any element or component in the following contexts:

- Conditional rendering (using v-if)
- Conditional display (using v-show)
- Dynamic components
- Component root nodes

#### Not mentioned explicitly in the docs but sometimes when the component doesn't change, but data inside it changes, adding a unique `:key` attribute that changes as the data changes, makes the element transitionable too.
I used this^ in Mitali's birthday project,
```html
<template>
...
  <transition name="fade" mode="out-in">
    <Wish :key="counter" :wish="wishes[counter]" />
  </transition>
...
</template>
<script>
export default {
  data() {
    return {
      counter: 0
    };
  },
  mounted() {
    setInterval(() => {
      if (this.counter === this.wishes.length - 1) this.counter = 0;
      else this.counter++;
    }, 9000);
  },
  computed: {
    wishes() {
      return this.$store.state.wishes;
    }
  }
}
</script>
```
[Here](https://vuejs.org/v2/api/#key) you can find about the key attribute (Notice how it mentions that it can trigger transitions).
You can refer the docs to read more [here](https://vuejs.org/v2/guide/transitions.html#Transitioning-Single-Elements-Components).

## 2. Making any component respond to v-model/making custom input components

By default, v-model on a component uses value as the prop and input as the event, but some input types such as checkboxes and radio buttons may want to use the value attribute for a different purpose. Using the model option can avoid a conflict in such cases.
We need to add a prop and dispatch an event on changes, then we define a model:

```js
export default {
  model: {
    prop: 'selectedOption',
    event: 'updateSelectedOption'
  },
}
```

Example from docs:
```js
Vue.component('base-checkbox', {
  model: {
    prop: 'checked',
    event: 'change'
  },
  props: {
    checked: Boolean
  },
  template: `
    <input
      type="checkbox"
      v-bind:checked="checked"
      v-on:change="$emit('change', $event.target.checked)"
    >
  `
})
```
We implemented this in the case of Foodouken's dropdown. For further reading, click [here](https://vuejs.org/v2/guide/components-custom-events.html#Customizing-Component-v-model).

## 4. To access parent's meta field

https://github.com/vuejs/vue-router/issues/704#issuecomment-250788821

## 5. Router props: Function mode

You can create a function that returns props. This allows you to cast parameters into other types, combine static values with route-based values, etc.
```js
const router = new VueRouter({
  routes: [
    { path: '/search', component: SearchUser, props: (route) => ({ query: route.query.q }) }
  ]
})
```
The URL `/search?q=vue` would pass `{query: 'vue'}` as props to the SearchUser component.

Try to keep the props function stateless, as it's only evaluated on route changes. Use a wrapper component if you need the state to define the props, that way vue can react to state changes.

For further reading, click [here](https://router.vuejs.org/guide/essentials/passing-props.html#object-mode).

## 6. Meta object, vue router

Meta object in vue-router can be used to pass extra info with each route. 
It can also be used to generate meta tags (what I did for Daix.co). 
You can have any meta property be a function that accepts `route` as a param, eg:
```js
{
   path: '/page1',
   component: Page1Component,
   meta: {
      title: route => `dynamic title is ${route.query.param}`
   }
}
```

## 7. Javascript line breaks don't work in vue template by default.

The CSS property `whitespace: pre-wrap` ensures that Whitespace is preserved by the browser. 
Text will wrap when necessary, and on line breaks.

## 8. `v-model` modifiers

- `.lazy` - listen to change events instead of input
- `.number` - cast valid input string to numbers
- `.trim` - trim input

Click [here](https://vuejs.org/v2/api/#v-model) to read more.

## 9. v-html

Updates the element’s innerHTML. **Note that the contents are inserted as plain HTML - they will not be compiled as Vue templates.** If you find yourself trying to compose templates using v-html, try to rethink the solution by using components instead.

> Dynamically rendering arbitrary HTML on your website can be very dangerous because it can easily lead to **XSS attacks**. Only use v-html on trusted content and never on user-provided content.

> In **single-file components**, scoped styles will not apply to content inside v-html, because that HTML is not processed by Vue’s template compiler. If you want to target `v-html` content with scoped CSS, you can instead use CSS modules or an additional, global `<style>` element with a manual scoping strategy such as BEM.

Click [here](https://vuejs.org/v2/api/#v-html) to read more.

## 10. v-text

Updates the element’s textContent. If you need to update the part of textContent, you should use `{{ Mustache }}` interpolations.

```html
<span v-text="msg"></span>
<!-- same as -->
<span>{{msg}}</span>
```
Click [here](https://vuejs.org/v2/api/#v-text) to read more.

## 11. Vue lifecycle hooks use template pattern.

To read about template design pattern, click [here](https://sourcemaking.com/design_patterns/template_method).

## 12. Image load and error events:

On the image tag in Vue, you can listen to the `load` and `error` events to know if the src has loaded or it has given error.

## 13. errorCaptured hook

It does not capture all errors, using a global error handler is recommended. i spoke about this in my talk at Vue.js Berlin.

## 14. v-pre

Note: It does not expect expression.

Usage:

Skip compilation for this element and all its children. You can use this for displaying raw mustache tags. Skipping large numbers of nodes with no directives on them can also speed up compilation.

Example:

```html
<span v-pre>{{ this will not be compiled }}</span>
```

Click [here](https://vuejs.org/v2/api/#v-pre) to know more.

## 15. v-cloak

This directive will remain on the element until the associated Vue instance finishes compilation. Combined with CSS rules such as:
```css
[v-cloak] { 
  display: none 
}
```
```html
<div v-cloak>
  {{ message }}
</div>
``` 
This directive can be used to hide un-compiled mustache bindings until the Vue instance is ready.

Click [here](https://vuejs.org/v2/api/#v-cloak) to read more.

## 16. Destruction hooks aren't fired on window reload/app refresh.

When we reload/refresh the app, the destruction hooks of the component aren't called.

## 16. 7 secret patterns

https://github.com/chrisvfritz/7-secret-patterns/blob/master/slides-2018-03-03-spotlight-export.pdf

## 17. add prefix to routes without need of parent route and parent component

```js
//router.js

// If you use prefixRoutes function, make sure that your child routes start with a '/'
function prefixRoutes(prefix, routes) {
  return routes.map(route => {
    route.path = prefix + '' + route.path;
    return route;
  });
}

const routes = [
  ...prefixRoutes('/tenant/:tenantSlug/menu', [...tenantCMSRoutes]),
];
```
## 18. Auto import components with prefix "Base"

```js
// Globally register all base components for convenience, because they
// will be used very frequently. Components are registered using the
// PascalCased version of their file name.

import Vue from 'vue';

// https://webpack.js.org/guides/dependency-management/#require-context
const requireComponent = require.context(
  // Look for files in the current directory
  '.',
  // Do not look in subdirectories
  false,
  // Only include "Base" prefixed .vue files
  /Base[\w-]+\.vue$/
);

// For each matching file name...
requireComponent.keys().forEach(fileName => {
  // Get the component config
  const componentConfig = requireComponent(fileName);
  // Get the PascalCase version of the component name
  const componentName = fileName
    // Remove the "./" from the beginning
    .replace(/^\.\//, '')
    // Remove the file extension from the end
    .replace(/\.\w+$/, '');

  // Globally register the component
  Vue.component(componentName, componentConfig.default || componentConfig);
});
```

## 19. v-click-outside causes issues with custom tailwind material inputs

The material inputs I made for WhyNotEarth (with fly out labels), they wouldn't work when tapped on them. It was due to the v-click-outside applied on a dropdown near those inputs.
Refer to the original issue [here #278](https://github.com/whynotearth/foodouken.com/issues/278).

## 20. Sidebar auto closing

If you have a Sidebar with `router-link`s, triggered via `v-if`, it gets closed upon clicking on a link. Refer to Dewaele code.

## 21. `.exact` Modifier

The `.exact` modifier allows control of the exact combination of system modifiers needed to trigger an event.
```html
<!-- this will fire even if Alt or Shift is also pressed -->
<button v-on:click.ctrl="onClick">A</button>

<!-- this will only fire when Ctrl and no other keys are pressed -->
<button v-on:click.ctrl.exact="onCtrlClick">A</button>

<!-- this will only fire when no system modifiers are pressed -->
<button v-on:click.exact="onClick">A</button>
```
[Link to the docs.](https://vuejs.org/v2/guide/events.html#exact-Modifier)

## 22. Facing slower dev builds? App crashes and nightmares?
Check your tailwind config. Enabling all the variants blows up the css in dev mode and compilation will take forever.

## 23. `@click.prevent`
It cancels the event if it is cancelable, meaning that the default action that belongs to the event will not occur.
Read more [here](https://vuejs.org/v2/guide/events.html#Event-Modifiers).

## 34. `@click.self`
```html
<!-- only trigger handler if event.target is the element itself -->
<!-- i.e. not from a child element -->
<div v-on:click.self="doThat">...</div>
```

## 35. Use `{ root: true }` when you want to dispatch an action of another module within an action of other module.
```js
  let lang = payload?.lang || getters.getUserLocale,
      formName = payload?.formName;

    if (lang) setI18nLanguage(lang, formName);
    else {
      return new Promise((resolve, reject) => {
        dispatch('fetchProfile')
          .then(response => {
            lang = response.data.language;
            setI18nLanguage(lang, formName);
            resolve(response);
          })
          .catch(error => {
            let overlayPayload = {
              model: {
                title: 'Failed to fetch profile data',
                message: error.message
              }
            };
            dispatch('overlay/triggerOverlay', overlayPayload, { root: true });
            reject(error);
          });
      });
    }
  }
```

## 36. Prop Casing (camelCase vs kebab-case)

HTML attribute names are case-insensitive, so browsers will interpret any uppercase characters as lowercase. That means when you’re using in-DOM templates, camelCased prop names need to use their kebab-cased (hyphen-delimited) equivalents:
```js
Vue.component('blog-post', {
  // camelCase in JavaScript
  props: ['postTitle'],
  template: '<h3>{{ postTitle }}</h3>'
})
```
```js
<!-- kebab-case in HTML -->
<blog-post post-title="hello!"></blog-post>
```

Again, if you’re using string templates, this limitation does not apply.

## 37. `v-model.number` causes issues when entering values like `12.05` i.e decimals starting with a `0` in an html number input.

Using plain v-model is suggested.

## 38. handleClickOutside using addEventListener

## 39. Change router tag
Sometimes we want `<router-link>` to render as another tag, e.g `<li>`. Then we can use tag prop to specify which tag to render to, and it will still listen to click events for navigation.
```html
<router-link to="/foo" tag="li">foo</router-link>
<!-- renders as -->
<li>foo</li>
```
[Read more](https://router.vuejs.org/api/#tag)

## 40. webpackBundleAnalyser

```
yarn add -D webpack-bundle-analyser
```
```js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer')
  .BundleAnalyzerPlugin;

module.exports = {
  configureWebpack: {
    plugins: [new BundleAnalyzerPlugin()]
  }
};
```
## 41. webpack chunk splitting
```js
configureWebpack: {
    optimization: {
      splitChunks: {
        minSize: 10000,
        maxSize: 250000
      }
    }
  }
```
## 42. PWA Configuration
[Read here](https://github.com/vuejs/vue-cli/tree/dev/packages/%40vue/cli-plugin-pwa#configuration)

## 43. Vue Router Advanced Matching Patterns

> `vue-router` uses path-to-regexp as its path matching engine, so it supports many advanced matching patterns such as optional dynamic segments, zero or more / one or more requirements, and even custom regex patterns. Check out its documentation for these advanced patterns, and this example of using them in `vue-router`.
[read more here](https://router.vuejs.org/guide/essentials/dynamic-matching.html#advanced-matching-patterns)

See example code [here](https://github.com/vuejs/vue-router/blob/dev/examples/route-matching/app.js)

## 44. `router-link` or `a` tags in general do not obey full width/height rules

Use `display: inline-block` to solve this problem.
[Stackoverflow question](https://stackoverflow.com/questions/18585069/why-anchor-tag-does-not-take-height-and-width-of-its-containing-element).

## 45. If your property depends on something that will get loaded later during in the application (for eg: a key from api response in the store), it's best to use a computed property than using `data()`
```js
// locale will turn up to be undefined in this case.
data() {
    return {
      properties: [
        // We need to specify the locale param here since the locale param is required, and this is not a child route.
        {
          to: {
            name: 'PropertyDetail',
            params: { propertyId: 1, locale: this.getUserLocale }
          },
          name: 'Property 1'
        },
        {
          to: {
            name: 'PropertyDetail',
            params: { propertyId: 2, locale: this.getUserLocale }
          },
          name: 'Property 2'
        }
      ]
    };
  }
```
```js
// locale will work as expected here.
properties() {
      return [
        // We need to specify the locale param here since the locale param is required, and this is not a child route.
        {
          to: {
            name: 'PropertyDetail',
            params: { propertyId: 1, locale: this.getUserLocale }
          },
          name: 'Property 1'
        },
        {
          to: {
            name: 'PropertyDetail',
            params: { propertyId: 2, locale: this.getUserLocale }
          },
          name: 'Property 2'
        }
      ];
    }
```
## 46. To make a library available globally to all the packages via webpack, to add proxies and set max event listeners
```js
const webpack = require("webpack");
// const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

const EventEmitter = require('events');
const emitter = new EventEmitter();
emitter.setMaxListeners(50);

module.exports = {
  devServer: {
    proxy: {
      '/api': {
        target: 'http://127.0.0.1:8000',
        headers: {
          'X-Forwarded-Host': '127.0.0.1:8080'
        },
        changeOrigin: true
      },
      '/authentication/login': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },

      // URLs to redirect to legacy Django application
      '/dashboard': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },
      '/profile': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },
      '/transaction/': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },
      '/reports': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },
      '/organization': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },
      '/poules': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },
      '/commissielijsten/': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },
      '/marketing': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      },
      '/static': {
        target: 'http://127.0.0.1:8000',
        changeOrigin: true
      }
    }
  },
  configureWebpack: {
    plugins: [
      // new BundleAnalyzerPlugin(),
      new webpack.ProvidePlugin({
        $: 'jquery',
        jQuery: 'jquery',
        moment: 'moment'
      })
    ]
  }
}
```

## 47. Vue eslint rules

https://eslint.vuejs.org/rules/

## 48. To create transparent wrappers for child components

We can use `v-on="$listeners"` on the grandchild to allow all the events from the grandchild to be available to the grandparent.

Grandparent:
```html
<Calendar
      v-model="visitDate"
      :highlighted="highlightedDates"
      @changed-year="getHighlightedDates"
    />
```
Parent:
```html
<template>
  <DatePicker
    v-model="date"
    v-bind="$attrs"
    name="visitDate"
    :language="calendarLocale[$i18n.locale]"
    :inline="true"
    :full-month-name="true"
    :monday-first="true"
    :disabled-dates="disabledDates"
    v-on="$listeners"
  >
    <span slot="prevIntervalBtn">
      <i class="far fa-chevron-left w-full text-right" />
    </span>
    <span slot="nextIntervalBtn">
      <i class="far fa-chevron-right" />
    </span>
  </DatePicker>
</template>
```
Read more [here](https://vuejs.org/v2/api/#vm-listeners).

## 49. Vue stuff

https://gist.github.com/guanzo/6e334b62e6660450eabd112c2bc98350

## 50. Using `@input` on select input causes issues on Safari

When using `@input` along with v-model on a select input, the select doesn't show the selected option in safari, the default option is shown always. To fix this, use `@change` instead of `@input`.

## 51. [Vuex] Trigger actions in one module from other namespaced module
```js
dispatch(
  'snackbar/show',
  {
     type: 'success',
     message: i18n.t('bid_snackbar_success')
  },
  { root: true }
);
```
Read it in the docs, [here](https://vuex.vuejs.org/guide/modules.html#accessing-global-assets-in-namespaced-modules).

## 52. Do not use optional chaining in Vue templates.

Do not use optional chaining in vue’s template, you can run into syntax errors thrown by Webpack since Vue 2 doesn’t support optional chaining in templates, for more info, refer to this [issue](https://github.com/vuejs/vue/issues/11088).

## 53. When handling 404 errors, best to use `router.replace` instead of `router.push`

It acts like `router.push`, the only difference is that it navigates without pushing a new history entry, as its name suggests - it replaces the current entry.

It prevents the case where the user would be stuck in a loop, being sent to the 404 page again and again upon clicking the browser back button.
[Read more](https://router.vuejs.org/guide/essentials/navigation.html#router-replace-location-oncomplete-onabort)

## 54. To use images

Either we can use
```html
<img src="@/assets/img/dewaele_groep_logo.png" />
```
or
```html
<img src="DewaeleGroepLogo" />
```
where `DewaeleGroepLogo` is a module import.

In cases of fallbacks, for eg:
This would not work
```html
<img src="brand.picture || '@/assets/img/dewaele_groep_logo.png'" />
```
But, this would work
```html
<img src="brand.picture || DewaeleGroepLogo" />
```

## 55. For CSS imports, we would have to use absolute paths

Where `~` represents root.
```css
@font-face {
  font-family: 'Glyphicons Halflings';

  src: url('~@/assets/fonts/glyphicons-halflings-regular.eot');
  src: url('~@/assets/fonts/glyphicons-halflings-regular.eot?#iefix') format('embedded-opentype'), url('~@/assets/fonts/glyphicons-halflings-regular.woff2') format('woff2'), url('~@/assets/fonts/glyphicons-halflings-regular.woff') format('woff'), url('~@/assets/fonts/glyphicons-halflings-regular.ttf') format('truetype'), url('~@/assets/fonts/glyphicons-halflings-regular.svg#glyphicons_halflingsregular') format('svg');
}
```

## 56. How to best do constants in Vue components.

```js
// Component
import constantMixin from './ConstantMixin.js";


const MAX = 5;
const MIN = 0;

export default {
  name:"MyComponent",
  mixins:[
    constantMixin({ MAX, MIN }),
  ],
}
```

```js
// ConstantMixin.js
export default function constantMixin(constants={}){
  const computed = {};
  
  Object.keys(constants).forEach((key)=>{
    computed[key] = ()=>constants[key];
  });
  
  return { computed };

}
```

# 55. Object spread operator and mapState helper, interesting stuff

[Read here](https://vuex.vuejs.org/guide/state.html#object-spread-operator)

# 56. Event listeners on the components should not be changed case of

The recommended way of using the props is: 
- Declare them in camelCase.
- Use them in kebab-case.

However, for events, they should be listened in the exact case that they were emitted in. So if an event was emitted in camelCase, use `@camelCaseEvent=""`

## 57. Checkbox `v-model` value bindings

```html
    <input
      v-model="query.test"
      type="checkbox"
      name="test"
      :true-value="1"
      :false-value="0"
    />
```
[Read more](https://vuejs.org/v2/guide/forms.html#Checkbox-1)

## 58. `BaseRecursiveRender`

```html
<template>
  <component :is="tag" v-bind="$attrs" v-on="$listeners">
    <slot name="render" :item="item" />
    <template v-if="item[recursiveKey]">
      <BaseRecursiveRender
        v-for="(child, index) in item[recursiveKey]"
        :key="`${index}_${uniqueId()}`"
        :tag="tag"
        :item="child"
        :recursive-key="recursiveKey"
        class="tw-ml-3 tw-border-l"
      >
        <template #render="{ item }">
          <slot name="render" :item="item" />
        </template>
      </BaseRecursiveRender>
    </template>
  </component>
</template>

<script>
import uniqueId from 'lodash/uniqueId'

export default {
  name: 'BaseRecursiveRender',
  inheritAttrs: false,
  props: {
    tag: {
      type: String,
      default: 'div'
    },
    item: {
      type: Object,
      default () { return {} }
    },
    recursiveKey: {
      type: String
    }
  },
  methods: { uniqueId }
}
</script>
```

## 59. How to emit events from a functional component.

```html
  <button
    type="button"
    class="link tw-font-semibold"
    @click="listeners['selectMyself'](collaborator)"
  >
    Mezelf selecteren
  </button>
```
[Read the answer here](https://stackoverflow.com/a/53505581).

## 60. Functional component using render function (jsx)

```js

Vue.component('mapbox-option-render', {
  functional: true,
  props: {
    value: {
      type: Object,
      required: true
    }
  },
  render (createElement, context) {
    const place = context.props.value.place_name_nl
    return createElement('span', place)
  }
})
```