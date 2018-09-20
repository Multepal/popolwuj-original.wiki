1. Open connection to MySQL database for site in question. Get the command from the Connection Info button in the Pantheon Admin page.
1. Go to local root directory for Drupal site.
2. Run the command `./scripts/password-hash.sh newpassword`.
3. Copy generated hash and insert into the query in the MySQL prompt: 
`UPDATE users SET pass='generatedhash' WHERE uid = 1'; flush privileges;`
4. If you try to log in but are locked out, issue this command in MySQL: 
`DELETE FROM flood;`
5. Close MySQL and log in.