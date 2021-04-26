# API-Routes
This app uses the following API routes to dynamically access 

## Listings
* A logged in user may create a new boat listing for a location, adding it to their group of listings without causing a refresh or redirect. 

  * `POST /api/location`

* A logged in user may edit their current listings by changing the price, length of rental and boat type.

  * `PUT /api/location/listing/:id`

* A logged in user may delete any of their current listings from either their profile page or from a destination page. 

  * `DELETE /api/location/listing/:id`

## Bookings 
* A logged in user will be able to book trips to certain destination listings and see those bookings on their profile page.

  * `POST /api/location/listing/:id`

* A logged in user will be able to edit their booking dates with approval from the listing creator from either the destination page or their profile page.
  * `PUT /api/location/listing/:id`

  * `PUT /api/profile/booking/:id`

* A logged in user will be able to cancel their booking from either the destination page or their profile page

  * `DELETE /api/location/listing/booking/:id`

  * `DELETE /api/profile/booking/:id`

