# Installing `validum`

Installing `validum` is just like installing any other library:

```bash
npm install validum

# or if you use yarn
yarn add validum
```

Once you have the library installed you can start playing with it!

# Creating validations

`validum` exposes a default object with one single method: `of`. Once you call this method with an input, it'll guess what validator matches the type of the input and expose different methods that you can chain to validate that input. So in the case of a string you can:

```ts
import validation from 'validum';

validation.of('test').alphanumeric();
```

But if instead of a string you provided a number you'd get different methods:

```ts
import validation from 'validum';

validation.of(1).greaterThan(10);
```

And even if you provide a complex object, you'll get a method called `property` that allows you to specify which property of the object you want to validate. This property will be used automatically on the chain from now on, so you can append as many as you want:

```ts
import validation from 'validum';

const user = {
    name: 'Test McTestFace',
    username: 'test',
    age: 17,
};

validation
    .of(user)
    .property('name')
        .alphanumeric()
        .maxLength(10);
```

# Chaining property validations

After your first call to `of` you'll get another set of useful methods that you can use to chain different validations and even applying conditions to those validations. For example, in the previous example we can use `andProperty` to change the property of the object that is being validated to another one:

```ts
validation
    .of(user)
    .property('name')
        .alphanumeric()
        .maxLength(10)
    .andProperty('age')
        .greaterThanOrEqual(18);
```

This validation will check that the property `name` is alphanumeric and has a length of at most 10 characters, but it'll also check that the `age` of the user is greater than 18.

# Getting the validation result

Once you've added all the validations that you need you can get back the result by calling `result`:

```ts
const result = validation
    .of(user)
    .property('name')
        .alphanumeric()
        .maxLength(10)
    .andProperty('age')
        .greaterThanOrEqual(18)
    .result();
```

Every result contains a method to get back the input, conveniently named `input`, the validation errors, again `errors`, to check if there were errors during the validation with `hasErrors` or a method called `fold` that receives two callbacks, one for when there are errors, passing them, and another for when the validation was successful, passing the input; and calls the right one.

The errors array contains an object with the following fields:

Field | Explanation
----- | -----------
property | The name of the property that is faulty
message | A default (or custom*) message explaining what went wrong
code | An error code* explaining the error. If no code was provided it defaults to `undefined`

\* We'll see how to specify these in a moment.

Results can be combined into one using the methods `combineWith` and `combineWithLeft`, they do the same thing: combine the error messages and return an input. The difference between the two can be seen here:

```ts
const result1 = validation.of(object1)...result()
const result2 = validation.of(object2)...result()

const combined = result1.combineWith(result2).input() // Returns `object2`
const combinedLeft = result1.combineWithLeft(result2).input() // Returns `object1`
```

# Specifying error messages and codes

Once you've added the first validation to the chain you can specify a message or a code for that one validation by using `withMessage` or `withCode`. This message or code **only applies to the previous validation** and not to the whole chain. For example:

```ts
validation
    .of(user)
    .property('name')
        .alphanumeric()
        .maxLength(10)
        .withCode('ERR-100')
    .andProperty('age')
        .greaterThanOrEqual(18)
        .withMessage('Only grownups here!')
```

This validation will return an error with the code `ERR-100` only if the length of the property `name` is more than 10. Likewise, if the property `age` is less than 18 it'll have a message of `Only grownups here!`.

In the case where no error code is specified the `code` field of the result will default to undefined. When a message is not provided a generic error message will be created by `validum`. In the previous example, if the property `name` was not alphanumeric it'll have an error message like `name must contain only alphanumeric characters`. When the validation consist of only a simple type like a `string` or a `number` that does not have any properties to validate this default message will be `The input...`.

# Validating conditionally

There are two methods that allows to specify when all the previous validations should be applied: `when` and `unless`. They take one callback that takes the input and returns a boolean. In the case of `when` all the previous validations will be applied only if this callback returns true. For example:

```ts
validation
    .of(user)
    .property('name')
    .alphanumeric()
    .maxLength(10)
    .when(user => user.age > 20)
```

The validations `alphanumeric` and `maxLength` will only be applied if the user is older than 20.

Likewise, `unless` only applies all the previous validations if the callback returns false. For example:

```ts
validation
    .of(user)
    .property('name')
    .alphanumeric()
    .maxLength(10)
    .withCode('ERR-100')
    .unless(user => user.age === 18)
```

The validations `alphanumeric` and `maxLength` will only be applied if the user is not 18.

# Validation operators

`validum` also offers the possibility to chain validations of different inputs using the `and` operator:

```ts
validation
    .of('test')
        .alphanumeric()
    .and(10)
        .lessThanOrEqual(5)
```

This will validate "test" to be alphanumeric and 10 to be less than or equal than 5. In this simple example it doesn't make much sense, but you can use it to validate different objects that are part of one big validation. For example, imagine you have a form in which the user is asked to input their name, age, email and also a street, house number and postal code. You may want to keep these objects separate but validate them when the form is submitted. In this case you could do this:

```ts
const result = validation
    .of(user)
    .property('name')
        .alphanumeric()
        .lengthBetween(3, 10)
    // ...rest of user validations
    .and(address)
    .property('street')
        .lengthBetween(5, 10)
    .andProperty('number')
        .positive()
    .andProperty('postalCode')
        .notEmpty()
    .result()
```

This result will contain both the errors produced during the validation of user and the ones produced in the address. However this can be incredibly long for big objects, so it's recommended to use result's `combineWith` and keep different validations for each object.