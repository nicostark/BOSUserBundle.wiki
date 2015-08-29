# Configuration

_Take in account that you need a configured database connection on your parameters.yml for this to work._
_This bundle has been tested with **pdo_mysql** but it should work with other engines as well._

First of all, we need to add the bundle to our AppKernel.php:

`new BOS\UserBundle\BOSUserBundle()`

Now, open a terminal and run:

`app/console cache:clear -e prod`

`app/console doctrine:schema:update --force`

This bundle requires a single parameter to work.
Add the following to your parameters.yml:

`    #BOSUser`

`    #This is the name of the URL you want to redirect the user when he's not logged in`

`    bos_login_name: your_login_route_name`

Replace **your_login_route_name** with the name of, obviously, your login route name. This is where anyone will be redirected if they try to access the URLs that you configured with "**loginRequired=true**"(read below).

# Configuring which URLs needs an authenticated user

**Important**: always remember to include the BOS namespace on the top of your controller:

`use BOS\UserBundle\Annotations\BOSUserFilter;`

If you don't want some URL to be available to a guest, just add the following annotation:

`@BOSUserFilter(loginRequired=true)`

Example:

    /**
     * @BOSUserFilter(loginRequired=true)
     * @Route("/users/coolthings")
     */
    public function coolThingsAction()
    {
    	return $this->render("MyBundle:Testing:example.html.twig");
    }

If the user is not logged in, he'll be automatically redirected to **bos_login_name**.

***
Move to the "**Managing users**" section to learn how to create and manage users.