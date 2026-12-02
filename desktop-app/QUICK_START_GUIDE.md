# SMARTPOS Quick Start

## Public website
- [Launch SMARTPOS](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/)
- [Menu](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/menu.html)
- [Basket](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/cart.html)
- [Checkout](https://matharabrian70-ux.github.io/smartpos-restaurant-pos/checkout.html)

## Run the Windows desktop application
1. Install Visual Studio 2022, the .NET 10 SDK and Windows Desktop development tools.
2. Install Microsoft Edge WebView2 Runtime.
3. Open `desktop-app/SMARTPOS.sln`.
4. Restore NuGet packages, build Release and run from Visual Studio.

## Demonstrate
1. Select two Smoky Savanna Burgers and one Fresh Passion Juice.
2. Open the basket; change a quantity to show the recalculation.
3. Apply `STUDENT5`.
4. Enter a customer name and phone number at checkout.
5. Enter KSh 2,500 and complete the sale.
6. Show the receipt and KSh 318.04 change.
7. Repeat with KSh 1 cash to show insufficient-payment validation.
8. Start a new order.

Sample calculation: subtotal KSh 1,980.00; discount KSh 99.00; VAT KSh 300.96; total KSh 2,181.96; KSh 2,500 received; KSh 318.04 change.
