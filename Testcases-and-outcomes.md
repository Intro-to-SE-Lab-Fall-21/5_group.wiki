1. Login correct<br>
expected outcome: send user to current their dashboard<br> 
system outcome: HTML dashboard (/login) web page is loaded to localhost
2. Login incorrect<br>
expected outcome: reroute user to the login page<br>
system output: current login page is loaded again without input (email, password)<br> 
3. Successful login to dashboard<br> 
expected outcome: loop over contents in current inbox for display<br>
system output: CSS-integrated display for inbox contents<br>
4. Compose new email<br>
expected outcome: compose/edit text, subject, and recipient for current email can all be edited<br>
system output: three text boxes, one each for compose/edit, subject, and recipient (CSS enabled)<br>
5. Send current email:<br> 
expected outcome: successful sending to the recipient specified<br>
system outcome: display message for successfully sent email, load inbox