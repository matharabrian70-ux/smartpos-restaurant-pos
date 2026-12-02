# SMARTPOS source reuse and backend boundary

This coursework copy was transferred into the dedicated public repository `matharabrian70-ux/smartpos-restaurant-pos`.

## Retained
- Savanna Bites menu, photographs, category navigation and search.
- Featured menu and basket-special carousels.
- Basket quantity editing, item removal and promotion codes.
- Checkout, cash tender, calculated change and printable receipt.
- Responsive layouts for phones, tablets and desktops.

## Excluded
- Render API calls, production order creation and remote business settings.
- Paystack or other real payment processing.
- Delivery quotes, location services, rider assignment and order tracking.
- Manager Dashboard, Rider Dashboard and Platform Control Centre dependencies.

## VB.NET transaction authority
The Windows Forms host in `desktop-app/` stores the trusted in-memory product catalogue and prices. WebView2 sends structured messages; VB.NET validates product IDs, approved prices, quantities, customer information and cash received. It recomputes all totals. A successful sale is kept only in the current in-memory session.

The browser preview has a JavaScript fallback so it can be explored without the Windows desktop host. Do not describe browser fallback calculations as server-side validation.

## Static hosting
GitHub Pages serves the static website directly from `main /docs`. The desktop project file copies the same `docs/` content into the Windows app's output under `ui/`. No external CDN or deployment service is needed to host the public website.

## State and restoration
No database is used. Closing the Windows application clears the session's sales. When the coursework is finished, port approved improvements to the production platform separately; do not merge the coursework repository or its code indiscriminately into the live ordering platform.
