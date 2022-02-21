All information regarding the setup and use of the database.

## Schema
![db schema](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/blob/main/docs/dbschema.jpg)
*The schema is subject to change, as requirements for this project are constantly changing.*

## Setup
In your Laravel environment, run:
- `sail artisan migrate` (if you are using docker)
- `php artisan migrate` (if you are using some kind of 'AMP' stack)

*This will create all the database tables for you. Upon running the command you can verify if the tables were created or not.*

## Testing
To test out basic database functionality, head to /products. From there, try adding the heart container product with the image path '/images/zelda/heart_container.png'

## Adding products to local environment
To add products to your local environment, simply run /docs/products.sql in your database. This will populate the products table with all necessary information.
