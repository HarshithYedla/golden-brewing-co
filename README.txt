Golden Brewing Co. ordering preview

The kiosk uses a warm gold, espresso-brown, and near-black visual theme.

Run locally:
1. Open Terminal and change to this folder.
2. Run: python3 -m http.server 3000
3. Visit http://localhost:3000
4. Stop the server with Ctrl+C.

The menu can be searched and filtered. Guests can customize drinks, add or
remove items in their cart, sign in with a demo mobile number, earn or redeem
Beach Points, get a mood-and-temperature-based drink recommendation from the
Golden Hour Finder, add a suggested drink-and-bakery pairing in one tap, and
complete a simulated pickup checkout. The sample member
balance is 25 points; demo rewards earn 5 points per ₹100 spent and can be
redeemed up to 25% of the pre-tax subtotal. Checkout displays a demo 5% GST
line. Product photography is loaded from Unsplash; emoji fallbacks appear if
an image cannot be loaded.

This is a front-end prototype, not a live ordering service. Orders are not
transmitted or saved, and no payment, customer account, SMS verification, or
loyalty system is connected. Mobile numbers and points are held only in page
memory and are not verified or persisted. Confirm the applicable GST treatment
and rates with a tax professional before issuing real invoices. To accept
real orders, connect the checkout flow to a secure backend, point-of-sale or
order-management integration, payment provider, and the café's actual menu,
hours, and pickup policies.
