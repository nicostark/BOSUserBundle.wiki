# How to use your own User entity

You can use your own user entity by extending the `BOS\UserBundle\Entity\BOSUserBase` 

You can add any attributes except for the following:

* username
* email
* password
* salt

Lets say that your new entity is **CoolUser**, under your AppBundle.
You need to add the following parameter to your config.yml

    bos_user:
        bos_login_name: homepage
        bos_default_behaviour: redirect
        bos_user_entity: AppBundle:CoolUser

The **bos_user_entity** parameter is the way you let us know that you want to use that entity instead of the default one.
Note that the syntax is the same as if you were doing a getRepository. It's: [BUNDLE_NAME]:[ENTITY]

**Do not confuse your bundle name with the bundle namespace**

The next step is to run app/console cache:clear (or cache:clear -e prod if you're on production environment) and a doctrine schema update.<br/>
**Once you've developed and configured the new entity, use the bundle as if you were using our standard BOSUser entity.**<br/>This means you can use the create, updatePassword and other functions that our service provides.