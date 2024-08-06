## Create a web with following details

- user name (with first and last name )
- mail id (with mail verifying tool )
- password (max 26 character with 2 uppercase, 4 special character and 4 integers it also have a password show button )
- department (name of department with drop down menu which should have IT,AIDS, CS, DCFS and CSCY)
- date (with calendar were we can select date )
- file upload (only allow JPG, PNG and pdf ) with this as base structure 
- web page should have live animation background with multiple color in the page 
- each and every button should have a special effect like change color as soon as mouse touch the button

### HTML program

[the name should be save as 1.html]

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Enhanced Form</title>
    <link rel="stylesheet" href="2.css">
</head>
<body>

    <div class="background-animation"></div>
    
    <div class="container">
        <h1>Enhanced Form</h1>
        <form action="#" method="post" enctype="multipart/form-data">
            <div class="form-group">
                <label for="firstName">First Name:</label>
                <input type="text" id="firstName" name="firstName" required>
            </div>
            <div class="form-group">
                <label for="lastName">Last Name:</label>
                <input type="text" id="lastName" name="lastName" required>
            </div>
            <div class="form-group">
                <label for="email">Email ID:</label>
                <input type="email" id="email" name="email" required>
                <button type="button" id="verifyEmail">Verify Email</button>
                <div id="emailStatus"></div>
            </div>
            <div class="form-group">
                <label for="password">Password:</label>
                <input type="password" id="password" name="password" required>
                <button type="button" id="showPassword">Show</button>
                <div id="passwordError"></div>
            </div>
            <div class="form-group">
                <label for="department">Department:</label>
                <select id="department" name="department">
                    <option value="select">  </option>
                    <option value="IT">IT</option>
                    <option value="AIDS">AIDS</option>
                    <option value="CS">CS</option>
                    <option value="DCFS">DCFS</option>
                    <option value="CSCY">CSCY</option>
                </select>
            </div>
            <div class="form-group">
                <label for="date">Date:</label>
                <input type="date" id="date" name="date" required>
            </div>
            <div class="form-group">
                <label for="file">File Upload:</label>
                <input type="file" id="file" name="file" accept=".jpg, .jpeg, .png, .pdf" required>
            </div>
            <div class="form-group">
                <button type="submit">Submit</button>
            </div>
        </form>
    </div>

    <script src="3.js"></script>
</body>
</html>

### List of tags used in HTML script 

