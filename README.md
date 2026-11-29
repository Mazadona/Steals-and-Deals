# Steals & Deals

A personal marketplace built for selling second-hand items to Canva colleagues. Browse products, enquire or buy via Slack DM, and manage inventory through a built-in admin panel.

**Live site:** https://mazadona.github.io/Steals-and-Deals/

---

## How it works

The site is a single `index.html` file with no backend or build step. Product statuses (Available, Reserved, Sold) are stored in Firebase Realtime Database and loaded on every page visit, so all visitors see live inventory state.

---

## Buyer flow

1. Buyer browses the shop and finds an item they like
2. They click **Enquire** (for questions) or **Buy** (to purchase)
3. A modal appears with a pre-written message — they copy it and are taken directly to a Slack DM with the seller
4. The seller and buyer agree on the details in Slack
5. The seller marks the item as **Reserved** in the admin panel
6. Once the item is handed over, the seller marks it as **Sold**

---

## Seller / Admin panel

Access the admin panel by appending `?admin=true` to the site URL:

```
https://mazadona.github.io/Steals-and-Deals/?admin=true
```

You sign in with Google. Only accounts listed under `admins` in the database can change anything; everyone else can only read. See "Adding another admin" below.

From the admin panel you can:

- Set any item to **Available**, **Reserved** or **Sold** (sold items stay on the site)
- Reserve an item for 24 hours (it shows as Available again once the time passes)
- Copy a pre-written Reserved message to send the buyer
- Copy a Sold notification message

---

## Admin sign in (one off setup)

Do these steps once in the [Firebase console](https://console.firebase.google.com/), project **steals-and-deals-f7545**:

1. **Turn on Google sign in:** Build > Authentication > Get started > Sign-in method > Google > Enable > Save.
2. **Allow the site's domain:** Authentication > Settings > Authorised domains > Add domain > `mazadona.github.io`.
3. **Copy the web app config:** Project settings (gear icon) > General > Your apps. If there is no web app, click the `</>` icon to add one (no hosting needed). Copy `apiKey` and `appId` into `FIREBASE_CONFIG` near the top of the `<script>` in `index.html`, then push. These values are public by design.
4. **Get your user id:** open `https://mazadona.github.io/Steals-and-Deals/?admin=true`, sign in, and press **Copy id**.
5. **Make yourself an admin:** Realtime Database > Data. Hover over the top line, click **+**, name it `admins` and add a child whose name is your user id and whose value is `true`. Click **Add**.
6. **Lock the database:** Realtime Database > Rules. Paste the contents of [`database.rules.json`](database.rules.json) and click **Publish**.
7. **Check it worked:** sign out, open the shop in a private window and confirm items still load. In the admin panel, signed in, change an item and change it back.

Until step 6 is done, the database still accepts writes from anyone.

## Adding another admin

1. The new admin opens `https://mazadona.github.io/Steals-and-Deals/?admin=true`, signs in with their Google account and presses **Copy id**. They will see "this account is not allowed to make changes" until step 2 is done.
2. In the Firebase console, Realtime Database > Data, open `admins`, click **+**, paste their user id as the name and `true` as the value, and click **Add**.
3. They reload the admin page and can now make changes.

To remove an admin, delete their line under `admins`. Nobody can add admins from the website; only the Firebase console can.

## Adding a new product

1. Copy the product images into `/shop/` (the same folder as `index.html`). Shrink each photo first so its longest side is about 1400 pixels (most phone photo editors can do this); full size phone photos make the page slow on mobile data
2. Open `index.html` and find the `products` array (around line 640)
3. Add a new entry following this pattern:

```javascript
{
  id: 25,                          // next sequential ID
  name: "Product Name",
  desc: "Short description here.",
  price: 50.00,
  origPrice: 100.00,               // set to null if no original price
  images: ["photo1.jpg", "photo2.jpg"],  // files must be in the /shop/ folder
  category: "home",                // electronics | fashion | home | sports | beauty | baby
  condition: "Like New",           // New | Like New | Good
  badge: "New",                    // optional. Items with origPrice get "Save X%" automatically
},
```

4. Save `index.html`
5. Push to GitHub:

```bash
cd path/to/Steals-and-Deals
git add index.html photo1.jpg photo2.jpg
git commit -m "Add new product: Product Name"
git push
```

The site updates automatically within 1–2 minutes.

---

## Updating an existing product

Open `index.html`, find the product by name in the `products` array, and edit the relevant fields (`price`, `desc`, `condition`, etc.). Then push:

```bash
git add index.html
git commit -m "Update product: Product Name"
git push
```

---

## Changing a product status manually (without admin panel)

You can change status directly in Firebase if needed:

- Go to [Firebase Console](https://console.firebase.google.com/) → **steals-and-deals-f7545** → Realtime Database
- Under `statuses`, set the product's ID key to `"available"`, `"reserved"`, or `"sold"`

---

## Config reference

All key settings are at the top of the `<script>` section in `index.html`:

| Constant | What it does |
|---|---|
| `FIREBASE_URL` | Firebase Realtime Database URL |
| `SLACK_DM_URL` | Deep link that opens Slack DM with the seller |
| `SELLER_NAME` | Seller's name shown in pre-written messages |
| `RESERVATION_HOURS` | How long a reservation lasts before auto-expiring |
| `FIREBASE_CONFIG` | Firebase web app config, used only for admin sign in |

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML, CSS, JavaScript (single file) |
| Hosting | GitHub Pages |
| Database | Firebase Realtime Database (REST API) |
| Admin sign in | Firebase Authentication (Google) |
| Messaging | Slack deep links |

---

## Firebase rules

The rules live in [`database.rules.json`](database.rules.json). Anyone can read item statuses and reservations; only user ids listed under `admins` can write, and nobody can change `admins` from the website. Paste them into the Firebase console when they change (see Admin sign in, step 5).

---

## Pickup & delivery

- **Pickup:** Waterloo NSW 2017. The exact meeting spot is shared once a time is agreed
- **Payment:** cash or PayID on pickup
