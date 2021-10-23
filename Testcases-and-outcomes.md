# Login correct<br>
Input: match between email and password<br>
Expected outcome: send user to current their dashboard<br> 
System outcome: HTML dashboard (/login) web page is loaded to localhost

# Login incorrect<br>
Input: mismatch between email and password, or either email or password not found<br>
Expected outcome: reroute user to the login page<br>
System output: current login page is loaded again without input (email, password)<br> 

# Successful login to dashboard<br> 
Input: email, password combination within internal database, linked to Google <br>
Expected outcome: loop over contents in current inbox for display<br>
System output: CSS-integrated display for inbox contents<br>

# Compose new email<br>
Input: HTML types (mapped to Flask object) for input to email text, subject and valid recipient email<br>
Expected outcome: compose/edit text, subject, and recipient for current email can all be edited<br>
System output: three text boxes, one each for compose/edit, subject, and recipient (CSS enabled)<br>

# Send current email:<br> 
Input: filled information boxes, and mapping between Flask and HTML for send button click to object attributes<br>
Expected outcome: successful sending to the recipient specified<br>
System outcome: display message for successfully sent email, load inbox