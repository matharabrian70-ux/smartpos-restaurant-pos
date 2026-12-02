# SMARTPOS — Savanna Bites VB.NET Desktop POS

**Course:** SCO 202 — Event-Driven Programming  
**Assignment topic:** Project 20 — Smart Restaurant Point-of-Sale System  
**Desktop implementation:** VB.NET Windows Forms + Microsoft Edge WebView2

## Public website
- [Open SMARTPOS](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/)
- [Menu](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/menu.html)
- [Basket](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/cart.html)
- [Checkout](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/checkout.html)

## Source layout
- `desktop-app/SMARTPOS.sln` — Visual Studio solution.
- `desktop-app/desktop/` — VB.NET Windows Forms host and WebView2 project.
- `docs/` — local customer-facing pages, CSS, JavaScript and six food photographs. The Pages site is also served from this folder.
- `project-reports/` — editable DOCX and PDF coursework reports.

The VB.NET project file links to the sibling `docs/` website folder and copies its contents to the desktop app's output under `ui/`.

## Windows setup
1. Use Windows 10 or later.
2. Install Visual Studio 2022 with the .NET 10 SDK and Windows Desktop development tools.
3. Install Microsoft Edge WebView2 Runtime.
4. Open `desktop-app/SMARTPOS.sln` in Visual Studio.
5. Restore NuGet packages and build Release.
6. Run from Visual Studio or publish, then use `desktop-app/run-smartpos.bat`.

## Demonstration workflow
1. Browse the menu and choose a category or search for an item.
2. Tick product checkboxes, set quantities and use **Add to Order**.
3. Open the basket and change quantities or remove items.
4. Apply `STUDENT5` (5%) or `SAVANNA10` (10%).
5. Proceed to checkout and enter the customer's name and phone.
6. Enter cash received and click **COMPLETE SALE & GENERATE RECEIPT**.
7. Show the receipt, print it or start a new order.

## Example
Two Smoky Savanna Burgers (KSh 850 each) and one Fresh Passion Juice (KSh 280): subtotal KSh 1,980.00; STUDENT5 discount KSh 99.00; VAT KSh 300.96; total KSh 2,181.96; cash received KSh 2,500.00; change KSh 318.04.

The VAT rate is used as the coursework calculation example, not as a statutory invoice or tax-compliance service.

## Transaction architecture
The browser sends structured WebView2 messages to the VB.NET host. The host checks product IDs against its trusted in-memory menu and validates quantities, customer details and payment. It calculates the authoritative subtotal, discount, VAT and total. Insufficient cash returns a validation message; a valid cash sale creates an itemised receipt and is kept in the current in-memory session.

## Coursework scope
The static browser preview has a JavaScript fallback, but the Windows desktop application performs trusted sale validation and calculations in VB.NET. No production backend, database, Render, Paystack, delivery quoting or real M-Pesa/card payments are used. The session sales list is cleared when the desktop application closes.
