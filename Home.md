Welcome to the CS5200-summer2018-conceptsquad wiki!

Problem Statement – 

This project is being implemented as part of Course CS5200 Database Management Systems at Northeastern University. The primary goal of this project is to implement a web application which allows users to do an interactive search and make bookings for movies and events. The application will be retrieving all the information pertaining to movies such as Theatre. Location, Movies available, Show times etc. from International Movies Showtime’s API 

Proposed Solution –

Our project is to develop a web-based application that will provide users to browse/register for movies and events based on locations. The website will interact with an API to fetch real-time data about movies that are listed in theatres, their showtimes, available seats, theatres near user and events near user. 
A user can make bookings by either registering on the website or as a Guest User. User can further modify the bookings after confirmation and view booking history. Admin will have the authority to implement CRUD operations on the listed movies, theatres, events and user records. Website will allow vendors to register their events on the website along with details such as location, description, seats, pricing etc.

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

Youtube link to demo - https://youtu.be/eJIS3jhyx7U