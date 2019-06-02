# Movie Endpoints

There is 6 Endpoints.

**Each request must contain a `Authorization: Bearer JWT_TOKEN` header**

## Add

<table>
  <tr>
    <th>Endpoint</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/movies/add</td>
    <td><b>POST</b></td>
    <td>Movie to add to user list</td>
  </tr>
</table>

#### Request

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>movieID</td>
    <td>String</td>
    <td>True</td>
    <td>Must contain a movieID to add</td>
  </tr>
</table>

#### Return

<table>
  <tr>
    <th>Status Code</th>
    <th>Return Data</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>201</td>
    <td>{ message: "Added movie to list." }</td>
    <td>Successfully added movie to user list</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Movie already in list" }</td>
    <td>Movie is already in user list.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Error scraping movie" }</td>
    <td>Error scraping movie.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Error adding movie to list" }</td>
    <td>Error adding user movie to db.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Error adding movie to db list" }</td>
    <td>Error adding movie and movie data to db.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ errors: [Array] }</td>
    <td>Validation errors.</td>
  </tr>
  <tr>
    <td>404</td>
    <td>{ error: "Movie id does not exists" }</td>
    <td>Invalid imdb movie.</td>
  </tr>
</table>

----

## Delete

<table>
  <tr>
    <th>Endpoint</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/movies/delete</td>
    <td><b>POST</b></td>
    <td>Delete movie from user list</td>
  </tr>
</table>

#### Request

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>movieID</td>
    <td>String</td>
    <td>True</td>
    <td>Must contain a movieID to delete</td>
  </tr>
</table>

#### Return

<table>
  <tr>
    <th>Status Code</th>
    <th>Return Data</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>200</td>
    <td>{ message: "Deleted movie from list." }</td>
    <td>Successfully deleted movie from user list</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Error deleting movie from list" }</td>
    <td>Error deleting movie from db.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Movie does not exists in list" }</td>
    <td>User does not have movie to delete.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ errors: [Array] }</td>
    <td>Validation errors.</td>
  </tr>
</table>

----

## Rate

<table>
  <tr>
    <th>Endpoint</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/movies/rate</td>
    <td><b>POST</b></td>
    <td>Add user rating to movie</td>
  </tr>
</table>

#### Request

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>movieID</td>
    <td>String</td>
    <td>True</td>
    <td>Must contain a movieID to rate</td>
  </tr>
  <tr>
    <td>rating</td>
    <td>Number</td>
    <td>True</td>
    <td>Must contain a Number rating</td>
  </tr>
</table>

#### Return

<table>
  <tr>
    <th>Status Code</th>
    <th>Return Data</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>200</td>
    <td>{ message: "Successfully rated movie" }</td>
    <td>Successfully rated user movie</td>
  </tr>
  <tr>
    <td>200</td>
    <td>{ message: "Successfully updated rating" }</td>
    <td>Successfully rated user movie</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Error rating movie" }</td>
    <td>Error adding rating to db.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Rating already set at that value" }</td>
    <td>Rating is same as prev rating.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Error updating rating" }</td>
    <td>Error updating rating in db.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ errors: [Array] }</td>
    <td>Validation errors.</td>
  </tr>
</table>

----

## Page

<table>
  <tr>
    <th>Endpoint</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/movies/page/:page</td>
    <td><b>GET</b></td>
    <td>Pagination of movies</td>
  </tr>
</table>

#### Request

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>page</td>
    <td>Number</td>
    <td>True</td>
    <td>Must contain a number as page number</td>
  </tr>
</table>

#### Return

<table>
  <tr>
    <th>Status Code</th>
    <th>Return Data</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>200</td>
    <td>{ movieData: [Array], totalPages: Number }</td>
    <td>Successfully getting user movies per page</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Must provide a page number" }</td>
    <td>Forgot to add a page number.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Page must be a valid integer" }</td>
    <td>Page validation.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "No movies in list" }</td>
    <td>User has no movies to get.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ error: "Error getting movies" }</td>
    <td>Error getting movies from db.</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ errors: [Array] }</td>
    <td>Validation errors.</td>
  </tr>
</table>

----

## Single Movie

<table>
  <tr>
    <th>Endpoint</th>
    <th>Method</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>/movies/:movieID</td>
    <td><b>GET</b></td>
    <td>Get single movie details</td>
  </tr>
</table>

#### Request

<table>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Required</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>movieID</td>
    <td>String</td>
    <td>True</td>
    <td>Must contain a movieID to get data for</td>
  </tr>
</table>

#### Return

<table>
  <tr>
    <th>Status Code</th>
    <th>Return Data</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>200</td>
    <td>{ movieData: [Array] }</td>
    <td>Successfully getting single movie</td>
  </tr>
  <tr>
    <td>400</td>
    <td>{ errors: [Array] }</td>
    <td>Validation errors.</td>
  </tr>
  <tr>
    <td>404</td>
    <td>{ error: "Movie not in list" }</td>
    <td>User has no movie.</td>
  </tr>
</table>