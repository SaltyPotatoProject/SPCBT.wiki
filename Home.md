# SaltyPotato Corporate Budget Tracker(SPCBT)
![alt text](https://raw.githubusercontent.com/SaltyPotatoProject/SPCBT/main/images/adminLanding.png "landing")

## Introduction
The SPCBT is the most accessible and user-friendly app designed to help employees/employers track the budget and expenses of small/large enterprises. The app provides authentication features where the users can only log in using the credential provided by the admin/manager of the application. The login passwords are kept secured/encrypted in the database. Only admins would have the privilege to allocate a budget for users. The budget allocated to each user and their expenses are kept private, and no user other than the admin can track the details of other users. The manager can reduce/increase the budget for employees, and the employees' expenses are limited to the allocated budget.

## Contact Us
SPCBT is designed, implemented, and maintained by Ujjwal Gautam, Robert Cardinalli, Li Liang, and Nanami Kimoto



# User Guide

## SignIn Page:
The application lands at the login page and requires successful sign-in for users and admin.
![alt text](https://raw.githubusercontent.com/SaltyPotatoProject/SPCBT/main/images/signin.png "signin")
    
## Employee Homepage:
On successful login, the employee is redirected to the homepage. Employees can view their historical expenses and add new expenses to the database.
![alt text](https://raw.githubusercontent.com/SaltyPotatoProject/SPCBT/main/images/userLanding.png "landingUser")

## Admin Homepage
On successful login, the admin is redirected to the homepage. Users with the admin privilege can view the employees' historical expenses, add new expenses to the database, allocate budget, and register new employees.
![alt text](https://raw.githubusercontent.com/SaltyPotatoProject/SPCBT/main/images/adminLanding.png "landing")


## Register User
Users with admin privilege are authorized to register new users.
![alt text](https://raw.githubusercontent.com/SaltyPotatoProject/SPCBT/main/images/register.png "register")

## Allocate Budget
Users with admin privilege are authorized to allocate a budget for employees.
![alt text](https://raw.githubusercontent.com/SaltyPotatoProject/SPCBT/main/images/allocate.png "allocate")

## Security Notes/Disclaimer
SPCBT is designed for corporate use with elevated privileges granted to the admin. Employees' expenses are transparent only to the admin of the website. The application code and default access credentials are available publicly, making it vulnerable to security attacks.

The settings.json file contains default credentials and must not be made publicly visible. 

SPCBT is a WIP and in no way, shape, or form a wholly secured application ready for production. The developers of this application do not take any responsibility for its misuse.

## Copyright
&copy; 2022 SPCBT, No rights reserved  
 