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