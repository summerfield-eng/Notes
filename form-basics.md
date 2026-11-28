# Form Basics

One of the most critical parts of a website. A gateway to the backend. A user provides a data and you do stuff with it

The purpose of this lesson to learn how to properly create forms with specific inputs like "email", "password" etc.

## `<form>` element

The form element takes two attributes:

1. `action` - it takes a _URL_ value that tells the form where it should send its data.
2. `method` - this tells the broswer which HTTP request method it should use to submit the form.

- `method="get"` - if we want to retrieve something
- `method="post"` - if we want to change something on the server

  ```html
  <form action="example.com/path" method="post"></form>
  ```

## `<form>` related elements

- `<input>` element - most versatile as this has many **types**. We can use this if we want to get the email, password, date and time, etc, using a specific type of input.

- Example of types:
  - `type="email"`
  - `type="password"`
  - `type="text"`
  - `type="number"`

  ```html
  <form action="example.com/path" method="post">
    <input type="text" />
  </form>
  ```

- `<label>` element - we can tell the user what type of information should they provide by using this label element.
  - Labels accept a **for** attribute, which associates it with a particular input. The input we want to associate with a label needs an **id** attribute with the same value as the label’s **for** attribute.

  ```html
  <form action="example.com/path" method="post">
    <label for="first_name">First Name:</label>
    <input type="text" id="first_name" />
  </form>
  ```

- `name` attribute - We need to use labels so that users understand what the data entered into an input field will represent. Just like that, we also need to let the backend, where we send our data, know what each piece of data represents.

- We do this by adding a **name** attribute to our inputs:
  ```html
  <label for="first_name">First Name:</label>
  <input type="text" id="first_name" name="first_name" />
  ```
- The **name** attribute serves as a reference to the data inputted into a form control after submitting it. You can think of it as a variable name for the input. Form input should always have a name attribute; otherwise, it will be ignored when the form is submitted.

- `placeholder` - To guide users on what to enter in form elements, we can include placeholder text in input fields.
  - This is done by adding a `placeholder` attribute to an input. The value will be the placeholder text we want to display in the input:

  ```html
  <label for="first_name">First Name:</label>
  <input type="text" id="first_name" placeholder="Bob..." />
  ```

- `<textarea>` - provides an input box that can accept text that spans multiple lines like user comments and reviews. It can also be resized by clicking and dragging the bottom right corner to make it bigger or smaller.
  ```html
  <textarea rows="20" cols="60"></textarea>
  ```
- `<selection>` element - this allows us to create dropdowns. To create a select dropdown, we use the `<select>` element. Any options we want to display within the select element are defined using `<option>` elements:

  ```html
  <select name="Car">
    <option value="mercedes">Mercedes</option>
    <option value="tesla">Tesla</option>
    <option value="volvo">Volvo</option>
    <option value="bmw">BMW</option>
    <option value="mini">Mini</option>
    <option value="ford">Ford</option>
  </select>
  ```

  - All the option elements should have a `value` attribute (otherwise the text content inside is used). This value will be sent to the server when the form is submitted.
  - We can set one of the options to be the default selected element when the browser first renders the form by giving one of the options the `selected` attribute:

  ```html
  <select name="Car">
    <option value="mercedes">Mercedes</option>
    <option value="tesla">Tesla</option>
    <option value="volvo" selected>Volvo</option>
    <option value="bmw">BMW</option>
    <option value="mini">Mini</option>
    <option value="ford">Ford</option>
  </select>
  ```

- `<optgroup>` - We may also split the list of options into groups using the `<optgroup>` element. The optgroup element takes a `label` attribute which the browser uses as the label for each group:

  ```html
  <select name="fashion">
    <optgroup label="Clothing">
      <option value="t_shirt">T-Shirts</option>
      <option value="sweater">Sweaters</option>
      <option value="coats">Coats</option>
    </optgroup>
    <optgroup label="Foot Wear">
      <option value="sneakers">Sneakers</option>
      <option value="boots">Boots</option>
      <option value="sandals">Sandals</option>
    </optgroup>
  </select>
  ```

