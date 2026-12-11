# password-strength-checker
A simple Python tool that checks password strength and suggests improvements
# Features
- username rules: 3-20 characters only letters, numbers and "_", reserved names blocked 
- checks if the username is already taken by someone else or not 
- scores password strength in range of (0-4) and suggest improvements 
- stores account in a SQLite database with hashed passwords 
- uses parameterized SQL queries to prevent SQL injection  
