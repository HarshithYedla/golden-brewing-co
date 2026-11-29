Golden Brewing Co. ordering preview

Run locally:
1. Open Terminal and change to this folder.
2. Run: python3 -m http.server 3000
3. Visit http://localhost:3000
4. Stop the server with Ctrl+C.

The menu can be searched and filtered. Guests can customize drinks, add or
remove items in their cart, and complete a simulated pickup checkout. Product
photography is loaded from Unsplash; emoji fallbacks appear if an image cannot
be loaded.

This is a front-end prototype, not a live ordering service. Orders are not
transmitted or saved, and no payment, account, SMS verification, or loyalty
system is connected. To accept real orders, connect the checkout flow to a
secure backend, point-of-sale or order-management integration, payment
provider, and the café's actual menu, hours, and pickup policies.
