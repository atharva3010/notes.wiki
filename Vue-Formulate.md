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

https://codesandbox.io/s/vue-formulate-append-8wspp?file=/src/components/Formulate.vue