- <html lang="en">: The root element of an HTML document. The lang attribute specifies the language of the document.
- <head>: Contains meta-information about the HTML document, such as its title and linked resources.
- <meta charset="UTF-8">: Specifies the character encoding for the HTML document.
- <meta name="viewport" content="width=device-width, initial-scale=1.0">: Ensures the web page is responsive by setting the viewport width to the device width.
- <title>: Sets the title of the HTML document, displayed in the browser tab.
- <link rel="stylesheet" href="2.css">: Links an external CSS file (2.css) for styling the HTML document.
- <body>: Contains the content of the HTML document that is visible to the user.
- <div class="background-animation"></div>: A div element used to create a container for the animated background.
- <div class="container">: A div element that serves as a container for the form elements.
- <h1>: Defines a top-level heading for the document or section (e.g., "Enhanced Form").
- <form action="#" method="post" enctype="multipart/form-data">: Creates a form element that collects user input and specifies how the form data should be submitted.
- <div class="form-group">: A div element used to group related form elements together.
- <label for="firstName">First Name:</label>: A label for the "firstName" input field.
- <input type="text" id="firstName" name="firstName" required>: An input field for the user's first name, which is required.
- <label for="lastName">Last Name:</label>: A label for the "lastName" input field.
- <input type="text" id="lastName" name="lastName" required>: An input field for the user's last name, which is required.
- <label for="email">Email ID:</label>: A label for the "email" input field.
- <input type="email" id="email" name="email" required>: An input field for the user's email address, which is required and should be a valid email format.
- <button type="button" id="verifyEmail">Verify Email</button>: A button to trigger email verification.
- <div id="emailStatus"></div>: A div element to display the status of the email verification.
- <label for="password">Password:</label>: A label for the "password" input field.
- <input type="password" id="password" name="password" required>: An input field for the user's password, which is required.
- <button type="button" id="showPassword">Show</button>: A button to toggle the visibility of the password.
- <div id="passwordError"></div>: A div element to display error messages related to password validation.
- <label for="department">Department:</label>: A label for the "department" dropdown menu.
- <select id="department" name="department">: A dropdown menu for selecting the user's department.
- <option value="select"> </option>: An empty option to prompt the user to select an option.
- <option value="IT">IT</option>: An option for the "IT" department.
- <option value="AIDS">AIDS</option>: An option for the "AIDS" department.
- <option value="CS">CS</option>: An option for the "CS" department.
- <option value="DCFS">DCFS</option>: An option for the "DCFS" department.
- <option value="CSCY">CSCY</option>: An option for the "CSCY" department.
- <label for="date">Date:</label>: A label for the "date" input field.
- <input type="date" id="date" name="date" required>: An input field for selecting a date, which is required.
- <label for="file">File Upload:</label>: A label for the "file" input field.
- <input type="file" id="file" name="file" accept=".jpg, .jpeg, .png, .pdf" required>: An input field for uploading files, only accepting JPG, PNG, and PDF formats, which is required.
- <button type="submit">Submit</button>: A button to submit the form.
- <script src="3.js"></script>: Links an external JavaScript file (3.js) for adding interactivity to the form.

### CSS program

[this file should be saved as 2.CSS]

body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    overflow: hidden;
    height: 100vh;
    color: #fff;
}

.background-animation {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(45deg, #ff6b6b, #f7d794, #ff8c8c, #f7f1e3);
    background-size: 400% 400%;
    animation: gradientAnimation 10s ease infinite;
    z-index: -1;
}

@keyframes gradientAnimation {
    0% { background-position: 0% 0%; }
    50% { background-position: 100% 100%; }
    100% { background-position: 0% 0%; }
}

.container {
    position: relative;
    max-width: 600px;
    margin: 50px auto;
    padding: 20px;
    background-color: rgba(0, 0, 0, 0.7);
    border-radius: 10px;
    box-shadow: 0 0 15px rgba(0, 0, 0, 0.3);
}

h1 {
    text-align: center;
    margin-bottom: 20px;
}

.form-group {
    margin-bottom: 15px;
}

.form-group label {
    display: block;
    margin-bottom: 5px;
}

.form-group input,
.form-group select {
    width: 100%;
    padding: 10px;
    box-sizing: border-box;
    border: 1px solid #ddd;
    border-radius: 5px;
    background-color: #fff;
    color: #333;
}

.form-group button {
    width: 100%;
    padding: 10px;
    background-color: #007BFF;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    margin-top: 5px;
}

.form-group button:hover {
    background-color: #0056b3;
}

#emailStatus, #passwordError {
    margin-top: 5px;
    color: #ffdddd;
}

#passwordError {
    color: #ffcccc;
}


### List of all the function used in CSS


1. **`body`**: Defines the styles for the entire document body.
   - `font-family: Arial, sans-serif;`: Sets the font family to Arial with a fallback to sans-serif.
   - `margin: 0;`: Removes default margin around the body.
   - `padding: 0;`: Removes default padding around the body.
   - `overflow: hidden;`: Hides any overflowing content.
   - `height: 100vh;`: Sets the height to 100% of the viewport height.
   - `color: #fff;`: Sets the text color to white.

