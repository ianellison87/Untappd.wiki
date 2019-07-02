# Frontend Routes
Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    *  `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/reviews`
  * `reviewIndex`
    * `reviewIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `reviewIndex`
    * `reviewIndexItem`
* `/reviews/new`
  * `reviewsForm`
* `/reviews/:user_id`
  * `reviewShow`
* `/review/:user_id/edit`
  * `reviewEditForm`
* `/beers`
  * `beersIndex`
* `/beers/new`
  * `createBeerForm`
* `/beers/:beers_id`
  *`beerShow`
* `/beers/:beer_id/edit`
  * `editBeerForm`