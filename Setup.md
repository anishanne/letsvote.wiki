The system requires you to have a MySQL database. In [this file](https://github.com/anishanne/letsvote/blob/master/system/mysql_config.php), put your credentials in (for obvious reasons, you shouldn't be putting the root account in there.

You're going to need 7 tables in your mySQL database.
* candidates - Stores the list of nominations
* frontPageText - Stores the text to be displayed on the fron
* resultsPageText - Stores the text to be displayed on the front page.
* log - Logs everything done by admins.
* users - Stores a list of admin usernames and hashed passwords.
* votes - Stores all the votes.
* vote_codes - Stores a list of valid voting codes
* voingActive - Stores if voting is active or not.
<br />
Here is how to organize them.<br />

| Table Name | Number Of Columns| Name of Column 1 | Column 1 Type and Length | Name of Column 2 | Column 2 Type and Length | Name of Column 3 | Column 3 Type and Length | Name of Column 4 | Column 4 Type and Length | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| candidates | 1 | user | VARCHAR(200) | None | None | None | None | None | None |
| frontPageText | 1 | text | VARCHAR(100) | None | None | None | None | None | None |
| resultsPageText | 1 | text | VARCHAR(100) | None | None | None | None | None | None |
| log | 2 | user | VARCHAR(100) | action | VARCHAR(500) | None | None | None | None |
| users | 4 | id | int(11) A_I: Checked | username | VARCHAR(50) | password | VARCHAR(255) | created_at | datetime|
| votes | 4 | vote_code | VARCHAR(32) | candidate_one | VARCHAR(255) | candidate_two | VARCHAR(255) | candidate_three | VARCHAR(255) |
| vote_codes | 3 | id | int(11) A_I: Checked | vote_code | VARCHAR(32) | valid | int(11) | None | None |
| votingActive | 1 | text | VARCHAR(100) | None | None | None | None | None | None |


To set up the databases, login into your MYSQL databas and run the following codes in the SQL tab.<br />
<br />
* To create the candidates table<br />
```php
CREATE TABLE candidates (
    user VARCHAR(200) NOT NULL
);
```
* To create the frontPageText table<br />
```php
CREATE TABLE frontPageText (
    text VARCHAR(100) NOT NULL
);
```
* To create the resultsPageText table<br />
```php
CREATE TABLE resultsPageText (
    text VARCHAR(100) NOT NULL
);
```
* To create the log table<br />
```php
CREATE TABLE log (
    user VARCHAR(100) NOT NULL,
    action VARCHAR(500) NOT NULL
);
```
* To create the users table<br />
```php
CREATE TABLE users (
    id INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);
```
* To create the votes table<br />
```php
CREATE TABLE votes (
    vote_code VARCHAR(32) NOT NULL,
    candidate_one VARCHAR(255) NOT NULL,
    candidate_two VARCHAR(255) NOT NULL,
    candidate_three VARCHAR(255) NOT NULL
);
```
* To create the vote_codes table<br />
```php
CREATE TABLE vote_codes (
    id INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    vote_code VARCHAR(32) NOT NULL,
    valid int(11) NOT NULL
);
```
* To create the votingActive table<br />
```php
CREATE TABLE votingActive(
    text VARCHAR(100) NOT NULL
);
```