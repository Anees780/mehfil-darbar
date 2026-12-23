# Mehfil Darbar

**Mehfil Darbar** is a responsive restaurant website concept for desi dining and BBQ. It showcases a family-friendly restaurant, its menu, and simple tools for building takeaway orders and preparing table-booking details.

**Live site:** [anees780.github.io/mehfil-darbar](https://anees780.github.io/mehfil-darbar/)

## Menu

The menu includes 18 sample dishes across five categories:

- **BBQ:** platters, seekh kebab, tikka, malai boti, and chapli kebab
- **Karahi:** chicken, mutton, and white karahi
- **Rice:** chicken dum biryani, yakhni pulao, and chicken fried rice
- **Breads:** tandoori naan, roghni naan, and desi ghee paratha
- **Drinks & dessert:** doodh pati chai, sweet lassi, kheer, and soft drinks

Guests can browse by category or search for a dish. Prices and menu content are examples and should be updated for the restaurant.

## Reservations and orders

The reservation form collects contact details, date and time, party size, seating preference, and an optional note. It prepares a booking summary that guests can copy and send to the restaurant.

Guests can also add menu items to **My Order**, adjust quantities, review a total, and copy the order list to send by phone or WhatsApp. These are front-end helpers: the site does not submit reservations or orders to a server.

## Features

- Responsive layout for mobile and desktop
- Light and dark themes
- Chef's specials, restaurant information, guest reviews, and FAQ
- Searchable, category-filtered menu
- Order drawer with quantity controls, total, and copy action
- Reservation detail builder with input checks and copy action

## Run locally

This is a static site with no build step or package installation required. Serve the project directory with any static web server, for example:

```sh
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Customization

The restaurant name, menu, prices, opening hours, address, and phone number are sample project content. Replace the placeholder values in `index.html` with the restaurant's current details before using the site.
