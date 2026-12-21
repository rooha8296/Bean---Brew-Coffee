# Bean & Brew Coffee

A website for a small coffee shop, made as a project for **Introduction to ICT, BS (IT)-1A**.

**Author:** [Your name and roll number]

## Sections

All sections are in one HTML file and are reached through anchor links such as `#products`.

| Section | What it shows |
|---|---|
| Home | Hero banner, customer favourites, shop highlights and photo gallery |
| Products | Five drinks as cards, plus a price list |
| About Us | The shop's story and values |
| Contact | Message form, address, phone, email and opening hours |
| Login | Login and Sign Up forms |
| Cart | Sample cart with an order summary |

## Menu

| Drink | Price |
|---|---|
| Espresso | Rs. 350 |
| Black Coffee | Rs. 400 |
| Cappuccino | Rs. 550 |
| Classic Latte | Rs. 600 |
| Caramel Latte | Rs. 650 |

## Built with

- HTML5
- CSS (`style.css`)
- Google Fonts: Lora and Work Sans

## Folder structure

The HTML file is shown here as `index.html`.

```
project/
├── index.html
├── style.css
└── images/
    ├── black-coffee.jpg
    ├── cappuccino.jpg
    ├── caramel-latte.jpg
    ├── espresso.jpg
    └── latte-art.jpg
```

## How to run

1. Download or copy the whole project folder.
2. Keep `style.css` and the `images` folder next to the HTML file.
3. Open the HTML file in a web browser.

An internet connection is needed to load the Google Fonts.

## Current limitations

This is a front-end demo with no server or database.

- The login, sign up and contact forms do not save or send any data.
- "Add to Cart" only opens the sample cart and does not add the chosen drink.
- Cart quantities and totals do not update.
- Checkout leads to the Login section, and no order is placed.

## Possible improvements

- Add JavaScript for a working cart and automatic totals.
- Add a back end for accounts, messages and orders.
