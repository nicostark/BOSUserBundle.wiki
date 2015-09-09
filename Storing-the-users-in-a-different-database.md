#How to store the users in a different database

**THIS IS NOT NEEDED FOR THE BUNDLE TO RUN, AND IT'S ONLY INTENDED FOR EXPERIENCED PROGRAMMERS IN SPECIAL SITUATIONS.**

Only two steps are needed for this to work.
# Step 1 - Configuration

Here's an example of the configuration needed in the doctrine section of your config.yml (or config_dev.yml):

      doctrine:
          dbal:
              default_connection:   default
              connections:
                  default:
                      driver:   pdo_mysql
                      host:     "%database_host%"
                      port:     "%database_port%"
                      dbname:   "%database_name%"
                      user:     "%database_user%"
                      password: "%database_password%"
                      charset:  UTF8
                  bos:
                      driver:   pdo_mysql
                      host:     127.0.0.1
                      port:     null
                      dbname:   usersdb
                      user:     root
                      password: root
                      charset:  UTF8            
          orm:
              auto_generate_proxy_classes: "%kernel.debug%"
              default_entity_manager:   default
              entity_managers:
                  default:
                      naming_strategy: doctrine.orm.naming_strategy.underscore
                      connection:   default
                      auto_mapping: true
                  bos:
                      connection:   bos
                      mappings:
                          BOSUserBundle: ~

In the example you can see that the users table will be stored in the **usersdb** database, inside a localhost mysql engine.<br />
Replace **AppBundle** with your project's bundle/bundles, and of course, replace all the **bos** database parameters **with your real parameters**.
# Step 2 - Updating the database schema

Run the following command:

    app/console doctrine:schema:update --force --em=bos

# Step 3 - Use it!
There's no step 3. You're good to go!