- `radio` buttons - Radio buttons allow us to create multiple options that the user can choose one of. To create radio buttons, we use the ever adaptable input element again with a type attribute of “radio”:
  - When we select one of the radio buttons and then select another, it will deselect the first one. Radio buttons know to do this because they have the same `name` attribute. This is how the browser knows these elements are part of the same group of options.
  - We can set the default selected radio button by adding the `checked` attribute to it

    ```html
    <h1>Ticket Type</h1>
    <div>
      <input type="radio" id="child" name="ticket_type" value="child" />
      <label for="child">Child</label>
    </div>

    <div>
      <input type="radio" id="adult" name="ticket_type" value="adult" checked />
      <label for="adult">Adult</label>
    </div>

    <div>
      <input type="radio" id="senior" name="ticket_type" value="senior" />
      <label for="senior">Senior</label>
    </div>
    ```

- `checkboxes` Checkboxes are similar to radio buttons in that they allow users to choose from a set of predefined options. But unlike radio buttons, they allow multiple options to be selected at once.
  - To create a checkbox, we use the input element with a type attribute of “checkbox”:
  - We can set checkboxes to be checked by default on page load by giving them a checked attribute:

    ```html
    <div>
      <input type="checkbox" id="newsletter" name="news_letter" checked />
      <label for="newsletter">Send me the news letter</label>
    </div>
    ```

- `buttons`- The button element creates clickable buttons that the user can interact with to submit forms and trigger other actions.
  - To create a button, we use the `<button>` element. The content or text we want to have displayed inside the button will go within the opening and closing tags:

    ```html
    <button>Click Me</button>
    ```

  - The button element also accepts a type attribute that tells the browser which kind of button it is dealing with. There are three types of buttons available to us.
    1. `type="submit"` - submits the form.
       ```html
       <button type="submit">Submit</button>
       ```
    2. `type="reset"` - clears all the date the user has entered and sets all the inputs in the form back to what they were initially
       ```html
       <button type="reset">Reset</button>
       ```
    3. `type="button"` - generic button that can be use for anything.
       ```html
       <button type="button">Click to Toggle</button>
       ```
  - **NOTE:** It is important to remember that a button within a form with the type value of submit (which happens to be the default value) will always try to make a new request and submit data back to the server. Hence, for buttons that are used within a form for different purposes other than submitting the data, the type attribute should always be specified to avoid unwanted effects of submitting a form.

## Organizing form element

We can organize the elements of a form visually by using the `<fieldset>` element

The fieldset element is a container element that allows us to group related form inputs into one logical unit.

```html
<fieldset>
  <label for="first_name">First Name</label>
  <input type="text" id="first_name" name="first_name" />

  <label for="last_name">Last Name</label>
  <input type="text" id="last_name" name="last_name" />
</fieldset>
```

### Legend

The legend element is used to give field sets a heading or caption so the user can see what a grouping of inputs is for.

To create a legend, we use the `<legend>` element with the text we want to display within its opening and closing tags. A legend should always come right after an opening fieldset tag:

```html
<fieldset>
  <legend>Contact Details</legend>

  <label for="name">Name:</label>
  <input type="text" id="name" name="name" />

  <label for="phone_number">Phone Number:</label>
  <input type="tel" id="phone_number" name="phone_number" />

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" />
</fieldset>

<fieldset>
  <legend>Delivery Details</legend>

  <label for="street_address">Street Address:</label>
  <input type="text" id="street_address" name="street_address" />

  <label for="city">City:</label>
  <input type="text" id="city" name="city" />

  <label for="zip_code">Zip Code:</label>
  <input type="text" id="zip_code" name="zip_code" />
</fieldset>
```

![legend](./img/legend-image.png)

## Reference

[TOP Form Basics](https://www.theodinproject.com/lessons/node-path-intermediate-html-and-css-form-basics)  
[HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)  
[MDN Web forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms#introductory_tutorials)  
[MDN Styling Webforms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Styling_web_forms)
