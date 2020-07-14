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