## Explanations
This code is the explanation for deleting the existing database

## Code
<p>This code illustrates - how to add data into table row.</p>
<pre><code>&lt;?php

// Requiring JDB Library
require_once &quot;JDB/JDB.php&quot;; 

// Setting up DB directory
$jdb = new CYZ_JDB(__DIR__.&quot;/db_directory/&quot;);

// Provide DB name in order to delete DB
$jdb-&gt;delete_db(&quot;db_name&quot;);</code></pre>

## DB Content
### Latest Records Fetched From DB
<table>
<tr>
    <td>employees-db</td>
</tr>
</table>

# DELETE DB FORM
<label>DB Name</label>
<input type="text" placeholder="DB Name" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<button type="submit" class="btn btn-primary btn-xl">SUBMIT</button>
