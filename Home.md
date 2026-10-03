# Home

## Deployed Website

http://doughremi.nathanpanopio.com/

## Application Architecture

Dough Re Mi is a React single-page application. The entire website loads through one main HTML file and React dynamically changes the content displayed on the page without loading separate HTML pages.

The `index.html` file contains the root element where the React application is placed. The `src/main.jsx` file loads React, Bootstrap, the custom CSS, and the main `App` component.

The `App.jsx` component manages the main application state, including the current view, selected product, shopping cart, and selected product options. It uses conditional rendering to display the Home, Shop, Product Detail, Account, Create Account, or Cart view.

Product information is stored in `src/data/products.json`. The data is passed to `ProductList`, which uses `.map()` to create a `ProductCard` for each product. When a product is selected, the selected product is passed to `ProductDetailView`.

The application runs entirely in the browser.

## React Components

| Component | Purpose |
|---|---|
| `App` | Controls the main application state, switches between views, manages the shopping cart, calculates the cart count and subtotal, and passes data to other components. |
| `Navigation` | Displays the Dough Re Mi brand, navigation buttons, responsive Bootstrap menu, and the current shopping cart count. |
| `HomeView` | Displays the bakery introduction, hero image, featured products, store information, and buttons that navigate to other views. |
| `ShopView` | Displays the bakery product catalog and passes the product collection to `ProductList`. |
| `ProductList` | Receives the complete product collection, handles pagination, and uses `.map()` to create one `ProductCard` for each product. |
| `ProductCard` | Displays one product’s image, name, category, description, price, sale label, and rating. Clicking the card opens the product detail view. |
| `ProductDetailView` | Displays detailed product information, ingredients, macros, sizes, flavors, stock information, quantity controls, and the Add to Cart button. |
| `Cart` | Displays the current shopping cart, cart items, item count, subtotal, and an empty-cart message when no products have been added. |
| `CartItem` | Displays one item in the cart, including its image, selected options, quantity, unit price, line total, increase and decrease buttons, and remove button. |
| `AccountView` | Displays the sign-in form and performs client-side validation for the email and password fields. |
| `CreateAccountView` | Displays the account creation form and validates the username, email, password, address, and phone fields. |
| `Footer` | Displays the Dough Re Mi footer and a button that returns the user to the Home view. |

## CSS and React Functionality

React’s `useState` hook is used to manage the application’s changing information. The main `App` component stores the current view, selected product, cart items, and selected product options.

The cart is stored in the `cartItems` state array. The cart count and subtotal are calculated from the current cart state instead of being stored as separate global variables. Product options such as size, flavor, and quantity are also stored in React state before an item is added to the cart.

The account and create-account forms use state to store the user’s input, validation errors, success messages, and sign-in messages. The product list uses state to keep track of the current pagination page.

---

# Validation
![alt](https://media.discordapp.net/attachments/758408248134729752/1555698424492589086/validation.png?backend=b2&ex=6ac1788f&is=6ac0270f&hm=bad5a95d6436a7c8c91e4d74af264cba20ed1a1810b0fb9b4a81505218643884&=&format=webp&quality=lossless)

The errors found are not urgent and does not effect functionality. They describe a trailing character that is not needed.
---

# Mobile Ready Demo

https://youtu.be/ybm4JNBJxpk

## Bootstrap Responsive Grid

The project uses Bootstrap’s responsive grid system to organize the page layout. The main layout containers use the `container` class, while rows use classes such as `row`, `g-4`, and `g-5` to organize content and add consistent spacing.

# Create Account Demo

## Video Link

https://youtu.be/9rUNJbUI3MU

---

# Templates and Other Code

## Bootstrap

https://www.w3schools.com/bootstrap5/bootstrap_get_started.php

I used the example as a template for my grid in my project, editing the size to best fit the page

## AI Tools

These task were offloaded to AI to save time

The images are sourced through AI
Given attributes, AI generated the product.json file to fill in prices, macros and other data.

AI used to support me

After creating a barebones running website, AI helped me create the style.css file and made changes to the site pages. 
The design for each page was modeled out on paper and imputed in chat gpt with my .jsx files I create.
After getting the layout created, Small changes were made by me to things such as colors, spacing and ensuring everything was viewable on mobile.

Codex auto generated text supported me through the project when creating the app.jsx file. 
    The Autocomplete was used to help fix some of the react portion of the code.
Codex also assisted me keep bootstrap usage consistency throughout the the project.

# References

[1] W3Schools, “Bootstrap 5 Get Started,” W3Schools. [Online]. Available: https://www.w3schools.com/bootstrap5/bootstrap_get_started.php.
