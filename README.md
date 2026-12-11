# Placement Portal

A PHP-based placement management system for students, companies, and administrators.

## Stack

- PHP
- MySQL-compatible relational database
- Bootstrap and JavaScript
- PHPMailer

## Infrastructure

- Student and company dashboards
- Server-rendered administration workflows
- Password-reset email flow using PHPMailer with Google SMTP
- Hosting-ready for a standard PHP/MySQL environment

SMTP credentials, sender identity, database credentials, and production reset URLs must be configured outside source control. Google App Passwords should be used instead of an account password.

## Setup

Configure the database connection and SMTP environment for the deployment, import the database schema, and serve the PHP application from a PHP-enabled host.