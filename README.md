Mini E-Commerce Website (Front-End Project)
Project Overview

This is a mini e-commerce web application built using React that consumes a public e-commerce API (Fake Store API
). The project demonstrates the ability to structure a modern SPA (Single Page Application), fetch and manage remote data, implement shopping cart functionality, handle user interactions, and maintain global application state using Redux.

Features
1. Product Listing (/)

Displays all products in a responsive grid (image, title, price).

Search products by title and filter by category.

Shows loading indicators and handles fetch errors gracefully.

2. Product Detail (/product/:id)

Displays detailed product information: image(s), title, description, price, rating.

“Add to Cart” functionality with quantity selection (1–5).

3. Shopping Cart (/cart)

Lists added items with thumbnail, title, unit price, quantity selector (1–10), and subtotal.

Supports item removal and quantity updates.

Displays grand total and “Proceed to Checkout” button.

4. Checkout (/checkout)

Shows order summary with total items and total price.

Simple form with validation: Name, Email, Address.

“Place Order” clears the cart and shows confirmation.

5. Data Caching

Product lists and details are cached in localStorage to reduce redundant API calls.

6. State Management

Global state management using Redux Toolkit.

Handles cart state, product data, and UI state efficiently.

Project Structure
/src
  /components   # Reusable UI components (ProductCard, Navbar, Loader, etc.)
  /pages        # Page components (Home, ProductDetail, Cart, Checkout)
  /redux        # Redux store and slices
  /hooks        # Custom React hooks
  /services     # API calls
  /utils        # Helper functions
  /router       # App routing

Tech Stack

Frontend: React, React Router, Redux Toolkit

API: Fake Store API

Styling: CSS Modules / Tailwind CSS (or your choice)

State Management: Redux

Package Manager: npm

Setup & Running Locally

Clone the repository:

git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>


Install dependencies:

npm install


Run the development server:

npm run dev


Open your browser and navigate to: http://localhost:5173/

Bonus / Future Enhancements

Dark mode toggle

Persist cart across sessions

Product sorting by price/rating

Payment integration simulation
