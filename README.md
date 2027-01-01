# Zincir Bikes | Bootstrap 5 Dropdown

A responsive one-page website for a fictional bike rental and repair shop in Karşıyaka, Izmir. I built it to practise the **Bootstrap 5 Dropdown** component. It uses only Bootstrap classes, with no custom CSS.

![City bike with a basket by the sea](img/image.png)

## Sections

- **Header:** logo, navigation with a dropdown, and a collapse menu on mobile
- **Hero:** short introduction with a "Directions" dropdown
- **Bikes for rent:** four cards, each with a dropdown listing durations and prices
- **Maintenance and repair:** price table and an alert about spare parts
- **Footer:** opening hours, address and social media icons

## Where dropdowns are used

| Place | Content | Classes practised |
|---|---|---|
| Header | List of bikes | `dropdown-toggle`, `dropdown-menu`, `dropdown-divider` |
| Hero | Google Maps and Yandex Maps links | `dropdown-header`, `dropdown-item` with icons |
| Bike cards | Rental durations and prices | `dropdown-item` with `d-flex justify-content-between` |

## Responsive layout

| | Mobile (< 768px) | Tablet (≥ 768px) | Desktop (≥ 992px) |
|---|---|---|---|
| **Menu** | Hamburger button with collapse | Full menu, phone icon only | Full menu, phone icon and number |
| **Hero** | Stacked | Two columns | Two columns |
| **Bike cards** | 1 per row | 2 per row | 4 per row |
| **Maintenance** | Stacked | Stacked | Text and table side by side |
| **Footer** | 1 column | 2 columns | 3 columns |

## Built with

- HTML5
- [Bootstrap 5.3](https://getbootstrap.com/)
- [Bootstrap Icons](https://icons.getbootstrap.com/)

## Getting started

```bash
git clone https://github.com/yusif9999/bootstrap5-dropdown.git
cd bootstrap5-dropdown
```

Then open `index.html` in your browser. There is nothing to install, but you need an internet connection because Bootstrap is loaded from a CDN.

## Project structure

```
bootstrap5-dropdown/
├── img/
│   ├── cityBike.svg
│   ├── image.png
│   ├── kidsBike.svg
│   ├── mountainBike.svg
│   └── tandemBike.svg
├── index.html
└── README.md
```

## Note

This is a practice project. The shop, prices and phone number are made up, and some links are placeholders.

## Author

[yusif9999](https://github.com/yusif9999)
