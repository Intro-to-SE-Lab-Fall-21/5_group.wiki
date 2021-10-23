1. Login correct<br>
input: match between email and password<br>
expected outcome: send user to current their dashboard<br> 
system outcome: HTML dashboard (/login) web page is loaded to localhost
2. Login incorrect<br>
input: mismatch between email and password, or either email or password not found<br>
expected outcome: reroute user to the login page<br>
system output: current login page is loaded again without input (email, password)<br> 
3. Successful login to dashboard<br> 
input: email, password combination within internal database, linked to Google <br>
expected outcome: loop over contents in current inbox for display<br>
system output: CSS-integrated display for inbox contents<br>
4. Compose new email<br>
input: HTML types (mapped to Flask object) for input to email text, subject and valid recipient email<br>
expected outcome: compose/edit text, subject, and recipient for current email can all be edited<br>
system output: three text boxes, one each for compose/edit, subject, and recipient (CSS enabled)<br>
5. Send current email:<br> 
input: filled information boxes, and mapping between Flask and HTML for send button click to object attributes<br>
expected outcome: successful sending to the recipient specified<br>
system outcome: display message for successfully sent email, load inbox