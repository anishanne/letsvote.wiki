The system requires you to have a MySQL database. In [this file](https://github.com/anishanne/letsvote/blob/master/system/mysql_config.php), put your credentials in (for obvious reasons, you shouldn't be putting the root account in there.

TODO: table setup

You're going to need 7 tables in your mySQL database.
* candidates - Stores the list of nominations
* frontPageText - Stores the text to be displayed on the front page.
* log - Logs everything done by admins.
* users - Stores a list of admin usernames and hashed passwords.
* votes - Stores all the votes.
* vote_codes - Stores a list of valid voting codes
*voingActive - Stores if voting is active or not.
<br />
Here is how to organize them.<br />
* Candidates<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Number of Columns: 1<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 1:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: user<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 200<br />
```CREATE TABLE candidates (
    user varchar(200)
)```
<br />
* frontPageText <br />
   &nbsp;&nbsp;&nbsp;&nbsp;Number of Columns: 1<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 1:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: text<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 100<br />
<br />
* log   <br />
   &nbsp;&nbsp;&nbsp;&nbsp;Number of Columns: 2<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 1:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: user<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 100<br />
<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 2:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: action<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 500<br />
<br />
* users<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Number of Columns: 4<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 1:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: id<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: int<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 11<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A_I: Checked<br />
<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 2:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: username<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 50<br />
<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 3:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: password<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 255<br />
<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 4:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: created_at<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: datetime<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: None<br />
<br />
* votes<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Number of Columns: 4<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 1:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: vote_code<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 32<br />
<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 2:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: candidate_one<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 255<br />
<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 3:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: candidate_two<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 255<br />
<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 4:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: candidate_3<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 255<br />
<br />
* vote_codes 
   &nbsp;&nbsp;&nbsp;&nbsp;Number of Columns: 3<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 1:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: id<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: int<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 11<br />
<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 2:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: vote_code<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 32<br />

   &nbsp;&nbsp;&nbsp;&nbsp;Column 3:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: valid<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: int<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 11<br />
<br />
* votingActive<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Number of Columns: 1<br />
   &nbsp;&nbsp;&nbsp;&nbsp;Column 1:<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name: text<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: VARCHAR<br />
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Length/Values: 100<br />