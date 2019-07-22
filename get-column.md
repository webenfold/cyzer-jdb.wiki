## Explanations
This code is the explanation for updating column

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


# UPDATE COLUMN FORM

<label>Row Name</label>
<input type="text" placeholder="Column  Name" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>Column Name</label>
<input type="text" placeholder="Column  Name" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<label>Column Name</label>
<input type="text" placeholder="Column  Data" required="required"
data-validation-required-message="Please enter name of the DB you want to add."><br>
<button type="submit" class="btn btn-primary btn-xl">SUBMIT</button>

