# E-Commerce Storefront
**Live:** https://ziadhanii.github.io/E-Commerce/


An online shop built as an Angular single-page app: browse products by category and subcategory, search and filter them, add to a cart, check out, and see your past orders. Accounts, products, carts and orders all come from the public Route Academy commerce API, so the app runs with nothing else installed.

## What is in it

- **Shop** - a home page with a product carousel, a product grid, and category and subcategory pages.
- **Product** - a detail page per product, with related products and add-to-cart.
- **Cart** - quantity changes, removal, a running total, and a checkout that redirects to the payment session.
- **Orders** - a list of the signed-in customer's orders with their details.
- **Account** - register, sign in and sign out, with the JWT kept in local storage and an interceptor attaching it to every request.
- **Layout** - a navbar and footer, with toasts for feedback and a spinner while requests are in flight.

## Screenshots

Every screen of the storefront, annotated. The images live in `docs/screenshots`.

| | |
|:--:|:--:|
| <img src="docs/screenshots/login-page.png" alt="Login is the first screen a visitor sees. The button stays disabled until both fields are filled." width="420"> | <img src="docs/screenshots/register-page.png" alt="Register asks for name, email, password, confirmation and phone." width="420"> |
| <img src="docs/screenshots/register-form-valid.png" alt="The Register button enables once the form is valid." width="420"> | <img src="docs/screenshots/home-page.png" alt="Home after login: carousel, popular categories and popular products." width="420"> |
| <img src="docs/screenshots/products-listing.png" alt="Products: 40 cards per page." width="420"> | <img src="docs/screenshots/product-details.png" alt="Product detail: image, name, specs, category, rating and Add to Cart." width="420"> |
| <img src="docs/screenshots/add-to-cart-toast.png" alt="Adding to cart shows a toast and updates the cart counter." width="420"> | <img src="docs/screenshots/cart-page.png" alt="The cart total updates through the Shop Cart API when the quantity changes." width="420"> |
| <img src="docs/screenshots/cart-quantity-update.png" alt="Quantity 2 recalculates the total to Shop Cart 298 EGP." width="420"> | <img src="docs/screenshots/checkout-cash-on-delivery.png" alt="Cash on delivery checkout form." width="420"> |
| <img src="docs/screenshots/checkout-form-filled.png" alt="The checkout form filled in before submitting." width="420"> | <img src="docs/screenshots/orders-page.png" alt="A placed order appears in Your Orders with its payment and delivery status." width="420"> |
| <img src="docs/screenshots/stripe-checkout.png" alt="Online payment opens a Stripe hosted checkout in sandbox mode." width="420"> | <img src="docs/screenshots/categories-page.png" alt="Categories page with the ten categories." width="420"> |
| <img src="docs/screenshots/brands-page.png" alt="Brands page." width="420"> | <img src="docs/screenshots/empty-wishlist.png" alt="The wishlist stays empty: nothing on the site adds to it." width="420"> |
| <img src="docs/screenshots/account-menu.png" alt="The account menu offers only Forget Password and Sign Out." width="420"> | <img src="docs/screenshots/login-error.png" alt="A wrong password shows a toast and an inline error from the API." width="420"> |
| <img src="docs/screenshots/register-duplicate-email.png" alt="Registering an existing email returns Account Already Exists." width="420"> | <img src="docs/screenshots/404-page.png" alt="An unknown URL shows the 404 page." width="420"> |
| <img src="docs/screenshots/category-page-no-products.png" alt="A category page shows a banner and blurb but no products." width="420"> | <img src="docs/screenshots/products-page-2.png" alt="The second products page." width="420"> |
| <img src="docs/screenshots/empty-subcategories.png" alt="Subcategories is always empty: the API returns none for any category." width="420"> |  |

## Run it

```bash
npm install --legacy-peer-deps
npm start          # http://localhost:4200
```

The peer-dependency flag is needed because the carousel library declares Angular 21 as its peer while the app runs the same major with slightly different patch versions.

Build for production with `npm run build`; the output lands in `dist/e-commerce/browser`.

### Run it with Docker

```bash
docker compose up
```

That builds the app and serves it on <http://localhost:8080>, with nginx falling back to `index.html` so client-side routes work on a refresh.

## Built with

- Angular 21, standalone components, the Angular router with lazy feature routes
- RxJS services over `HttpClient`, with a JWT interceptor
- Bootstrap and Font Awesome for the layout, ngx-owl-carousel-o, ngx-spinner, ngx-toastr and ngx-pagination for the UI pieces
- Karma and Jasmine for unit tests

## Layout

```
src/app/core        services, guards and the interceptor
src/app/components  the pages: home, products, categories, cart, orders, account
src/app/shared      reusable pieces such as the navbar, footer and product card
src/environments    API base URLs
```
