Welcome to the wp-imap-auth wiki!

Please help to write a guide...

## Important notice

Existing user will **not** be able to log in after installation. 

Make sure you can access your wordpress database directly to make one new user to an adminsitrator.

Go to table `wp_usermeta` and set `wp_capabilities` to `a:1:{s:13:"administrator";b:1;}`.