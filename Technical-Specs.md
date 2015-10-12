The User Management System must have the following features

1.  User Signup
2.  User Login
3.  Password Reset
4.  Username Recovery
5.  List of registered user for admin
6.  Allow admins to log in as other users (masquerading).
7.  Promoting users to admin

## Core Technologies
* [AngularJS - JavaScript MVC Framework](https://angularjs.org/)
* [NodeJS - Server-side JavaScript platform](https://nodejs.org/en/)
* [ExpressJS - NodeJS framework](http://expressjs.com/)
* [MySQL - Database](https://www.mysql.com/)
* [Bootstrap - CSS Framework](http://getbootstrap.com/)
* [NodeJS MySQL Driver](https://www.npmjs.com/package/mysql)

## Security Concerns
### Cross-site scripting
Form inputs must be made safe through sanitization. AngularJS provides a `$sanitize` service which strips all potentially dangerous elements from the string.

### Spam Prevention
To prevent spambots, we will place a hidden input field on the form. The hidden input should stay empty, because the user cannot see it and fill it out. If, however, it does get filled out, we'll know that a spambot is trying to sign up.

### Cross-site request forgery
To authenticate users, we'll be using JSON Web Tokens (JWTs). JWTs provide stateless authentication, so the user does not have a session that can be hijacked.