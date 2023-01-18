use the browser inspector to retrieve the tag names


1) open the PostFlood.rb file and replace the 'user' and 'pass' parameters with those retrieved from the login.php form html tags

`login_param = URI.encode_www_form({'user'=>Username,'pass'=>Password})`

------------------------------------------------------------------------------------------------------------------------------------------

2)replace or add html tags: 'name' ,'comment', 'cat' with those retrieved from the input form to comment or write a post

`flood_param `= U`RI.encode_www_form({'name'=>'FLOOD','comment' =>'FROM RUBY','cat' =>'1'})```

------------------------------------------------------------------------------------------------------------------------------------------

3)  replace the sendmsg_confirmation.php page with the page retrieved from the 'action' html tag of the comment or post submission form

`http.post("/sendmsg_confirmation.php",flood_param, 'cookie'=>session_id) `

-------------------------------------------------------------------------------------------------------------------------------------------

4) register on the platform with a test account and insert the credentials in the command together with the number of comments to be flooded identified by <int>

start the script with the command:     

`## $ruby ​​PostFlood <host.com> <username> <password> <int>`


the script is being improved. Collaborations are welcome to extend its function.
thank you