2. **`.background-animation`**: Styles the animated background.
   - `position: absolute;`: Positions the element absolutely.
   - `top: 0;`: Positions the element at the top of the page.
   - `left: 0;`: Positions the element at the left of the page.
   - `width: 100%;`: Sets the width to 100% of the parent element.
   - `height: 100%;`: Sets the height to 100% of the parent element.
   - `background: linear-gradient(45deg, #ff6b6b, #f7d794, #ff8c8c, #f7f1e3);`: Creates a gradient background with specified colors.
   - `background-size: 400% 400%;`: Sets the background size to 400% of its container, creating a zoom effect.
   - `animation: gradientAnimation 10s ease infinite;`: Applies the `gradientAnimation` animation for 10 seconds in an infinite loop.
   - `z-index: -1;`: Places the background behind other elements.

3. **`@keyframes gradientAnimation`**: Defines the keyframe animation for the background gradient.
   - `0% { background-position: 0% 0%; }`: Sets the initial background position.
   - `50% { background-position: 100% 100%; }`: Sets the midpoint background position.
   - `100% { background-position: 0% 0%; }`: Resets the background position at the end of the animation.

4. **`.container`**: Styles the container for the form.
   - `position: relative;`: Positions the element relative to its normal position.
   - `max-width: 600px;`: Sets the maximum width of the container.
   - `margin: 50px auto;`: Centers the container with 50px margin on top and bottom.
   - `padding: 20px;`: Adds 20px padding inside the container.
   - `background-color: rgba(0, 0, 0, 0.7);`: Sets a semi-transparent black background color.
   - `border-radius: 10px;`: Rounds the corners of the container.
   - `box-shadow: 0 0 15px rgba(0, 0, 0, 0.3);`: Adds a shadow around the container.

5. **`h1`**: Styles the heading.
   - `text-align: center;`: Centers the heading text.
   - `margin-bottom: 20px;`: Adds 20px margin below the heading.

6. **`.form-group`**: Styles the form group containers.
   - `margin-bottom: 15px;`: Adds 15px margin below each form group.

7. **`.form-group label`**: Styles the labels inside form groups.
   - `display: block;`: Makes the label a block-level element.
   - `margin-bottom: 5px;`: Adds 5px margin below the label.

8. **`.form-group input, .form-group select`**: Styles the input fields and select dropdowns.
   - `width: 100%;`: Sets the width to 100% of the parent element.
   - `padding: 10px;`: Adds 10px padding inside the element.
   - `box-sizing: border-box;`: Includes padding and border in the element's total width and height.
   - `border: 1px solid #ddd;`: Sets a light gray border.
   - `border-radius: 5px;`: Rounds the corners of the element.
   - `background-color: #fff;`: Sets the background color to white.
   - `color: #333;`: Sets the text color to dark gray.

9. **`.form-group button`**: Styles the buttons inside form groups.
   - `width: 100%;`: Sets the width to 100% of the parent element.
   - `padding: 10px;`: Adds 10px padding inside the button.
   - `background-color: #007BFF;`: Sets the background color to blue.
   - `color: white;`: Sets the text color to white.
   - `border: none;`: Removes the default border.
   - `border-radius: 5px;`: Rounds the corners of the button.
   - `cursor: pointer;`: Changes the cursor to a pointer on hover.
   - `margin-top: 5px;`: Adds 5px margin above the button.

10. **`.form-group button:hover`**: Styles the button on hover.
    - `background-color: #0056b3;`: Changes the background color to a darker blue on hover.

11. **`#emailStatus, #passwordError`**: Styles the status and error messages.
    - `margin-top: 5px;`: Adds 5px margin above the message.
    - `color: #ffdddd;`: Sets the text color to a light red for `#emailStatus`.
    - `color: #ffcccc;`: Sets the text color to a darker red for `#passwordError`.

### JavaScript program

[the file should be saved as 3.js]
 
