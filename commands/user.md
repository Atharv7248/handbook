# wp user

Manages WordPress users, including their roles, capabilities, and user metadata.

See references for [Roles and Capabilities](https://wordpress.org/documentation/article/roles-and-capabilities) and the [WP_User class](https://developer.wordpress.org/reference/classes/wp_user).

### EXAMPLES

    # List user IDs
    $ wp user list --field=ID
    1

    # Create a new user.
    $ wp user create bob bob@example.com --role=author
    Success: Created user 3.
    Password: k9**&I4vNH(&

    # Update an existing user.
    $ wp user update 123 --display_name=Mary --user_pass=marypass
    Success: Updated user 123.

    # Delete user 123 and reassign posts to user 567
    $ wp user delete 123 --reassign=567
    Success: Removed user 123 from http://example.com.
