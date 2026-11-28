# Form validation

Now that we know how to create a form, now we should learn how to add some validations on a form.

Validations allow us to set specific constraints or rules that determine what data users can enter into an input. When a user enters data that breaks the rules, a message will appear, providing feedback on what was wrong with the entered data and how to fix it.

Validations are a vital ingredient in well-designed forms. They help protect our backend systems from receiving incorrect data, and they help make the experience of interacting with our form as dead-stupid-simple as possible for our users.

## Required validation

We will often want to ensure specific fields have been filled in before submitting the form, for example, the email and password in a login form.

To make a field required, we add the `required` attribute to it:

```html
<form action="#" method="get">
  <label for="user_email">
    *Email:
    <input type="email" id="user_email" name="user_email" required />
  </label>

  <label for="user_password">
    *Password:
    <input type="password" id="user_password" name="user_password" required />
  </label>

  <button type="submit">Login</button>
</form>
```

## Text Lenght Validation

Sometimes we will want users to enter a minimum or a maximum amount of text into a field. Real-world examples of using these validations would be the old 140 character limit that X (formerly known as Twitter) used to have in its status field or having minimum and maximum length constraints on a username field.

- `minlength`
- `maxlength`

```html
<form action="#" method="get">
  <textarea
    placeholder="What's happening?"
    minlength="5"
    maxlength="20"
  ></textarea>

  <button type="submit">Tweet</button>
</form>
```

## Number range validations

Just like we often need to control the length of text-based form controls, there will be many situations where we will want to control the range of values users can enter into number based form controls.

We can do this with the `min` and `max` attributes, which allows us to set the lower and upper bounds of the value entered into the form control. The `min` and `max` attributes only work with number-based form controls such as the number, dates and time inputs. You can view the complete list of supported elements on MDN’s documentation on the max attribute.

## Pattern Validations

To ensure we get the correct information from users, we will often want to ensure data matches a particular pattern. Real-world applications include checking if a password, credit card number or a zipcode is in the correct format.

To add a pattern validation, we give the form control a pattern attribute with a _regular expression (regex)_ as the value.

```html
<form action="#" method="get">
  <label for="zip_code">
    Postal / Zip Code:
    <input
      type="text"
      id="zip_code"
      name="zip_code"
      pattern="(\d{5}([\-]\d{4})?)"
      required
    />
  </label>

  <button type="submit">Submit</button>
</form>
```

It is recommended to use the `placeholder` attribute to the user how should it look like.

## Styling Validations

The `:user-valid` and `:user-invalid` pseudo-classes allow targeting form controls that have passed or failed validation, ensuring input fields remain neutral until user interaction.

## Reference

[TOP: Form Validation](https://www.theodinproject.com/lessons/node-path-intermediate-html-and-css-form-validation)  
[MND: max attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/max#syntax)
