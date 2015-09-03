# BOSUser Command Line Tools

As from v1.2.4, this bundle also provides some command line tools to make some tasks easier for you. <br/>
You can run them from the console, through app/console.

# User list

Gets your current users list

    app/console bos:user:list

# User creation

Creates a username with the given password.

    app/console bos:user:create foo_user foo_password

# Password update

Updates a user's password

    app/console bos:user:password foo_existing_user foo_new_password