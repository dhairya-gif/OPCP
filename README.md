# OPCP – Online Price Comparison Platform

## About the Project

**OPCP (Online Price Comparison Platform)** is a frontend web development project that aims to make online shopping easier by allowing users to compare different store offers for the same product in one place.

When purchasing a product online, users often need to visit multiple websites to compare prices, check product specifications, and evaluate available offers. OPCP aims to simplify this process by providing a single interface where users can explore products and compare their offers across different retailers.

The project currently demonstrates the frontend design and navigation of a price comparison platform, using the Samsung Galaxy S24 as a sample product.

## Purpose of the Project

The primary objective of OPCP is to create a convenient platform that helps users make more informed purchasing decisions.

Instead of manually visiting multiple shopping websites, users should eventually be able to:

- Search for a product by its name or model.
- View product information and specifications.
- Compare prices offered by different retailers.
- Check available delivery information.
- Identify suitable purchasing options.

The project serves as a foundation for developing a more complete price comparison platform in the future.

## Features

### 1. Home Page
- Clean and responsive landing page.
- Product search interface.
- Product category navigation.
- Featured product section.

### 2. Product Search
- Dedicated search results page.
- Search interface for exploring products.
- Category-based navigation.

### 3. Product Details
- Dedicated product information page.
- Product specifications and images.
- Comparison of sample offers from different stores.

### 4. User Authentication Interface
- Login page.
- Sign-up page.
- Email and password input fields.
- Basic form validation.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of web pages |
| CSS3 | Styling and page layouts |
| Bootstrap 5 | Responsive design and UI components |
| JavaScript | Frontend form interactions and validation |

## Project Structure

```text
OPCP/
│
├── index.html          # Home page
├── results.html        # Product search results
├── product.html        # Product details and comparison
├── login.html          # User login page
├── signup.html         # User registration page
│
├── css/
│   └── styles.css      # Shared stylesheet
│
├── images/
│   └── galaxy-s24.png  # Product image
│
└── README.md           # Project documentation
```

## Getting Started

You can run the project locally without installing any additional software.

### 1. Clone the Repository

```bash
git clone https://github.com/dhairya-gif/OPCP.git
```

### 2. Navigate to the Project Directory

```bash
cd OPCP
```

### 3. Run the Project

Open `index.html` in your preferred web browser.

Alternatively, you can use the Live Server extension in Visual Studio Code for local development.

## Current Project Status

OPCP is currently a frontend demonstration.

- Product information and prices are sample data.
- Retailer offers and delivery information are placeholders.
- Search and category pages demonstrate the intended navigation and interface.
- Login and sign-up pages demonstrate the authentication interface.
- No database or backend has been integrated yet.
- Actual product fetching, price comparison, and user authentication are not implemented as complete services.

## Future Improvements

The project can be extended with the following features:

1. **Backend Integration:** Develop a backend to manage products, users, and retailer information.
2. **Database Integration:** Store product details, pricing information, and user accounts.
3. **Live Price Comparison:** Retrieve and compare updated product prices from supported retailers.
4. **User Authentication:** Implement secure registration and login functionality.
5. **Price History:** Allow users to track changes in product prices over time.
6. **Price Alerts:** Notify users when a product reaches their preferred price.
7. **Advanced Search:** Add filters for price range, brand, specifications, and categories.

## Project Goal

The long-term vision of OPCP is to build a centralized platform that makes product price comparison simpler, more transparent, and more convenient for online shoppers.

---

**Project:** OPCP – Online Price Comparison Platform  
**Repository:** https://github.com/dhairya-gif/OPCP