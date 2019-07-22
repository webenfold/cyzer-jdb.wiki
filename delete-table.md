## Explanations
This code is the explanation for deleting an existing table

## Code
<p>This code illustrates - how to add data into table row.</p>
 <pre><code>&lt;?php

// Requiring JDB Library
require_once &quot;JDB/JDB.php&quot;; 

// Setting up DB directory
$jdb = new CYZ_JDB(__DIR__.&quot;/db_directory/&quot;);

// Initialize DB
$jdb-&gt;db_init(&quot;db_name&quot;);

// Provide Table Name in order to Delete Table
$jdb-&gt;delete_table(&quot;db_name&quot;);</code></pre>


## DB Content
### Latest Records Fetched From DB
<table>
<tr>
    <td>employees-contact-details</td>
</tr>
</table>


# DELETE TABLE FORM
<label>Table Name</label>
<input type="text" placeholder="DB Name" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<button type="submit" class="btn btn-primary btn-xl">SUBMIT</button>

