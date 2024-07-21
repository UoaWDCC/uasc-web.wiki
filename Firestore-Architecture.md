We use [Firestore](https://firebase.google.com/docs/firestore) to manage the database infrastructure. All firestore types should be defined and documented in `server/src/data-layer/models/firebase.ts`. 

Furthermore, new collections need to be created in `server/src/data-layer/adapters/FirestoreCollections.ts`

## `users` collection

After a user signs up through the web app, extra information will be populated through this collection on top of the Firebase [User](https://firebase.google.com/docs/auth/users) object.

| **Field**            | **Type**                     | **Example Value**          |
| -------------------- | ---------------------------- | -------------------------- |
| date_of_birth        | timestamp                    | 1 January 1970 at 00:00:00 |
| does_freestyle       | boolean                      | true                       |
| does_racing          | boolean                      | false                      |
| does_snowboarding    | boolean                      | false                      |
| does_ski             | boolean                      | true                       |
| gender               | string                       | female                     |
| emergency_name       | string                       | Jane Doe                   |
| emergency_phone      | string                       | 123 456 789                |
| emergency_relation   | string                       | Friend                     |
| first_name           | string                       | John                       |
| last_name            | string                       | Doe                        |
| dietary requirements | string                       | "no dairy"                 |
| faculty              | string or undefined          | Engineering                |
| university           | 'UoA' or string or undefined | 'Waikato'                  |
| student_id           | string or undefined          | 123456789                  |
| returning            | boolean                      | true                       |
| university_year      | string                       | "2nd" or "Graduate"        |
| stripe_id            | string                       | "asdsdsdssd"               |

## `booking_slot` collection

An individual slot a user can book on. These slots should be for a specific day.

| **Field**         	| **Type**  	| **Description**                                                      	| **Example Value**        	|
|-------------------	|-----------	|----------------------------------------------------------------------	|--------------------------	|
| description       	| string?   	| An optional description for this date                                	| Beginners Weekend        	|
| date              	| timestamp 	| The date this booking slot refers to                                 	| 23 July 2024 at 00:00:00 	|
| max_bookings      	| number    	| The maximum number of bookings that can exist on this date           	| 30                       	|

## `bookings` collection

This manages the link between users and booking IDs

| **Field**         	| **Type**  	| **Example Value**                                                    	|
|-------------------	|-----------	|----------------------------------------------------------------------	|
| user_id           	| reference 	| /users/lVsOjAp06AfD6atT8bnrVEpcdcg2                                  	|
| booking_slot_id   	| reference 	| /booking_slot/sddsdsdsds                                             	|
| stripe_payment_id 	| string    	| 'cs_test_a11YYufWQzNY63zpQ6QSNRQhkUpVph4WRmzW0zWJO2znZKdVujZ0N0S22u' 	|
