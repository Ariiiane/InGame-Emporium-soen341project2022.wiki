All information regarding the setup and use of the database.

## Schema
![db schema](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/blob/main/resources/dbschema.jpg)

## Setup
Run the following sql file (or statements separately) in the soen341 database :
```
CREATE TABLE `orders` (
  `id` int(11) NOT NULL PRIMARY KEY AUTO_INCREMENT,
  `order_id` varchar(50) NOT NULL,
  `customer_id` int(11) NOT NULL,
  `order_date` varchar(50) NOT NULL,
  `delivery_date` varchar(50) DEFAULT NULL,
  `delivery_address` varchar(250) NOT NULL,
  `shipping_speed` varchar(50) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


CREATE TABLE `products` (
  `id` int(11) NOT NULL PRIMARY KEY AUTO_INCREMENT,
  `product_id` int(11) NOT NULL,
  `name` varchar(50) NOT NULL,
  `description` varchar(200) NOT NULL,
  `department` varchar(50) NOT NULL,
  `manufacturer` varchar(50) NOT NULL,
  `price` double NOT NULL,
  `unit` varchar(10) NOT NULL,
  `format` varchar(50) DEFAULT NULL,
  `inventory` int(11) NOT NULL,
  `image_path` varchar(200) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


CREATE TABLE `sales` (
  `id` int(11) NOT NULL PRIMARY KEY AUTO_INCREMENT,
  `product_id` int(11) NOT NULL,
  `order_id` varchar(50) NOT NULL,
  `format` varchar(200) DEFAULT NULL,
  `quantity` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


CREATE TABLE `users` (
  `id` int(11) NOT NULL PRIMARY KEY AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `email` varchar(200) NOT NULL,
  `password` varchar(200) NOT NULL,
  `role` varchar(200) NOT NULL,
  `first_name` varchar(50) NOT NULL,
  `last_name` varchar(50) NOT NULL,
  `postal_code` varchar(50) NOT NULL,
  `province` varchar(50) NOT NULL,
  `address` varchar(200) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;
```

If you want to run the basic sample at /dbsample you also have to run (assuming your db name is soen341):
```
INSERT INTO soen341.products (product_id,name,description,department,manufacturer,price,unit,format,inventory,image_path) VALUES
	 (42,'Heart Container','Gives an extra heart.','Zelda','Magic',120.0,'un','un',3,'/images/zelda/heart_container.png');
```
