# Configuration

_Take in account that you need a configured database connection on your parameters.yml for this to work._
_This bundle has been tested with **pdo_mysql** but it should work with other engines as well._

First of all, we need to add the bundle to our AppKernel.php:

`new BOS\UserBundle\BOSUserBundle()`

Now, open a terminal and run:

`app/console cache:clear -e prod`

`app/console doctrine:schema:update --force`

This bundle requires two parameters to work.
This is how parameters should look in config.yml (or your config_dev.yml):

    #BOSUser
    bos_user:
        bos_login_name: your_login_route_name
        bos_default_behaviour: redirect

Replace **your_login_route_name** with the name of, obviously, your login route name.
This is where anyone will be redirected if they try to access any forbidden URL.
The **bos_default_behaviour** is recommended to be on _redirect_.
This is, every URL that it's not specifically marked with the annotation "loginRequired=false" will require authentication (more on this below).

_If you would like to reverse this behaviour, change "bos_default_behaviour" to "none"._
_That way every url will be public unless you mark loginRequired=true._

# Configuring which URLs are public (or do not require an authenticated user).

**Important**: always remember to include the BOS namespace on the top of your controller:

`use BOS\UserBundle\Annotations\BOSUserFilter;`

If you want a URL to be public to an unauthenticated person, just add the following annotation on the function:

`@BOSUserFilter(loginRequired=false)`

Example:

    /**
     * @BOSUserFilter(loginRequired=false)
     * @Route("/users/publicstuff")
     */
    public function publicStuffAction()
    {
    	return $this->render("MyBundle:Testing:example.html.twig");
    }

That way the person will not be redirected to the login page.

# Important

This are the basics of BOSUser. Without any further configuration, a user will have only the attributes **username** and **email**.

If you'd like to customize your user's attributes/properties, [follow this guide](https://github.com/nicostark/BOSUserBundle/wiki/Using-your-own-User-entity).

***
Move to the [Managing Users](https://github.com/nicostark/BOSUserBundle/wiki/Managing-Users) section to learn how to create and manage users.