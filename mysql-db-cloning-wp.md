# steps to make copy of a mysql db

## goal: to copy the contents of the **wp_main_db** to the **wp_uat_db**

### step 0 : create the db and tables

so i have created a db where it has all the tables those similar to the tables in the wordpress database, and m trying to make the clone of it and while cloning the data the tables should be renamed from **wp_** to **wp_uat_**.

The tables in the wp_main_db are:

<img width="487" height="420" alt="Screenshot from 2025-07-11 10-50-11" src="https://github.com/user-attachments/assets/707ff071-2688-4d5c-87a2-713a85ab02ed" />

_notice the prefix of tables are wp_ _

### Step 1: export the DB using mysqldump

used mysqldump to make a .sql file of the db it also preserves the relations and data

<img width="806" height="86" alt="Screenshot from 2025-07-11 10-58-05" src="https://github.com/user-attachments/assets/6c1e7ab0-0a41-4e7a-9c91-ee6f1b7d44e5" />

_note: here we can use root as well in place of shivraj_


### step 2: make a new db wp_uat_db


<img width="822" height="463" alt="Screenshot from 2025-07-11 10-59-29" src="https://github.com/user-attachments/assets/fb519f05-c480-4b50-82ad-e7fe8261c1fd" />


### step 3: modify the table prefixes in the dump file

this can be done with sed.

<img width="822" height="95" alt="Screenshot from 2025-07-11 11-00-23" src="https://github.com/user-attachments/assets/31fde37b-3539-492b-87c2-4da0274e35d6" />

_The \b ensures it only matches whole-word prefixes like wp_ (not inside other words)._

### step 4: import the modified sql file into the uat db

<img width="822" height="95" alt="Screenshot from 2025-07-11 11-18-20" src="https://github.com/user-attachments/assets/6a9bc6c9-fef0-4b76-8904-eea33f6dec0c" />


### so we have the db now with all tables with wp_uat_

<img width="822" height="438" alt="Screenshot from 2025-07-11 11-19-57" src="https://github.com/user-attachments/assets/adc9f5c1-98d0-47db-b6c8-8980756c5769" />

_the prefixes are also changed to wp_uat_ _

