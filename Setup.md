The system requires you to have a MySQL database. In [this file](https://github.com/anishanne/letsvote/blob/master/system/mysql_config.php), put your credentials in (for obvious reasons, you shouldn't be putting the root account in there.

TODO: table setup

You're going to need 7 tables in your mySQL database.
* candidates - Stores the list of nominations
* frontPageText - Stores the text to be displayed on the front page.
* log - Logs everything done by admins.
* users - Stores a list of admin usernames and hashed passwords.
* votes - Stores all the votes.
* vote_codes - Stores a list of valid voting codes
* voingActive - Stores if voting is active or not.
<br />
Here is how to organize them.<br />

| Table Name | Number Of Columns| Name of Column 1 | Column 1 Type | Column 1 Length | Name of Column 2 | Column 2 Type |Column 2 Length | Name of Column 3 | Column 3 Type | Column 3 Length | Name of Column 4 | Column 4 Type | Column 4 Length | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| candidates | 1 | user | VARCHAR | 200 | None | None | None | None | None | None | None | None | None |
| frontPageText | 1 | text | VARCHAR | 100 | None | None | None | None | None | None | None | None | None |
| log | 2 | user | VARCHAR | 100 | action | VARCHAR | 500 | None | None | None | None | None | None |
| users | 4 | id | int A_I: Checked | 11 | username | VARCHAR | 50 | password | VARCHAR | 255 | created_at | datetime  | None |
| votes | 4 | vote_code | VARCHAR | 32 | candidate_one | VARCHAR | 255 | candidate_two | VARCHAR | 255 | candidate_three | VARCHAR | 255|
| vote_codes | 3 | id | int A_I: Checked | 11 | vote_code | VARCHAR | 32 | valid | int| 11 | None | None | None |
| votingActive | 1 | text | VARCHAR | 100 | None | None | None | None | None | None | None | None | None |
