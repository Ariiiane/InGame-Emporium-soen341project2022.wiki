All information regarding the setup and use of the database.

## Schema
![db schema](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/blob/main/resources/dbschema.jpg)

## Setup
In your Laravel environment, run:
- `sail artisan migrate` (if you are using docker)
- `php artisan migrate` (if you are using some kind of 'AMP' stack)

*This will create all the database tables for you. Upon running the command you can verify if the tables were created or not.*

If you want to run the basic sample at /dbReadSample you also have to run directly in the database (for now):
```
INSERT INTO soen341.products INSERT INTO soen341.products (product_id,name,description,department,manufacturer,price,unit,format,inventory,image_path, created_at, updated_at) VALUES
	 (42,'Heart Container','Gives an extra heart.','Zelda','Magic',120.0,'un','un',3,'/images/zelda/heart_container.png', NOW(), NOW());
```
