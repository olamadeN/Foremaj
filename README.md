# FOREMAJ Nigeria Limited — Corporate Website

![Project preview](./public/website-preview.png)

A responsive corporate website developed for **FOREMAJ Nigeria Limited**, a Nigerian company specialising in the sourcing and export of agricultural and food products.

The website presents the company's offerings, communicates its services and provides prospective customers and partners with information on how to get in touch.

## Project Overview

The goal was to establish a professional online presence for FOREMAJ, making it easier for prospective customers to learn about the business, explore its product categories and find relevant contact information.

The website combines a clean, product-focused interface with straightforward navigation and responsive layouts.

## Key Features

- **Corporate homepage:** Introduces the company, its services and value proposition.
- **Product catalogue:** Showcases Nigerian food products, including spices, vegetables, palm oil, garri and other agricultural products.
- **Responsive design:** Layouts and navigation designed to accommodate different screen sizes.
- **Contact page:** Displays company contact information and an enquiry form interface.
- **Page navigation:** React Router handles navigation between the main website sections.
- **Animations:** Scroll-based animations using AOS.
- **Page metadata:** Titles and descriptions managed with React Helmet Async.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| React 18 | Component-based frontend development |
| JavaScript | Application functionality |
| HTML5 & CSS3 | Page structure and styling |
| Bootstrap / React Bootstrap | Responsive layouts and navigation |
| React Router | Client-side routing |
| AOS | Scroll animations |
| React Helmet Async | Page titles and metadata |
| Firebase Hosting | Hosting configuration |

## Project Structure

```text
src/
├── components/
│   ├── home.jsx
│   ├── products.jsx
│   ├── contact.jsx
│   ├── nav/
│   └── footer/
├── images/
├── App.js
├── App.css
└── index.js
```

## Running Locally

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/olamadeN/Foremaj.git
cd Foremaj
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

Open http://localhost:3000 in your browser.

To create a production build:

```bash
npm run build
```

## Implementation Notes

- Built as a client-side React application using reusable page and navigation components.
- The product catalogue is presented using locally defined content and images.
- The contact form is a frontend interface; no connected submission service is included in this repository.
- Firebase configuration is included for hosting the production build.

## Project Scope

This repository contains the frontend source code for the corporate website. It is primarily an informational business website rather than an e-commerce application with online ordering or payment processing.

## Developer

**Nissi Olamade**

[GitHub Profile](https://github.com/olamadeN)
