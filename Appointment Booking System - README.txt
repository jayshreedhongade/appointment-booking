# Appointment Booking System - README

## Project Overview

This project is a Doctor Appointment Booking System developed using Laravel.

The system supports:
- Doctor and Patient Authentication
- Doctor Schedule Management
- Appointment Booking
- Appointment Cancellation
- Appointment Rescheduling
- Queue Job Processing
- Notification Storage
- Email Notification System
- AJAX Form Submission
- Role Based Access

---

# Technologies Used

- PHP 8+
- Laravel 13
- MySQL
- Bootstrap
- jQuery AJAX
- Laravel Queue
- Database Queue Driver

---

# Installation Steps

## 1. Clone Repository

Download project ZIP and extract it.

---

## 2. Move to Project Directory

cd appointment-booking

---

## 3. Install Dependencies

composer install

---

## 4. Copy Environment File

cp .env.example .env

---

## 5. Generate Application Key

php artisan key:generate

---

## 6. Configure Database

Update database credentials inside `.env`
DB_DATABASE=appointment_booking
DB_USERNAME=
DB_PASSWORD=

---

## 7. Queue Configuration

Inside `.env`

QUEUE_CONNECTION=database

---

## 8. Run Migrations

php artisan migrate

---

## 9. Run Seeders

php artisan db:seed

This will generate dummy data for doctors and patients:
- Doctor Users
- Patient Users

---


## 12. Mail Configuration

Inside `.env`

MAIL_MAILER=log
This stores mail logs inside: storage/logs/laravel.log

---

## 13. Start Application

php artisan serve

---

## 14. Run Queue Worker

Open another terminal and run:
php artisan queue:work

---

# Authentication Roles

## Doctor

Doctors can:
- Login
- Create Schedule
- Manage Availability

---

## Patient

Patients can:
- Login
- Book Appointment
- Cancel Appointment
- Reschedule Appointment
- View Appointment History/List

---

# Queue Functionality

Queue jobs are used for:

- Appointment Notifications
- Email Sending

Notifications are processed asynchronously using Laravel Queue Worker.

---

# AJAX Functionality

The following forms use AJAX:
- Schedule Creation
- Appointment Booking
- Appointment Reschedule
- Appointment Cancellation

Validation errors are displayed dynamically without page refresh.

---

# Test Credentials

You can get test credentials from database users table directly and their passwords will be 'password' as we created dummy data for assignment.

---

# Notes

- Queue worker must remain running for notifications and emails.
- Mail logs can be checked inside: storage/logs/laravel.log
- Database queue is used instead of Redis for local testing environment.

---

# Thank You
