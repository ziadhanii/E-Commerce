# E-Commerce Storefront

An online shop built as an Angular single-page app: browse products by category and subcategory, search and filter them, add to a cart, check out, and see your past orders. Accounts, products, carts and orders all come from the public Route Academy commerce API, so the app runs with nothing else installed.

## What is in it

- **Shop** - a home page with a product carousel, a product grid, and category and subcategory pages.
- **Product** - a detail page per product, with related products and add-to-cart.
- **Cart** - quantity changes, removal, a running total, and a checkout that redirects to the payment session.
- **Orders** - a list of the signed-in customer's orders with their details.
- **Account** - register, sign in and sign out, with the JWT kept in local storage and an interceptor attaching it to every request.
- **Layout** - a navbar and footer, with toasts for feedback and a spinner while requests are in flight.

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
