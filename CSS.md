## 1. pointer-events: none

- This property can be used to disable pointer events on an image, so it cannot be dragged or right-clicked.
- When we want to click through a div, i.e. click the elements below the div, we can set the following property on the higher level div to allow clicking on events below it.
```css
pointer-events: none
``` 
To read more, click [here](https://stackoverflow.com/questions/3680429/click-through-div-to-underlying-elements).

## 2. VSCode giving errors in case of @tailwind, @screen, etc.

Visual Studio Code allows you to define [Custom Data for CSS Language Service](https://github.com/Microsoft/vscode-css-languageservice/blob/master/docs/customData.md).

For example, in your workspace’s .vscode/settings.json you can add:

```js
{
  "css.customData": [".vscode/css_custom_data.json"]
}
```
And then in .vscode/css_custom_data.json add:
```js
{
  "atDirectives": [
    {
      "name": "@tailwind",
      "description": "Use the @tailwind directive to insert Tailwind’s `base`, `components`, `utilities`, and `screens` styles into your CSS.",
      "references": [
        {
          "name": "Tailwind’s “Functions & Directives” documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives/#tailwind"
        }
      ]
    }
  ]
}
```
Note that you will have to reload the VS Code window for the change to be picked up.

Here is a copy of .vscode/css_custom_data.json, which contains all directives with short usage snippets (which in turn get syntax highlighted in vs code):
```js
{
  "version": 1.1,
  "atDirectives": [
    {
      "name": "@tailwind",
      "description": "Use the `@tailwind` directive to insert Tailwind's `base`, `components`, `utilities` and `screens` styles into your CSS.",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#tailwind"
        }
      ]
    },
    {
      "name": "@responsive",
      "description": "You can generate responsive variants of your own classes by wrapping their definitions in the `@responsive` directive:\n```css\n@responsive {\n  .alert {\n    background-color: #E53E3E;\n  }\n}\n```\n",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#responsive"
        }
      ]
    },
    {
      "name": "@screen",
      "description": "The `@screen` directive allows you to create media queries that reference your breakpoints by **name** instead of duplicating their values in your own CSS:\n```css\n@screen sm {\n  /* ... */\n}\n```\n…gets transformed into this:\n```css\n@media (min-width: 640px) {\n  /* ... */\n}\n```\n",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#screen"
        }
      ]
    },
    {
      "name": "@variants",
      "description": "Generate `hover`, `focus`, `active` and other **variants** of your own utilities by wrapping their definitions in the `@variants` directive:\n```css\n@variants hover, focus {\n   .btn-brand {\n    background-color: #3182CE;\n  }\n}\n```\n",
      "references": [
        {
          "name": "Tailwind Documentation",
          "url": "https://tailwindcss.com/docs/functions-and-directives#variants"
        }
      ]
    }
  ]
}
```
The original answer can be found [here](https://stackoverflow.com/a/61333686/13372062).

## 3. When using Vue Formulate with global styling using Tailwind, the styling gets purged

We should match `*.js` files in the purge config as well.
```js
purge: {
  content: ['./src/**/*.html', './src/**/*.vue', './src/**/*.js']
}
```

## 4. iOS 100vh fix

On iOS safari, 100vh causes some issues, we should use `min-height: 100vh` in conjunction to a webkit specific property to solve it:
```css
.min-h-screen {
  min-height: 100vh;
  min-height: -webkit-fill-available;
}
```
Link to the article can be found [here](https://allthingssmitty.com/2020/05/11/css-fix-for-100vh-in-mobile-webkit/).

## 4. The image doesn't respect the outer div's border-radius
Having the property `overflow-hidden` fixes the problem.
```css
 <div class="w-auto rounded-md overflow-hidden flex flex-col h-full">
   <img :src="inventoryItem.image" alt="car_img" class="object-contain" />
 </div>
```

## 5. The same class can be assigned properties later down the CSS.

```css
.text-error, .formulate-form-errors {
  @apply text-red-500;
  @apply text-xs;
  @apply font-normal;
}

.formulate-form-errors {
  @apply my-2;
}
```

## 6. `fixed`, `sticky`, etc. have their own stacking context

The <html> element is your only stacking context, so just follow the stacking rules inside a stacking context and you will see that elements are stacked in this order

1. The stacking context’s root element (the <html> element in this case)
2. Positioned elements (and their children) with negative z-index values (higher values are stacked in front of lower values; elements with the same value are stacked according to appearance in the HTML)
3. Non-positioned elements (ordered by appearance in the HTML)
4. Positioned elements (and their children) with a z-index value of auto (ordered by appearance in the HTML)
5. Positioned elements (and their children) with positive z-index values (higher values are stacked in front of lower values; elements with the same value are stacked according to appearance in the HTML)

- [ Link to the stackoverflow answer](https://stackoverflow.com/a/42076701)
- [What No One Told You About Z-Index](https://philipwalton.com/articles/what-no-one-told-you-about-z-index/)
- [4 reasons your z-index isn’t working (and how to fix it) — Coder Coder](https://www.freecodecamp.org/news/4-reasons-your-z-index-isnt-working-and-how-to-fix-it-coder-coder-6bc05f103e6c/)
- [Mozilla MDN docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Understanding_z_index/The_stacking_context?redirectlocale=en-US&redirectslug=Understanding_CSS_z-index%2FThe_stacking_context)
- [Stacking Changes Coming to position:fixed elements](https://developers.google.com/web/updates/2012/09/Stacking-Changes-Coming-to-position-fixed-elements)

## 7. To lock images to a fixed aspect ratio

- https://tailwindcss.com/course/locking-images-to-a-fixed-aspect-ratio/#app
- https://www.w3schools.com/howto/howto_css_aspect_ratio.asp

## 8. Tailwind CSS has it's screen breakpoints that can be used in css like this:

```css
<style scoped>
h1 {
  font-size: 150px;
}
@screen md {
  h1 {
    font-size: 300px;
  }
}
</style>
```

## 9. Account for any border and padding in the values you specify for an element's width and height.

`box-sizing: border-box;` tells the browser to account for any border and padding in the values you specify for an element's width and height. If you set an element's width to 100 pixels, that 100 pixels will include any border or padding you added, and the content box will shrink to absorb that extra width. This typically makes it much easier to size elements.
[Read more](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing)

## 10. Defining swapable utility colors in Tailwind (for creating themes)

```js
// tailwind.config.js
...
const {
  colors,
  backgroundColor,
  textColor,
  borderColor
} = require('./src/styles/colors');

