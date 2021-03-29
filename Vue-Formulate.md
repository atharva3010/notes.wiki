## 1. To append to the base styles, use array syntax.
eg:
```js
const buttonStyles = 'bg-vanderbuild-primary';
...
  {
    type: 'submit',
    label: 'Inloggen',
    inputClass: [buttonStyles]
  },
...
```

## 2. To add regex-based validations, we should use the alternate array syntax.
```js
{
    type: 'password',
    name: 'password',
    label: 'Enter a new password',
    validation: [
      ['bail'],
      ['required'],
      ['min', 6],
      ['matches', /^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#$%^&*])(?=.{8,})/]
    ],
    validationMessages: {
      matches:
        'Password must contain at least one numeric digit, one uppercase and one lowercase letter.'
    }
  },
```

## 3. A way to access the input slots via schema itself.

Quoting @justin-schroeder
> @atharva3010 you can use a "slot component" to modify the slot yes. https://vueformulate.com/guide/inputs/slots/#slot-components

## 4. Icons inside inputs.
```html
<FormulateForm class="space-y-5" v-model="values" @submit="submitted">
    <div>
      <div class="font-medium text-sm mb-1">Transfer amount:</div>
      <div class="relative flex">
        <div
          class="absolute inline-flex items-center justify-center border border-gray-400 text-sm bottom-0 w-12 h-full bg-gray-200 rounded-l"
        >€</div>
        <FormulateInput
          type="text"
          name="amount_0"
          placeholder="0.00"
          :outer-class="['w-full']"
          :wrapper-class="['flex flex-col']"
          :input-class="['pl-16']"
        />
      </div>
    </div>

    <div>
      <div class="font-medium text-sm mb-1">Donation to United Nations:</div>
      <div class="relative flex">
        <FormulateInput
          type="select"
          name="currency"
          :options="{ usd: 'US$', eur: '€', brl: 'R$' }"
          :outer-class="['absolute text-sm bottom-0 w-20 bg-transparent']"
          :wrapper-class="['']"
          :input-class="['border-none bg-transparent focus:shadow-outline']"
        />
        <FormulateInput
          type="text"
          name="amount_1"
          placeholder="0.00"
          :outer-class="['w-full']"
          :wrapper-class="['flex flex-col']"
          :input-class="['pl-24']"
        />
      </div>
    </div>

    <div>
      <div class="font-medium text-sm mb-1">Money recipient:</div>
      <div class="relative flex">
        <div
          class="text-green-500 absolute inline-flex items-center justify-center bottom-0 w-10 h-full"
        >
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="21" height="21">
            <path
              fill="currentColor"
              d="M19,4H5A3,3,0,0,0,2,7V17a3,3,0,0,0,3,3H19a3,3,0,0,0,3-3V7A3,3,0,0,0,19,4Zm-.41,2-5.88,5.88a1,1,0,0,1-1.42,0L5.41,6ZM20,17a1,1,0,0,1-1,1H5a1,1,0,0,1-1-1V7.41l5.88,5.88a3,3,0,0,0,4.24,0L20,7.41Z"
            ></path>
          </svg>
        </div>
        <FormulateInput
          type="text"
          name="amount_2"
          placeholder="Recipient email address"
          :outer-class="['w-full']"
          :wrapper-class="['flex flex-col']"
          :input-class="['pl-10']"
        />
      </div>
    </div>

    <FormulateInput type="submit" label="Send the money"/>
  </FormulateForm>
```
https://codesandbox.io/s/vue-formulate-append-8wspp?file=/src/components/Formulate.vue

## 5. Array Option Syntax for select inputs?

https://github.com/wearebraid/vue-formulate/issues/184

## 6. Default styles not applying in case of slotComponents?

> You apply them yourself since you control the markup. They’re available in `context.classes.label`

## 7. If you use `confirm` validation rule, it will get triggered even if both inputs are empty

In case the confirmation fields are optional, this can be irritating prevention from submission. To prevent this, provide a default empty string as value to the inputs.
```js
{
    type: 'password',
    name: 'password1',
    autocomplete: 'new-password',
    label: 'Je nieuw wachtwoord',
    value: '',
    validation: [
      ['bail'],
      ['optional'],
      ['min', 6, 'length'],
      ['matches', /^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#$%^&*])(?=.{8,})/]
    ],
    validationMessages: {
      matches:
        'Password must contain at least one numeric digit, one uppercase and one lowercase letter.'
    }
  },
  {
    type: 'password',
    name: 'password2',
    autocomplete: 'new-password',
    label: 'Herhaal je nieuw wachtwoord',
    value: '',
    validation: 'confirm:password1',
    validationName: 'Password'
  }
```
**NOTE: If you are copying data from API response, make sure to provide an empty string as value again**
```js
fetchUserProfile().then(response => {
      this.values = response.data;
      this.values.password1 = '';
      this.values.password2 = '';
    });
```

## 8. `resetValidation` only hides the errors, it does not clear them.

## 9. Check if form has errors using the `@validation` event.

## 10. Use `@submit-raw` event to get the payload and show errors even in case of validation errors.

## 11. Plugin to swap the validation name that gets shown.
Can just use `validationNameStrategy` option in the vue formulate config.

## 12.`performValidation()`
To perform validation on a specific input or form that has a `ref` on it.
Eg: `this.$refs.daysInput.performValidation();`

## 13. VueFormulate codepen that shows inputs with dropdowns and buttons inside

```html
<div>
      <div class="font-medium text-sm mb-1">Donation to United Nations:</div>
      <div class="relative flex">
        <FormulateInput
          type="select"
          name="currency"
          :options="{ usd: 'US$', eur: '€', brl: 'R$' }"
          :outer-class="['absolute text-sm bottom-0 w-20 bg-transparent']"
          :wrapper-class="['']"
          :input-class="['border-none bg-transparent focus:shadow-outline']"
        />
        <FormulateInput
          type="text"
          name="amount_1"
          placeholder="0.00"
          :outer-class="['w-full']"
          :wrapper-class="['flex flex-col']"
          :input-class="['pl-24']"
        />
      </div>
    </div>
```

Find the codepen [here](https://codesandbox.io/s/vue-formulate-append-8wspp?file=/src/components/Formulate.vue:623-1318).

## 14. Changing the locale of VueFormulate doesn't re-run the validations

In order for inputs to have their locale automatically changed when setLocale is called, 2 things must be true:

* The input must be nested inside a FormulateForm
* The the FormulateForm must have a name attribute.

Other than that, no other changes are required in userland.

UPDATE: Re-runs validation on any named FormulateForms when setLocale is called to change the language of the messages.

## 15. By default, `required` validates whitespace too in case of text inputs.

Use `required:trim` for desired results.