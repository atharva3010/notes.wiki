## 1. Fieldset and legend

![Output](https://i.ibb.co/kG4Hyy6/image.png)
- [Fieldset](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset)
- [Legend](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/legend)

## 2. Preventing autofilling with autocomplete="new-password"

If you are defining a user management page where a user can specify a new password for another person, and therefore you want to prevent auto-filling of password fields, you can use autocomplete="new-password".

This is a hint, which browsers are not required to comply with. However modern browsers have stopped auto-filling <input> elements with autocomplete="new-password" for this very reason. For example, Firefox version 67 (see bug 1119063) stopped auto-filling in this case; however, Firefox 70 (see bug 1565407) can suggest securely-generated passwords but does not autofill a saved password. See the autocomplete compatibility table for more details.

https://developer.mozilla.org/en-US/docs/Web/Security/Securing_your_site/Turning_off_form_autocompletion

#### NOTE: To prevent LastPass autocomplete button from showing up, use the attribute: `data-lpignore="true"`.

## 3. Use `type="text"` and `inputmode="number"` instead of using `type="number"`

It [may be preferable to](https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/) use a text input rather than a number input for accessibility reasons. You can use the inputmode="numeric" and pattern="[0-9]*" attributes to force a number keypad for mobile users.

## 4. Input type "date" isn't properly supported on iOS Safari and not supported at all on Desktop safari.

## 5. To force a download, use the download attribute

```html
<a href="/images/myw3schoolsimage.jpg" download>
```
To read more, visit [here](https://www.w3schools.com/tags/att_a_download.asp).

## 6. `data-*` attribute

The data-* attribute is used to store custom data private to the page or application.

The data-* attribute gives us the ability to embed custom data attributes on all HTML elements.

The stored (custom) data can then be used in the page's JavaScript to create a more engaging user experience (without any Ajax calls or server-side database queries).

The data-* attribute consists of two parts:

The attribute name should not contain any uppercase letters, and must be at least one character long after the prefix "data-"
The attribute value can be any string
Note: Custom attributes prefixed with "data-" will be completely ignored by the user agent.

[Read more](https://www.w3schools.com/tags/att_data-.asp).

## 7. `<pre>` tag

The `<pre>` tag defines preformatted text.

Text in a `<pre>` element is displayed in a fixed-width font, and the text preserves both spaces and line breaks. The text will be displayed exactly as written in the HTML source code.

[Read more](https://www.w3schools.com/tags/tag_pre.asp)

## 8. Autocomplete OTP

When dealing with SMS validation code form, don't forget to add the autocomplete attribute with the value "one-time-code". 

It allows iOS to autofill the input with the incoming SMS 📩

## 9. Input `onBlur` event doesn't fire if you made a custom input and set `display:none` on it

A proper way to solve that issue is to make the input transparent and put it behind the custom made element.

```html
<template>
  <div :data-type="context.type" :class="context.classes.element">
    <!-- Toggle Button -->
    <label :for="context.id" class="cursor-pointer">
      <!-- toggle -->
      <div class="relative">
        <!-- input -->
        <input
          v-model="context.model"
          type="checkbox"
          v-bind="context.attributes"
          class="toggle__line absolute rounded-full border-none cursor-pointer"
          @blur="context.blurHandler"
        />
        <!-- line -->
        <div
          class="toggle__line bg-gray-cc border-2 border-gray-cc rounded-full"
        />
        <!-- dot -->
        <div
          class="toggle__dot border-0.5 border-black border-opacity-25 absolute w-7 h-7 my-auto bg-white rounded-full inset-y-0"
        />
      </div>
    </label>
  </div>
</template>
```

## 10. Disable HTML validations for a particular input using `novalidate`.

Add “novalidate” to the form tag, and “formnovalidate” to the submit input.