module.exports = {
  ...
  theme: {
    extend: {
      ...
      colors,
      backgroundColor,
      textColor,
      borderColor,
      ...
    }
  },
  ...
};
```
```js
// colors.js
const colors = {
  'notification-danger': '#FA8C8C',
  'tg-light-text': '#666666',
  'gray-e9': '#E9E9E9',
  'gray-cc': '#CCCCCC',
  'gray-f9': '#F9F9F9',
  overlay: 'rgba(0, 0, 0, 0.6)',
  'notification-success': '#1ED090'
};

const backgroundColor = {
  'brand-primary': 'rgb(var(--color-brand-primary) / var(--tw-bg-opacity, 1))',
  'brand-secondary':
    'rgb(var(--color-brand-secondary) / var(--tw-bg-opacity, 1))',
  'brand-third': 'rgb(var(--color-brand-third) / var(--tw-bg-opacity, 1))'
};

const textColor = {
  'brand-primary':
    'rgb(var(--color-brand-primary) / var(--tw-text-opacity, 1))',
  'brand-secondary':
    'rgb(var(--color-brand-secondary) / var(--tw-text-opacity, 1))',
  'brand-third': 'rgb(var(--color-brand-third) / var(--tw-text-opacity, 1))'
};

const borderColor = {
  'brand-primary':
    'rgb(var(--color-brand-primary) / var(--tw-border-opacity, 1))',
  'brand-secondary':
    'rgb(var(--color-brand-secondary) / var(--tw-border-opacity, 1))',
  'brand-third': 'rgb(var(--color-brand-third) / var(--tw-border-opacity, 1))'
};

module.exports = { colors, backgroundColor, textColor, borderColor };
```
```css
/* themes.css */

.theme-dewaele {
  --color-brand-primary: 228 42 37;
  --color-brand-secondary: 228 42 37;
  --color-brand-third: 31 61 81;
}
.theme-turner {
  --color-brand-primary: 0 173 234;
  --color-brand-secondary: 0 173 234;
  --color-brand-third: 31 61 81;
}
.theme-vanderbuild {
  --color-brand-primary: 31 61 81;
  --color-brand-secondary: 159 153 116;
  --color-brand-third: 31 61 81;
}
.theme-soldandset {
  --color-brand-primary: 0 173 167;
  --color-brand-secondary: 234 126 0;
  --color-brand-third: 31 61 81;
}
```
Then apply the css class corresponding to the theme, at the root of the component/doc.

## 11.  You know that annoying thing when you're scrolled to an anchor and the site's sticky header covers it up?

That's fixable in 1 CSS declaration now!
```css
.heading {
  scroll-margin-top: 72px;
}
```
Browser support: Works natively in Chrome, FF, Edge, Opera. Supported in Safari, but with a non-standard property, `scroll-snap-margin-top`

## 12. Change colour of the cursor

```css
input {
  caret-color: red;
}
```

## 13. Multiple Class/ID selectors

Here is the “plain English” of “#header .callout”:

> Select all elements with the class name callout that are decendents of the element with an ID of header.

Here is the “plain English” of “#header.callout”:

> Select the element which has an ID of header and also a class name of callout.

There is a very neat article that sums it up pretty well, read it [here](https://css-tricks.com/multiple-class-id-selectors/).

There are also selectors like `:not()`, which you should [read about here](https://developer.mozilla.org/en-US/docs/Web/CSS/:not).

## 14. The best article to understand about margins, how they collapse, etc.

Read the article [here](https://www.smashingmagazine.com/2019/07/margins-in-css/).

## 15. Place items center, the easy one liner way:

```
  .ex1 .parent {
    display: grid;
    place-items: center;
  }
```
https://codepen.io/una/pen/YzyYbBx

## 16. Aligning text in select elements on Chrome and Edge:

While `text-align: center` works well in case of firefox, to make it work in case of edge and chrome, we have to use `text-align-last: center`.

## 17. When styling buttons using tailwind, use a combination of `active:` and `hover:` utilities to make rippl-y buttons.

eg: 
```html
class="px-6 text-white tg-mobile-button md:tg-desktop-button bg-brand-primary hover:bg-opacity-84 active:bg-opacity-100 shadow-lg"
```

## 18. CSS Safe areas
https://serversideup.net/using-tailwindcss-to-design-your-mobile-app/

## 19. Fighting the space between inline-block elements
https://css-tricks.com/fighting-the-space-between-inline-block-elements/

## 20. TailwindCSS inline text-opacity gripe

We have to always specify text color too when we apply text-opacity
For some reason, it doesn't seem to work with inherited color