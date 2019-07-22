## Explanations
This code is the explanation for adding a row

## Code
<p>This code illustrates - how to add data into table row.</p>
 <pre><code>&lt;?php

// Requiring JDB Library
require_once &quot;JDB/JDB.php&quot;; 

// Setting up DB directory
$jdb = new CYZ_JDB(__DIR__.&quot;/db_directory/&quot;);

// Initialize DB
$jdb-&gt;db_init(&quot;db_name&quot;);

// Table Name
$table_name = &quot;table_name&quot;;

// Create Table
$jdb-&gt;add_table($table_name);

// Row Data
$row_data = array(&quot;key&quot; =&gt; &quot;value&quot;);

// Add row to table
$jdb-&gt;add_row($table_name, $row_data); ?&gt;</code></pre>


## DB Content
### Latest Records Fetched From DB
No data in DB


# JDB ADD ROW FORM

<label>Name</label>
<input type="text" placeholder="Name" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>Email Address</label>
<input type="text" placeholder="Email Address" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>Phone Number</label>
<input type="text" placeholder="Phone Number" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>Address</label>
<input type="text" placeholder="Address" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>City</label>
<input type="text" placeholder="City" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>State</label>
<input type="text" placeholder="State" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>Zip</label>
<input type="text" placeholder="Zip" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>Country</label>
<input type="text" placeholder="Country" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<button type="submit" class="btn btn-primary btn-xl">SUBMIT</button>

