# Create a new user

Inside a controller, you can do:

$id = `$this->get('bos_user')->create("username", "password");`

If the user is successfully created it will return the user id. Otherwise, it will throw an exception, so remember to try catch.

If you want to use both a username and an e-mail address:

$id = `$this->get('bos_user')->create("username", "password", "youremail@yourdomain.com");`

# Logging in a user

`$this->get('bos_user')->login("username", "password");`

Returns true or throws an exception.
Don't worry about anything else, the bundle itself will handle the user session.

# Get logged-in user data

On its current version (1.0), the bundle saves only the following data of a user:

- username
- email

You can get them at any time:

`$x = $this->get('bos_user')->getUser();`

This will return a user object with two available functions:

`$username = $x->getUsername()`

`$email = $x->getEmail();`

# Additional useful methods

`$exists = $this->get('bos_user')->emailExists("your_email@domain.com");`

`$exists = $this->get('bos_user')->usernameExists("username");`

They both return either true or false.

# Logging out a user

$this->get('bos_user')->logout()

This method will close the user session.

# Updating a user's password

`$this->get('bos_user')->updatePassword("username", "newPassword");`

The updatePassword function will return true if everything was alright or throw an Exception if something went wrong.