The User Management System must have the following features

1.  User Signup
2.  User Login
3.  Password Reset
4.  Username Recovery
5.  List of registered user for admin
6.  Allow admins to log in as other users (masquerading).
7.  Promoting users to admin

## Core Technologies
* AngularJS - JavaScript MVC Framework
* NodeJS - Server-side JavaScript platform
* ExpressJS - NodeJS framework
* MySQL - Database
* Bootstrap - CSS Framework
* [NodeJS MySQL Driver](https://www.npmjs.com/package/mysql)

## Security Concerns
### Cross-site scripting
Form inputs must be made safe through sanitization. AngularJS provides a `$sanitize` service which strips all potentially dangerous elements from the string.

### Spam Prevention
To prevent spambots, we will place a hidden input field on the form. The hidden input should stay empty, because the user cannot see it and fill it out. If, however, it does get filled out, we'll know that a spambot is trying to sign up.

### SQL Injection