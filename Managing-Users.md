# Create a new user

Always remember to add 

`use BOS\UserBundle\Entity\BOSUser;`

Inside a controller you can do:

    $user = new BOSUser();
    $user->setUsername("foo");
    $user->setPassword("foo_password");
    $user->setEmail("foo@foo.com");
    $user = $this->get('bos_user')->create($user);

If the user is successfully created it will return the user object. Otherwise, it will throw an exception, so remember to try catch.

# Logging in a user

`$this->get('bos_user')->login("username", "password");`

Returns true or throws an exception.
Don't worry about anything else, the bundle itself will handle the user session.

# Get logged-in user data

On its current version (1.0), the bundle, by default, saves only the following data of a user:

- username
- email

You can get them at any time:

`$x = $this->get('bos_user')->getUser();`

This will return a user object with two available functions:

`$username = $x->getUsername()`

`$email = $x->getEmail();`

# Adding more attributes to the User:

If you'd like to customize the user entity, move to the [Using your own User entity](https://github.com/nicostark/BOSUserBundle/wiki/Using-your-own-User-entity) section.

# Additional useful methods

`$exists = $this->get('bos_user')->emailExists("your_email@domain.com");`

`$exists = $this->get('bos_user')->usernameExists("username");`

They both return either true or false.

# Logging out a user

$this->get('bos_user')->logout()

This method will close the user session.

# Updating a user's password

`$this->get('bos_user')->updatePassword("username", "newPassword");`

The updatePassword function will return true if everything was alright or throw an exception if something went wrong.

# Updating a user's data

You can simply do this by doing a findOneBy, updating the attributes, and persisting the entity.

That said, I find this very complex so we will find a new feature to do this easily in the next few days.