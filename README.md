# Active Directory Management

This is a hands-on lab demonstrating the creation of Users and Groups as well as resetting passwords.

# Watch me do the lab HERE

https://www.loom.com/share/8f05256c42274551b7fab286035793e6 

## Objective

The purpose of this project was to:

- Create new users
- Create new groups
- Reset passwords

## Tools

| Component              | Configuration                         |
|------------------------|---------------------------------------|
| Cloud Provider         | AWS                                   |
| Compute Service        | Amazon EC2                            |
| Operating System       | Windows Server Base 2025              |
| Directory Service      | Active Directory Domain Services      |


## Steps
### 1. Create Users
  - Open Active Directory Users and Computers.
  
    <img width="771" height="724" alt="Screenshot 2026-02-17 at 11 04 07 PM" src="https://github.com/user-attachments/assets/3181ae4c-2364-4fca-b7f6-eceb7a938b08" />

  - Drop down the test.local menu, right click on Users, click New, and select User.
  
    <img width="752" height="563" alt="Screenshot 2026-02-17 at 11 04 55 PM" src="https://github.com/user-attachments/assets/13e0cf9d-500e-40e7-b05b-7a448f998777" />

  - Create a new User: John Doe. Set a password and select never expires.
    
    <img width="435" height="378" alt="Screenshot 2026-02-17 at 11 05 13 PM" src="https://github.com/user-attachments/assets/166b8ee7-b8e6-49d1-b374-a4e78e583a3e" />
    <img width="432" height="377" alt="Screenshot 2026-02-17 at 11 06 22 PM" src="https://github.com/user-attachments/assets/77261ee1-633c-4563-97cc-9860f076112d" />

### 2. Create Security Groups
  - Drop down the test.local menu, right click on Users, and select Group.

    <img width="752" height="563" alt="Screenshot 2026-02-17 at 11 04 55 PM" src="https://github.com/user-attachments/assets/89bf1dcc-b05a-4740-a44d-b50109ce2738" />

  - Create a new group: testgroups.
    
    <img width="434" height="376" alt="Screenshot 2026-02-17 at 11 06 58 PM" src="https://github.com/user-attachments/assets/a9d3a209-1fe6-4097-aa46-87e250cf1fa7" />


### 3. Reset User Password
  - In the Users folder, select the user who's password is being changed, right click and select Reset Password.

    <img width="752" height="522" alt="Screenshot 2026-02-18 at 2 43 29 PM" src="https://github.com/user-attachments/assets/d6aa3421-acdc-44b3-a34d-cbba06b18ffb" />

  - Set a password and click OK.
    
    <img width="378" height="259" alt="Screenshot 2026-02-18 at 2 43 53 PM" src="https://github.com/user-attachments/assets/f642c27c-5cd4-4508-a6b1-c79991d7f1f7" />

## Outcome

Successfully created a new user, new group, and reset the password of the new user.
