# RK CONNEKT

The storefront is a single-page app served from `index.html`. Navigation uses hash routes, `styles.css` contains the theme, and `common.js` manages storefront data, cart state, authentication, and admin operations via the Express API (`server.js`).

Prices are displayed in Zambian kwacha (K).

## Database & Storage (MongoDB + Cloudinary)

Products, categories, customer accounts, orders, contact messages, and site analytics are stored in **MongoDB** via Mongoose (`db.js`), with durable product image hosting on **Cloudinary** (`cloudinary.js`). See `MONGODB_SETUP.md` for full Vercel and Atlas deployment details.

### Making someone an admin
1. Register the account on the site (or set `ADMIN_EMAIL` in environment variables).
2. In MongoDB (`users` collection), set `isAdmin` to `true` on that user's document (or sign in with the configured `ADMIN_EMAIL`).

## Checkout
Checkout saves the order to MongoDB for the admin dashboard and opens a prefilled WhatsApp message to the admin; no payment or card details are collected on the site.

## Categories with size and color
In Admin > Inventory > Categories & Subcategories, each category supports **Size** and **Color** options and nested subcategories.

## Bulk price
Products support optional **Bulk price** and **Bulk Min Quantity**. When a customer's cart holds at least that quantity of a product across all selected options, the bulk price applies automatically in the cart, checkout, WhatsApp message, and saved order.

## Reports & Analytics
- In Admin > Orders, enter sold and unavailable item counts to feed the monthly **Reports** tab.
- Admin > Overview tracks total sales, inventory count, orders, registered users, website visitors, and views.

## Contact messages
The Contact page saves messages to MongoDB (`messages`). Admins can read, mark read/unread, or delete messages in Admin > Contacts.
