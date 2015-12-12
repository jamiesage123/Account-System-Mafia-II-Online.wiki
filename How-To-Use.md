## How To Use
I have attempted to make this system as simple and easy to use and integrate as possible.

Follow the simple steps below to initially set up the account system.

### Requirements
* MySQL database
* MySQL module installed

### Step 1
Copy all the files in this repository into your resource, merging the client and server folders.

(You shouldn't have to overwrite anything, if prompted to do so, press no!)

### Step 2

Navigate to server/account_system.nut and open this file.

### Step 3

Change your database details at the top of the file under the section 'Database Information'.

### Step 4

Import the follow SQL table into the database you wish to use.

[Click here to view SQL](http://pastebin.com/YeNd8mCL)

### Step 5

In your main server file, you must include the account_system.nut file at the very top of the script.

`dofile("resources/default/server/account_system.nut");`

### Step 6

You now have to add the client script for the account system into meta.xml (which is located inside your main resource directory). This is because the account system client side file isn't included into any other file therefore it has to be declared.

Add the following line into meta.xml

`<script type="client">account_system.nut</script>`

### Step 7

You should now have a working account system tied into your own resource :dancer: 

## This section is not finished yet - These are simple guidelines and not full installation instructions