document.addEventListener('DOMContentLoaded', () => {
    const verifyEmailButton = document.getElementById('verifyEmail');
    const emailInput = document.getElementById('email');
    const emailStatus = document.getElementById('emailStatus');
    
    verifyEmailButton.addEventListener('click', () => {
        const email = emailInput.value;
        if (email.includes('@')) {
            emailStatus.textContent = 'Email is valid.';
            emailStatus.style.color = 'green';
        } else {
            emailStatus.textContent = 'Email is invalid.';
            emailStatus.style.color = 'red';
        }
    });

    const passwordInput = document.getElementById('password');
    const showPasswordButton = document.getElementById('showPassword');
    const passwordError = document.getElementById('passwordError');
    
    showPasswordButton.addEventListener('click', () => {
        if (passwordInput.type === 'password') {
            passwordInput.type = 'text';
            showPasswordButton.textContent = 'Hide';
        } else {
            passwordInput.type = 'password';
            showPasswordButton.textContent = 'Show';
        }
    });

    passwordInput.addEventListener('input', () => {
        const password = passwordInput.value;
        const upperCaseCount = (password.match(/[A-Z]/g) || []).length;
        const specialCharCount = (password.match(/[!@#$%^&*(),.?":{}|<>]/g) || []).length;
        const digitCount = (password.match(/\d/g) || []).length;

        if (upperCaseCount < 2 || specialCharCount < 4 || digitCount < 4) {
            passwordError.textContent = 'Password must have at least 2 uppercase letters, 4 special characters, and 4 digits.';
        } else {
            passwordError.textContent = '';
        }
    });
});

### list of all function used in JavaScript

1. **`document.addEventListener('DOMContentLoaded', () => { ... })`**: 
   - Adds an event listener to the document that triggers when the DOM is fully loaded and parsed. This ensures that the script runs only after the HTML is ready.

2. **`verifyEmailButton.addEventListener('click', () => { ... })`**: 
   - Adds a click event listener to the `verifyEmail` button. When clicked, it checks if the email input contains an '@' character to validate the email format.

3. **`const email = emailInput.value;`**: 
   - Retrieves the current value of the email input field.

4. **`if (email.includes('@')) { ... } else { ... }`**: 
   - Checks if the email input contains an '@' character and updates the email status message and color accordingly.

5. **`showPasswordButton.addEventListener('click', () => { ... })`**: 
   - Adds a click event listener to the `showPassword` button. When clicked, it toggles the password field between 'password' and 'text' types to show or hide the password.

6. **`if (passwordInput.type === 'password') { ... } else { ... }`**: 
   - Toggles the password input field type between 'password' and 'text' and updates the button text to 'Show' or 'Hide' accordingly.

7. **`passwordInput.addEventListener('input', () => { ... })`**: 
   - Adds an input event listener to the password input field. When the user types, it checks the password against the required criteria.

8. **`const password = passwordInput.value;`**: 
   - Retrieves the current value of the password input field.

9. **`const upperCaseCount = (password.match(/[A-Z]/g) || []).length;`**: 
   - Counts the number of uppercase letters in the password.

10. **`const specialCharCount = (password.match(/[!@#$%^&*(),.?":{}|<>]/g) || []).length;`**: 
    - Counts the number of special characters in the password.

11. **`const digitCount = (password.match(/\d/g) || []).length;`**: 
    - Counts the number of digits in the password.

12. **`if (upperCaseCount < 2 || specialCharCount < 4 || digitCount < 4) { ... } else { ... }`**: 
    - Checks if the password meets the criteria of having at least 2 uppercase letters, 4 special characters, and 4 digits. If not, it displays an error message; otherwise, it clears the error message.

### Final output 

![OUTPUT](https://github.com/user-attachments/assets/77dfd38a-973b-46b9-9869-d1b2ab32cc76)

![3](https://github.com/user-attachments/assets/945fc8ae-65ae-4169-87c0-32c74d1b7185)

![OUTPUT2](https://github.com/user-attachments/assets/b6a0d384-9ab1-4185-95a2-da0226e1d267)
 