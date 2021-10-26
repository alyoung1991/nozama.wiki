## Components Always Rendered (Header):
* `<Root />`
  * `<App />`
    * `<Nav />`
      * `<NavLinks />`
      * `<SearchBar />`
      * `<Cart />`

## If not logged in
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

## Frontend Routes
* `/`
  * `Splash`
* `/products`
  * `ProductsIndex`
* `/products/:id`
  * `ProductShow`
* `/reviews/new`
  * `ReviewForm`
* `/reviews/:id`
  * `ReviewShow`
* `/reviews/:id/edit`
  * `ReviewEditForm`
* `/cart`
  * `CartIndex`
