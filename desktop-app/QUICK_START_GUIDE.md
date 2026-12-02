# SMARTPOS Quick Start

## Open the POS register
- [Launch SMARTPOS](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/)
- [Sales terminal](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/menu.html)
- [Current sale](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/cart.html)
- [Payment and receipt](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/checkout.html)

## Run the Windows desktop application
1. Install Visual Studio 2022, the .NET 10 SDK and Windows Desktop development tools.
2. Install Microsoft Edge WebView2 Runtime.
3. Open `desktop-app/SMARTPOS.sln`.
4. Restore NuGet packages, build Release and run from Visual Studio.

## Demonstrate a sale
1. Select two Smoky Savanna Burgers and one Fresh Passion Juice.
2. Review the current sale and apply `STUDENT5`.
3. Open payment and enter a customer name and phone number.
4. Enter KSh 2,500 and complete the sale.
5. Show the generated receipt and KSh 318.04 change.
6. Print / save the receipt as PDF or download the receipt file.
7. Start a new sale.
8. Repeat with KSh 1 cash to demonstrate insufficient-payment validation.

Sample calculation: subtotal KSh 1,980.00; discount KSh 99.00; VAT KSh 300.96; total KSh 2,181.96; KSh 2,500 received; KSh 318.04 change.
