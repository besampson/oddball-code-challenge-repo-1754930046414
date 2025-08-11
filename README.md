# oddball-code-challenge-repo-1754930046414

# Coding Challenge

## Problem Description
As a Fullstack Engineer at Wilcore, you will be tasked with developing a dynamic form service that helps users submit information in a compliant and user-friendly manner. Your challenge is to build a simple application that allows users to fill out a form, validate their inputs, and submit the data to a mock API endpoint. The application should utilize React for the frontend and a mock server to simulate a backend API for data submission.

## Requirements
1. Implement a dynamic form using React that is built with reusable components.
2. The form should include the following fields:
   - Name (text input)
   - Email (email input)
   - Phone Number (text input)
   - Date of Birth (date input)
   - A dropdown for selecting a preferred communication method (Email, Phone, None)
   - A checkbox for accepting terms and conditions
3. Validate the inputs:
   - Name cannot be empty.
   - Email must be a valid email format.
   - Phone Number should be a valid US phone number format.
   - Date of Birth cannot be in the future.
   - The checkbox for terms and conditions must be checked before submission.
4. On successful submission, display a success message.
5. On validation failure, display appropriate error messages.
6. Implement basic styling using CSS.

## Technical Specifications
- Use React for building the frontend.
- Use `axios` or `fetch` to handle the API requests.
- Mock the API endpoint using a service like [jsonplaceholder](https://jsonplaceholder.typicode.com/) or [Mocky](https://www.mocky.io/).
- Ensure that the application is responsive and accessible, following basic WCAG guidelines.

## Evaluation Criteria
- Code Quality: Clean, readable, and maintainable code with appropriate comments.
- Functionality: The application meets all specified requirements and behaves as expected.
- User Experience: The form is user-friendly, with clear validation messages and success feedback.
- Accessibility: The form should be accessible and usable for all users, including those with disabilities.

## Submission Instructions
1. Fork this repository to your own GitHub account.
2. Implement the solution based on the specifications provided.
3. Commit your changes and push them to your forked repository.
4. Create a pull request to the original repository.
5. Include a README file with instructions on how to run the application and any additional notes on your implementation.

---

### Starter Code Files
Below are starter code files with intentional bugs to help you get started. Your task is to identify and fix these bugs while implementing the requirements.

**index.html**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dynamic Form</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div id="app"></div>
    <script src="index.js"></script>
</body>
</html>
```

**styles.css**
```css
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
}

form {
    background: #fff;
    padding: 20px;
    border-radius: 5px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

input, select {
    width: 100%;
    padding: 10px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 4px;
}

button {
    background: #28a745;
    color: #fff;
    border: none;
    padding: 10px 15px;
    cursor: pointer;
}
```

**index.js**
```javascript
import React, { useState } from 'react';
import ReactDOM from 'react-dom';
import axios from 'axios';

const App = () => {
    const [formData, setFormData] = useState({
        name: '',
        email: '',
        phone: '',
        dob: '',
        communicationMethod: 'Email',
        termsAccepted: false,
    });

    const [errors, setErrors] = useState({});
    const [success, setSuccess] = useState('');

    const handleChange = (e) => {
        const { name, value, type, checked } = e.target;
        setFormData({
            ...formData,
            [name]: type === 'checkbox' ? checked : value,
        });
    };

    const validate = () => {
        let tempErrors = {};
        if (!formData.name) tempErrors.name = "Name is required";
        if (!/\S+@\S+\.\S+/.test(formData.email)) tempErrors.email = "Email is invalid";
        if (!/^\d{10}$/.test(formData.phone)) tempErrors.phone = "Phone number must be 10 digits";
        if (new Date(formData.dob) > new Date()) tempErrors.dob = "Date of Birth cannot be in the future";
        if (!formData.termsAccepted) tempErrors.termsAccepted = "You must accept the terms";
        return tempErrors;
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        const validationErrors = validate();
        if (Object.keys(validationErrors).length > 0) {
            setErrors(validationErrors);
            return;
        }

        try {
            const response = await axios.post('https://jsonplaceholder.typicode.com/posts', formData);
            setSuccess('Form submitted successfully!');
            setFormData({
                name: '',
                email: '',
                phone: '',
                dob: '',
                communicationMethod: 'Email',
                termsAccepted: false,
            });
            setErrors({});
        } catch (error) {
            setErrors({ submit: "Failed to submit form" });
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            <h2>Dynamic Form</h2>
            {success && <p>{success}</p>}
            {errors.submit && <p style={{ color: 'red' }}>{errors.submit}</p>}
            <input type="text" name="name" value={formData.name} onChange={handleChange} placeholder="Name" />
            {errors.name && <p style={{ color: 'red' }}>{errors.name}</p>}
            <input type="email" name="email" value={formData.email} onChange={handleChange} placeholder="Email" />
            {errors.email && <p style={{ color: 'red' }}>{errors.email}</p>}
            <input type="text" name="phone" value={formData.phone} onChange={handleChange} placeholder="Phone Number" />
            {errors.phone && <p style={{ color: 'red' }}>{errors.phone}</p>}
            <input type="date" name="dob" value={formData.dob} onChange={handleChange} />
            {errors.dob && <p style={{ color: 'red' }}>{errors.dob}</p>}
            <select name="communicationMethod" value={formData.communicationMethod} onChange={handleChange}>
                <option value="Email">Email</option>
                <option value="Phone">Phone</option>
                <option value="None">None</option>
            </select>
            <label>
                <input type="checkbox" name="termsAccepted" checked={formData.termsAccepted} onChange={handleChange} />
                Accept Terms and Conditions
            </label>
            {errors.termsAccepted && <p style={{ color: 'red' }}>{errors.termsAccepted}</p>}
            <button type="submit">Submit</button>
        </form>
    );
};

ReactDOM.render(<App />, document.getElementById('app'));
```

### Good luck with your coding challenge!