## Using the Saving / Loading System

I have attempted to make the saving / loading system as simple as possible.

Constantly changing the loading / saving functions to add new variable becomes a pain after doing it hundred of times. Therefore, I have made a system which does most of the work for you. The only things you have to add is the variable itself and the column in the MySQL database accounts table.

# Adding A New Variable (Into accountData)

Open up account_system.nut inside the server folder and scroll down until you see the `Account Data` config.

You will notice that there is a handler for `onPlayerConnect` and several variables being declared for a table.

To add a new variable into the table (so that you can reference it by accountData[playerid].yourVariable), create a new line at the bottom of the function and add:

`accountData[playerid].yourVariable <- 0;`

Obviously, you can change `yourVariable` to the name of the variable you would like to create.

That is all you have to do when adding a new variable into the accountData table.

However, if you would like the variable to save into the MySQL database, you must follow the steps below.

# Saving A New Variable

After completing the steps above to add a new variable into the accountData table, you will need to add a column into the `accounts` table in the MySQL database which you specified in the config for the account system.

You must name the new column in the database table to the SAME name as the variable.

For example: If you created a new variable called `yourVaribale`, the column in the table must also be named `yourVariable`.

You can set whatever type, default (etc) you want but the name MUST be the same otherwise it will not save!

Everything else is taken care you for; when a player disconnects, the script will look into the database accounts table, check to see if a column exists with the name of the variable it is trying to save, and update it if it does.

If it fails to find a column with the same name, it will print to the console with the relevant information - This isn't an error, you don't have to make a variable save. It is just so that you are aware that the column doesn't exist.

When the player comes back to login, the script will look into the database accounts table, check to see if there are any columns named the same as any variables declared in the `Account Data` config, and set it if there is.

See `loadAccount` and `saveAccount` in the server script for more information.
