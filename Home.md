# Welcome to the Account System for Mafia II Online!
In this section, I will detail how to install and use my Account System for Mafia II Online.

## How To Use
I have attempted to make this system as simple and easy to integrate as possible.

### Step 1
Copy all the files in this repository into your resource, merging the client and server folders.

(You shouldn't have to overwrite anything, if prompted to do so, press no!)

### Step 2

Navigate to server/account_system.nut and open this file

### Step 3

Change your database details at the top of the file under the section 'Database Information'.

### Step 4

Import the follow SQL table into the database you wish to use.

[Click here to view SQL](http://pastebin.com/ZgRMjrTj)

### Step 5

In your main server file, you must include the account_system.nut file at the very top of the script.

`dofile("resources/default/server/account_system.nut");`

## TO BE COMPLETED