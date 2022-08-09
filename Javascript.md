## 1. Console string manipulation patterns:

What you are seeing there is the string substitution patterns that are built into console.log() or console.debug().

The pattern goes as I have presented below:

`%s` for a String

`%d` or `%i` for Number

`%f` for Floating points

`%o` for an Object

`%j` for a JSON

So essentially you are replacing the specifier with the values supplied as so:
```js
var name = 'Chris';
console.log('Hi, my name is %s.', name);
// Hi, my name is Chris.

console.debug('Hi, my name is %s.', name);
// Hi, my name is Chris.
```
Link to the source can be found [here](https://stackoverflow.com/a/42406242/13372062).

Alternatively, to display an object, we can also use `console.dir(obj)`. Although, note that it also points to the reference, so it shouldn't be used in production.

## 2. Base64 encoding/decoding

We can use the window methods `btoa()` & `atob()` to encode a string into base64 and decode it.

```js
var str = "Hello World!";
var enc = window.btoa(str); //SGVsbG8gV29ybGQh
var dec = window.atob(enc); //Hello World!
```
_Note: You can try without the `window.` too, it works without it in dev console._
You can read more about it [here](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/atob).

## 3. Continously running functions

We can use setInterval to execute a function after said intervals.

```js
var intervalID = window.setInterval(myCallback, 500, 'Parameter 1', 'Parameter 2');

function myCallback(a, b)
{
 // Your code here
 // Parameters are purely optional.
 console.log(a);
 console.log(b);
}
```
or
```js
setInterval(function(){ 
  alert("Hello"); 
 }, 3000);
```
here ^, he first execution will take place after 3000ms.

For further reading, click [here](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setInterval).

## 4. A function to be executed after the timer expires.

We can use setTimeout to call a function after a set period of time.

```js
function delayedAlert() {
  timeoutID = window.setTimeout(window.alert, 2*1000, 'That was really slow!');
}

function clearAlert() {
  window.clearTimeout(timeoutID);
}
```

An example that I once used: 
```
setTimeout(() => {
  this.$confetti.stop();
}, 5000);
```

For further reading, click [here](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setTimeout).

## 5. Why do in some cases we write `window.` while in some cases we don't, yet it works either way?

It's because it's explicit, so nobody thinks you're just accidentally assigning to a global variable.
For reading the full explanation, go [here](https://stackoverflow.com/questions/33305936/why-do-we-write-window).

## 6. Self invoking functions.

Function expressions can be made "self-invoking".
A self-invoking expression is invoked (started) automatically, without being called.
Function expressions will execute automatically if the expression is followed by ().
You cannot self-invoke a function declaration.
You have to add parentheses around the function to indicate that it is a function expression:

```js
(function () {
  var x = "Hello!!";  // I will invoke myself
})();
```
The function above is actually an anonymous self-invoking function (function without name).

For further reading about functions, click [here](https://www.w3schools.com/js/js_function_definition.asp).

## 7. Using reduce() to create an contact list grouped by first letter of each contact name.

Assuming the list is sorted.
```js
let rawData = [
  { name : 'Animals', id : 10},
  { name : 'Batteries', id : 7},
  { name : 'Baggage', id : 12 },
  { name : 'Cake', id : 7},
]

let data = rawData.reduce((r, e) => {
  // get first letter of name of current element
  let group = e.name[0];
  // if there is no property in accumulator with this letter create it
  if(!r[group]) r[group] = {group, children: [e]}
  // if there is push current element to children array for that letter
  else r[group].children.push(e);
  // return accumulator
  return r;
}, {})

// since data at this point is an object, to get array of values
// we use Object.values method
let result = Object.values(data)

console.log(result)
```

Read the whole discussion [here](https://stackoverflow.com/questions/51009090/sort-and-group-objects-alphabetically-by-first-letter-javascript).

## 8. JavaScript Loading Priorities in Chrome

The image can be found [here](https://miro.medium.com/max/2363/1*mup-d72EhOKZgrmGCkhizg.png)
![JS Loading priorities](https://miro.medium.com/max/2363/1*mup-d72EhOKZgrmGCkhizg.png)
The full article can be found [here](https://medium.com/dev-channel/javascript-loading-priorities-in-chrome-57c54cfa6672)

## 9. Gitlab FE Development Guide

https://docs.gitlab.com/ee/development/fe_guide/

## 10. `Promise.all()`

By default, javascript executes in serial. To await multiple resources in parallel, you can await on `Promise.all()`:
Read the answers [here on StackOverflow](https://stackoverflow.com/questions/35612428/call-async-await-functions-in-parallel).

## 11. Why let is not hoisted.

Unlike other variable types, let doesn't get hoisted and [this article](https://dmitripavlutin.com/variables-lifecycle-and-why-let-is-not-hoisted/) sums up well.

## 12. Normal javascript isn't reactive, we need to use getters to watch for changes

## 13. Functions declared using the `function` keyword get hoisted, while arrow functions don’t get hoisted.

## 14. `null` is also an object in Javascript

## 15. To append items to the top of the array/front of the array

We can use the `unshift()` method to add items to the front of the array.
```js
var name = [ "john" ];
name.unshift( "charlie" );
name.unshift( "joseph", "Jane" );
console.log(name);
```
The output is shown below:
```js
[" joseph "," Jane ", " charlie ", " john "]
```

#### NOTE: `array.shift()` removes the first element of the array.

## 16. Default and named exports both from the same module

ES6 module syntax allows for a single default export and any number of named exports. In fact, you can have both named exports and a default export in the same module.

Here is an example:

```js
// src/animals.js
export default function() {
  console.log('We are all animals!');
}

export function cat() {
  console.log('Meeeow!');
}

export function dog() {
  console.log('Rufff!');
}
```

In this case, you could import the default and named exports like so:

```js
// src/index.js
import animals, { cat, dog } from './animals.js';

animals(); // "We are all animals!"
cat();     // "Meeeow!"
dog();     // "Rufff!"
```

[Read more](https://2ality.com/2014/09/es6-modules-final.html)

## 16. Awaiting `setInterval`

```js
async function waitUntil(condition) {
  return await new Promise(resolve => {
    const interval = setInterval(() => {
      if (condition) {
        resolve('foo');
        clearInterval(interval);
      };
    }, 1000);
  });
}
```
Read more [here](https://stackoverflow.com/a/56469184)

## 17. Deep cloning of an array of objects
Deep cloning is required to make sure that we don't modify the original objects when doing manipulations before sending the data over to the api.
```js
async submitBid({ state, commit }, payload) {
    let bid = {
        ...payload,
        ...state.propertyConditions
      },
      // Need to clone this deeply in order to not affect the main form data in case an error is present and user needs to edit stuff, ex: city data
      buyers = JSON.parse(JSON.stringify(state.propertyBuyers)),
      bidId = null,
      bidStatusResponse = null;

    const response = await createPropertyBid(bid);
    bidId = response.data.id;

    for (let index = 0; index < buyers.length; index++) {
      const buyer = buyers[index];

      delete buyer.required_toggle;
      buyer.city = buyer.city.id;
      if (buyer.company_city) buyer.company_city = buyer.company_city.id;

      await addPropertyBuyers(bidId, buyer);
    }
  }
```

## 18. Intl.NumberFormat

The Intl.NumberFormat object enables language-sensitive(locale based) number formatting.
```js
const number = 123456.789;

console.log(new Intl.NumberFormat('de-DE', { style: 'currency', currency: 'EUR' }).format(number));
// expected output: "123.456,79 €"
```

This should be used instead of `toLocaleString()` since it seems to perform better when dealing with a large set of numbers, for more info look at the stack overflow answer [here](https://stackoverflow.com/questions/39751736/what-is-the-relation-between-number-prototype-tolocalestring-and-intl-numberfo#:~:text=prototype.-,toLocaleString()%20.,a%20large%20amount%20of%20numbers.)

## 19. Promises chaining

```js
new Promise(function(resolve, reject) {

  setTimeout(() => resolve(1), 1000); // (*)

}).then(function(result) { // (**)

  alert(result); // 1
  return result * 2;

}).then(function(result) { // (***)

  alert(result); // 2
  return result * 2;

}).then(function(result) {

  alert(result); // 4
  return result * 2;

});
```
Here the flow is:

* The initial promise resolves in 1 second (*),
* Then the .then handler is called (**).
* The value that it returns is passed to the next .then handler (***)
* …and so on.

[Read more](https://javascript.info/promise-chaining)

## 20. Async and Await in loops

Await works in normal loops like for, while, etc. Loops like forEach are not promise-aware. It cannot support async and await. You cannot use await in forEach.

If you use await in a map, map will always return an array of promises. This is because asynchronous functions always return promises.

Read the brilliant article [here](https://zellwk.com/blog/async-await-in-loops/).

## 21. Is it okay to skip a slash before the url query params?

Since HTTP and HTTPS are special schemes, any HTTP or HTTPS URL must satisfy the first of those three options - that is, http: or https: followed by a scheme-relative-special-URL string, which:

> must be "//", followed by a valid host string, optionally followed by ":" and a URL-port string, optionally followed by a path-absolute-URL string.

A path-absolute-URL string is defined to start with a slash, but is explicitly optional in the definition of an absolute-URL string above; thus, it is permissible to go straight from the host to the "?" and query string, and so URLs like http://example.com?query are legal.

Of course, none of this provides a cast-iron guarantee that every web server or HTTP library will accept such URLs, nor that they will treat them as semantically equivalent to a URL that contains the slash. But as far as spec goes, skipping the slash is completely legal.

Read the complete answer [here](https://stackoverflow.com/a/42193734)

## 22. Iterators in depth, ES6

Read the complete article [here](https://hacks.mozilla.org/2015/04/es6-in-depth-iterators-and-the-for-of-loop/).

## 23. JavaScript follows `call-by-sharing` when objects are passed as arguments to a function.

[Read this](https://stackoverflow.com/a/3638034)

## 24. Fetch data patterns

[This article](https://dev.to/karataev/handling-a-lot-of-requests-in-javascript-with-promises-1kbb) explains various ways to handle multiple requests, it also proposes the best way to do so. Find the repository [here](https://github.com/karataev/fetch-data-patterns).

## 25. Computed properties in JavaScript Objects

We can use square brackets in an object literal, when creating an object. That’s called computed properties.
```js
let fruit = prompt("Which fruit to buy?", "apple");

let bag = {
  [fruit]: 5, // the name of the property is taken from the variable fruit
};

alert( bag.apple ); // 5 if fruit="apple"
```
The meaning of a computed property is simple: `[fruit]` means that the property name should be taken from fruit.

So, if a visitor enters "apple", bag will become `{apple: 5}`.
To read more, visit [here](https://javascript.info/object#computed-properties).

## 26. Issues with some date formats on Safari

https://stackoverflow.com/questions/61515967/how-to-convert-a-string-in-yyyy-mm-dd-format-to-a-javascript-date-object-without#comment108818997_61516014

https://stackoverflow.com/questions/2587345/why-does-date-parse-give-incorrect-results

## 27. Destructing the parameter object of a function to skip certain arguments at will

```js
created () {
    this.fetchOffices({}) // Empty object is necessary to pass since we are destructuring
  },
  methods: {
    fetchOffices ({ url = '/api/office', queries }) {
      this.isLoading = true

      $.ajax({
        type: 'GET',
        url: url,
        data: queries
      }).done(data => {
        this.officeData = data
        this.isLoading = false
      }).fail(() => {
        alert('Er ging iets mis bij het ophalen van de kantoren')
        this.isloading = false
      })
    }
  }
```

## 28. Always add a return after a callback invocation

```
router.beforeEach((to, from, next) => {
  if (!store.state.account.token && to.name !== 'Token') {
    const token = localStorage.getItem('iam-token')
    if (token) {
      // Token has been found in browser localstorage, validate it to make sure it's active
      store.commit('account/storeToken', token)

      return $.ajax({
        type: 'GET',
        url: '/api/auth-account'
      }).done(function (data) {
        store.commit('account/setCurrentUser', data)
        $.ajaxSetup({
          headers: {
            Authorization: 'Token ' + token
          }
        })

        return next()
      }).fail(function (jqXhr) {
        if (jqXhr.status < 500) {
          // If we receive a 500 status we assume the IAM servers are (temporarily) unreachable. Don't redirect to
          // the login page but let the Controller display the 'IAM not reachable' message.
          window.location = '/authentication/login'
          return next(false)
        }
      })
    } else {
      // No token in the store and no token in the browser localstorage
      window.location = '/authentication/login'
      return next(false)
    }
  } else {
    return next()
  }
})
```

To read more, [this](https://stackoverflow.com/questions/55714808/how-to-make-nextfalse-in-beforerouteenter-prevent-vue-router-from-navigating-t#comment98115917_55714808) and [this](https://eslint.org/docs/rules/callback-return)

## 29. Nullish Coalescing Operator

A very common task in development handle with Falsy values, because sometimes the values we need are evaluated like false but we need to distinguish null and undefined for the rest, This case typically applies getting a default value. [Reference babel](https://babeljs.io/docs/en/babel-plugin-proposal-nullish-coalescing-operator)

To follow the next example I recommend watch my [test file](https://github.com/dezkareid/posts-resources/blob/master/experimental-features-js/__test__/nullish-coalescing-operator.test.js)

Example: Create a function to get the role of user and role property can be: null, undefined or empty.
The function looks like this
https://miro.medium.com/max/1356/0*UoFWD-J0ZyVVn_9J

In this case empty string is a valid value, but is a falsy value so we get a wrong result

Solving this problem using typeof
https://miro.medium.com/max/1400/0*mEU-EiIuGAAV2Tam

We need to check the value of user.role and if is not null or undefined we can return the value in other way returns a default value

Solving this problem using Nullish Coalescing Operator
https://miro.medium.com/max/1400/0*7XqKi2Oa8q4hktVk

We just add the operator and that’s all

## 30. To check if a property exists in an object

Use `Object.hasOwnProperty.call(obj, prop)`, reason why is explained [here](https://stackoverflow.com/a/12017703)

## 31. Binding of this in `array.map()` or `array.forEach()` kind of methods

If we use an arrow function as a callback, then the binding is correct:
```js
a = {
  foo: 'bar',
  things: [1, 2, 3],
  showFooForEach: function() {
    this.things.map((thing) => {
      console.log(this.foo, thing);
    });
  }
}

a.showFooForEach();
```

If we don't want to use arrow functions, then we can use `bind()`:
```js
a = {
  foo: 'bar',
  things: [1, 2, 3],
  showFooForEach: function() {
    this.things.map(function(thing) {
      console.log(this.foo, thing);
    }.bind(this));
  }
}

a.showFooForEach()
```

From MDN:
> The bind() method creates a new function that, when called, has its this keyword set to the provided value, with a given sequence of arguments preceding any provided when the new function is called.

For more info, read [this answer](https://stackoverflow.com/a/31866436) on Stack Overflow.

## 32. Optional function callings

https://www.reddit.com/r/JSdev/comments/oafg6t/the_optional_call_form_of_optional_chaining_is_an/?utm_source=share&utm_medium=ios_app&utm_name=iossmf

## 33. The SetInterval/SetTimeout exceptions are not caught by try...catch clauses in the parent function.

Avoid this

>     The error is raised but not catched

```js
try {
  setTimeout(() => {
    throw new Error("An exception is raised");
  }, 1000);
} catch (error) {
  console.error({ error });
}
```

`"Uncaught Error: An exception is raised" at <anonymous>:3:11`

✅ Do this instead

>     The error is raised and catched

```js
setTimeout(() => {
  try {
    throw new Error("An exception is raised");
  } catch (error) {
    console.error({ error });
  }
}, 1000);
```

`Error: An exception is raised at <anonymous>:3:11`

Read the blog post [here](https://abdessalam.dev/blog/try-catch-exceptions-settimeout-setinterval/).

## 34. When dealing with default values for arguments

```js
// We provide an empty object as default value to payload because we de-structure it later on
export function getPropertiesGroup (payload = {}) {
  const { url = '/api/v3/property-groups', params } = payload
  return httpClient.get(url, { params })
}
```
If `url` is `undefined`, only then will the default be applied, for all other falsy values, the check does not work.
So,
```
{} // url will be set to the default

{ url: undefined } // url will be set to the default

{ url: '' } // url will be set to ''

{ url: null } // url will be set to null
```
Read more [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters#passing_undefined_vs._other_falsy_values)

Read more here: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters#passing_undefined_vs._other_falsy_values

## 35. WebComponent event issues:

- When listening to `events` from a web-component, the event values are inside an array called `detail`, hence `event.detail` should be used.
- When using the events inside a component, not emitting them, `event.target` exists but it does not have the `value` field. We have to use `event.originalTarget` to get the `value`.