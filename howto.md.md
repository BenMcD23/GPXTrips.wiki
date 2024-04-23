# Manager Operation Guide

## Introduction
This Wiki Page is designed to explain to Product Owners how to set-up and run their website.

## Table of Contents
1. [Set Up Your Website](#set-up-personal-website)
2. [Manager Login](#manager-login)
3. [Manager Dashboard](#manager-dashboard)
4. [User Management](#user-management)
5. [View Revenue & Estimates](#view-revenue-and-estimates)
6. [Edit Prices](#edit-prices)
7. [Conclusion](#conclusion)

## Setting Up Your Website
1. Head to our Docker Container (available from: ) and download the container to your local machine.
2. Once you have downloaded the container, extract the files and follow the instructions in the README file. Once you have followed all the steps and installed the **requirements.txt**, you may proceed to either 3) or 4) or both if you wish.
3. (Optional) Choose a Domain Name and Hosting Provider - for example **PythonAnywhere** is a free platform offering both services. Once you have created an account you can head to their website and follow the instruction to deploy the website (likely to the your-username@pythonanywhere.com address.)
4. From a Bash Terminal, navigate to the sub-directory that contains the **__init__.py** file and type `export FLASK_DEBUG=1` AND `flask run`.
5. Using your favorite browser navigate to **http:\\localhost:5000**.
6. Once presented with the **Login Page**, insert the following information to access the website (as a Manager): Username: , Password:

## Manager Login
Once you access your website (either though http:\\localhost:5000 or .pythonanywhere.com), you will be shown the login page as seen below. This page is where you will insert the login details you received from the Development Team. Should you have lost this information or need any help, do not esitate to contact any member of the team using the contact information available on the Main Wiki Page.
<img width="1141" alt="Manager-1" src="https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/4369f3a7-3024-4562-8c7a-8fc24ddb4c0b">

You will be directed to [Manager Dashboard](#manager-dashboard) after successful login.

## Manager Dashboard
As you reach this screen, you will be presented with 3 main options. These make up the **Product Owner (PO)** funcitonality of the website that will allow manaers to manage the service they provide successfully. 
[View and Manage Registered Users](#user-management), [View Revenue & Estimates](#view-revenue-and-estimates), [Amend Pricing Information](#edit-prices).

<img width="1147" alt="Manager-2" src="https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/7f49fe7b-88c1-490f-a363-71503f38f95a">


## User Management
From this page the PO can see all users that have registered an account with them. This list allows the manager to promote users to manager or to demote them to a basic user. It equally allows them to deactivate/activate accounts. If a user is not following the company's community guidelines and Terms & Conditions of service, then the manager has the option to deny them access to the platform. This action is easily reversed by just toggoling the relevant button.

<img width="1141" alt="Manager-3" src="https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/53fef364-ff71-4c30-88ac-ad48ed5611d1">

## View Revenue and Estimates
The aim of this page to provide the PO with information about the economic status of their business. The page consists of two graphs , **Past Revenue** and **Revenue Estimates**. To switch between the two graphs, the drop-down list on the top-left is to be used. The page is scrollable and the bottom of the page also consists of calculations. 

### Future Revenue
<img width="1147" alt="Manager-2 1" src="https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/d71ea861-0d7e-4586-a1dc-ef3ae807bd46">

### Past Revenue
<img width="1453" alt="Manager-2 2" src="https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/a4b65cb0-dc1f-41eb-9584-4289941270dc">

## Edit Prices
This page has been implemented as an extra feature (meaning it wasn't part of the **functional requirements** of the project). It allows the PO to edit prices about subscriptions. This allows the business to change their prices without needing to contact the Development Team. When the PO/manager changes the price of a particular subscription, the change takes effect instantly as this executes an UPDATE (SQL Statement) on the database and this is reflected on the front-end on the website immediately.
This extra feature allows the business to adversite promotions, such as temporary discount on subscriptions, which will in turn attract more customers.

<img width="1147" alt="Manger-4" src="https://github.com/uol-feps-soc-comp2913-2324s2-classroom/team-project-team-17/assets/124074058/fe8eb926-39be-4343-ac14-3f32aead41a8">



## Conclusion
By following this guide, Product Owners (PO) and managers can efficiently manage their websites, ensuring optimal performance, security, and user experience. If the PO/manager is experiencing any problems with any parts of the Manager View, they can directly contant the Development Team, by using the contact information available on the Main Wiki Page.
