# oddball-code-challenge-repo-1758238906167-sampson-full-stack

# Coding Challenge

## Problem Description
Bryce, this coding challenge is designed for a full stack position and is appropriate for a junior level developer. Your task will involve creating both front-end and back-end components to handle a simple user registration and login system.

## Requirements
1. Create a front-end web form for user registration.
2. Implement a back-end API to handle user registration and login.
3. Store user data in a simple in-memory data structure.
4. Validate user input on both the client and server sides.
5. Write unit tests for the API endpoints.

## Technical Specifications  
- The front-end should be built with HTML, CSS, and JavaScript.
- The back-end should be implemented in Python using Flask or Java using Spring Boot.
- The application should run locally without any need for external databases.
- You have 90 minutes to complete this challenge.

## Starter Files

### File 1: app.py
```python
from flask import Flask, request, jsonify

app = Flask(__name__)

users = []

@app.route('/register', methods=['POST'])
def register():
    data = request.get_json()
    username = data.get('username')
    password = data.get('password')
    
    if not username or not password:
        return jsonify({'error': 'Username and password are required'}), 400
    
    users.append({'username': username, 'password': password})
    return jsonify({'message': 'User registered successfully'}), 201

@app.route('/login', methods=['POST'])
def login():
    data = request.get_json()
    username = data.get('username')
    password = data.get('password')
    
    for user in users:
        if user['username'] == username and user['password'] == password:
            return jsonify({'message': 'Login successful'}), 200
    return jsonify({'error': 'Invalid credentials'}), 401

if __name__ == '__main__':
    app.run(debug=True)
```

### File 2: index.html  
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>User Registration</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>User Registration</h1>
    <form id="registrationForm">
        <input type="text" id="username" placeholder="Username" required>
        <input type="password" id="password" placeholder="Password" required>
        <button type="submit">Register</button>
    </form>
    <script src="script.js"></script>
</body>
</html>
```

### File 3: script.js
```javascript
document.getElementById('registrationForm').addEventListener('submit', function(event) {
    event.preventDefault();

    const username = document.getElementById('username').value;
    const password = document.getElementById('password').value;

    fetch('/register', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
        },
        body: JSON.stringify({ username, password }),
    })
    .then(response => {
        if (!response.ok) {
            throw new Error('Registration failed');
        }
        return response.json();
    })
    .then(data => {
        alert(data.message);
    })
    .catch((error) => {
        alert(error.message);
    });
});
```

## Sample Data (if applicable)
No specific sample data is required for this challenge as the application will handle user input directly.

## Evaluation Criteria
1. Functionality: Does the application meet all specified requirements?
2. Code Quality: Is the code well-structured and easy to read?
3. Error Handling: How well does the application handle edge cases and invalid input?
4. Testing: Are there unit tests implemented for the API?

## Submission Instructions
Please submit your completed files (app.py, index.html, script.js) as a ZIP file. Make sure to include any additional files or dependencies needed to run your application.