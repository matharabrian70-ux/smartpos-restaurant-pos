# SMARTPOS — Savanna Bites Restaurant POS

A responsive restaurant POS website and VB.NET Windows Forms coursework application for Kenyatta University SCO 202, Project 20.

## Open the website

**[Launch SMARTPOS](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/)**

Direct pages: [Menu](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/menu.html) · [Basket](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/cart.html) · [Checkout](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/checkout.html)

The website's source and all required static assets live in `docs/`. GitHub Pages publishes that directory directly from the `main` branch. No rawcdn.githack or other third-party static host is used.

## Features
- Menu search, categories, favourites, product selection and quantity controls.
- Six-slide featured menu carousel with arrows, dots, timed rotation and touch swipe.
- Editable basket with item removal, quantity changes and promotion codes.
- `STUDENT5` (5%) and `SAVANNA10` (10%) promotions.
- Checkout, receipt generation and printing.
- Sample VAT at 16%, total and cash-change calculations.
- Responsive layouts for phones, tablets and desktops.

## Desktop VB.NET project
The `desktop-app/` folder contains the Windows Forms project. Open `desktop-app/SMARTPOS.sln` in Visual Studio 2022 with the .NET 10 SDK and Windows Desktop tools. Install Microsoft Edge WebView2 Runtime before running it.

The desktop project reads the same pages from `docs/` and copies them into its output as `ui/`. The VB.NET host receives WebView2 messages, validates product IDs, trusted prices, quantities, customer details and cash tender, calculates the sale and creates the receipt.

## Example transaction
Two Smoky Savanna Burgers at KSh 850 each and one Fresh Passion Juice at KSh 280:
- Subtotal: KSh 1,980.00
- STUDENT5 discount: KSh 99.00
- VAT at 16%: KSh 300.96
- Total: KSh 2,181.96
- Cash received: KSh 2,500.00
- Change: KSh 318.04

## Repository structure
- `docs/` — static website source published by GitHub Pages.
- `desktop-app/` — VB.NET Windows Forms source and user guides.
- `project-reports/` — editable Word report and PDF copy.

## Scope
This coursework version uses sample data and in-memory sales for the current desktop session. It does not connect to Render, Paystack, the production restaurant database, delivery services, rider or manager dashboards, or real M-Pesa/card payment processing. The VAT rate is a coursework calculation example, not statutory e-invoicing compliance.

## Coursework report downloads
- [Editable Word report](project-reports/SMARTPOS_CAT1_CAT2_Report_EDITABLE.docx)
- [PDF report](project-reports/SMARTPOS_CAT1_CAT2_Report_EDITABLE.pdf)

Complete the programme code, group number, full names and registration numbers on the title page before submission.

## GitHub Pages
GitHub Pages is configured to publish `main /docs` directly. Updates to files in `docs/` are published by GitHub Pages without a GitHub Actions runner.
