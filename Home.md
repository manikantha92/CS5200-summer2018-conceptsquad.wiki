Welcome to the CS5200-summer2018-conceptsquad wiki!


How to compile, configure and run project locally - 

1. Clone git repository locally - https://github.com/manikantha92/CS5200-summer2018-conceptsquad
2. Import the project into STS.
3. Connect to RDS using MYSQL Workbench and update credentials in application.properties file.
4. To use local database, run schema.sql to create schema locally. Update credentials in application.properties file.
5. Run the following queries to create users - 

INSERT INTO `showtime_schema`.`person`
(`dtype`,
`id`,
`dob`,
`first_name`,
`last_name`,
`password`,
`user_name`,
`access`,
`booking`,
`registered`) values ('Customer', 1, '1993-03-03', 'Alice', 'Wonder', 'alice', 'alice', 1, 0, null);

INSERT INTO `showtime_schema`.`person`
(`dtype`,
`id`,
`dob`,
`first_name`,
`last_name`,
`password`,
`user_name`,
`access`,
`booking`,
`registered`) values ('Vendor', 2, '1993-03-03', 'Bob', 'Marley', 'bob', 'bob', 2, 0, null);

INSERT INTO `showtime_schema`.`person`
(`dtype`,
`id`,
`dob`,
`first_name`,
`last_name`,
`password`,
`user_name`,
`access`,
`booking`,
`registered`) values ('Administrator', 3, '1993-03-03', 'Admin', 'Admin', 'admin', 'admin', 3, 0, null);

6. Run the Cs5200Summer2018ConceptsquadApplication.java as Spring Boot application. Tables are generated automatically in the backend. Now application will be available at 127.0.0.1:8080. Navigate to the url - http://localhost:8080/#!/ to access the homepage.

7. Use the following test card deatils for payment - 

Card Type: Visa
Card Number: 4600772444050702
Expiration Date: 10/2026
CVV: 268
