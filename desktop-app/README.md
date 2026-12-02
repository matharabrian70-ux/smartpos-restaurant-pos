# SMARTPOS — Savanna Bites VB.NET Desktop POS

**Course:** SCO 202 — Event-Driven Programming  
**Assignment topic:** Project 20 — Smart Restaurant Point-of-Sale System  
**Desktop implementation:** VB.NET Windows Forms + Microsoft Edge WebView2

## Open the POS register
- [Launch SMARTPOS](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/)
- [Sales terminal](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/menu.html)
- [Current sale](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/cart.html)
- [Payment and receipt](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/checkout.html)

## Source layout
- `desktop-app/SMARTPOS.sln` — Visual Studio solution.
- `desktop-app/desktop/` — VB.NET Windows Forms host and WebView2 project.
- `docs/` — cashier-facing register screens, CSS, JavaScript and six product photographs. GitHub Pages publishes this folder as the browser preview.
- `project-reports/` — editable DOCX and PDF coursework reports.

The VB.NET project links to the sibling `docs/` folder and copies its contents to the desktop app output under `ui/`.

## Windows setup
1. Use Windows 10 or later.
2. Install Visual Studio 2022 with the .NET 10 SDK and Windows Desktop development tools.
3. Install Microsoft Edge WebView2 Runtime.
4. Open `desktop-app/SMARTPOS.sln` in Visual Studio.
5. Restore NuGet packages and build Release.
6. Run from Visual Studio or publish, then use `desktop-app/run-smartpos.bat`.

## Demonstration workflow
1. Open the sales terminal and select a product category or search for an item.
2. Set quantities and add products to the current sale.
3. Review the sale, change quantities or remove items.
4. Apply `STUDENT5` (5%) or `SAVANNA10` (10%) when appropriate.
5. Proceed to payment and enter the customer's name and phone.
6. Enter cash received and select **COMPLETE SALE & GENERATE RECEIPT**.
7. Review the generated receipt, print it / save it as PDF, or download the receipt file.
8. Start a new sale.

## Example
Two Smoky Savanna Burgers (KSh 850 each) and one Fresh Passion Juice (KSh 280): subtotal KSh 1,980.00; STUDENT5 discount KSh 99.00; VAT KSh 300.96; total KSh 2,181.96; cash received KSh 2,500.00; change KSh 318.04.

The VAT rate is used as a coursework calculation example, not as a statutory invoice or tax-compliance service.

## Transaction architecture
The browser sends structured WebView2 messages to the VB.NET host. The host checks product IDs against its trusted in-memory catalogue and validates quantities, customer details and cash tender. It calculates the authoritative subtotal, discount, VAT and total. Insufficient cash returns a validation message; a valid cash sale creates an itemised receipt and is kept in the current in-memory session.

## Coursework scope
The browser preview uses a local JavaScript calculation fallback. The Windows desktop application performs trusted sale validation and calculations in VB.NET. No production backend, database, Render, Paystack, delivery quoting or real M-Pesa/card payments are used. The session sales list is cleared when the desktop application closes.
