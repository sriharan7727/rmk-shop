# RMK Shop

A React + TypeScript + Tailwind CSS shopping app (Home, Shop, Wishlist, Product Details,
Cart, Account, About/Contact) modeled on the provided mockups.

## Run it in VS Code

1. Unzip this folder and open it in VS Code.
2. Open a terminal (Terminal → New Terminal) and run:
   ```
   npm install
   npm run dev
   ```
3. Open the printed local URL (usually http://localhost:5173) in your browser.

## Build for production

```
npm run build
npm run preview
```

## Project structure

```
src/
  components/   Shared UI (BottomNav, ProductCard, PageHeader)
  context/      ShopContext – cart & wishlist state
  data/         Product catalog + types
  pages/        Home, Shop, Wishlist, ProductDetail, Cart, Checkout, Account, About
```

## Contact details (edit in src/pages/About.tsx)

- Store: RMK Shop
- Owner: Sriharan
- Email: sriharanchintu@gmail.com
- Phone: +91 87781 89819
- Address: 11/5 TVK Street, Vallalar Nagar, Gudiyatham

## Admin login

Go to Account → Admin Login (or visit `/login` directly) and sign in with:

- Email: `sriharan@gmail.com`
- Password: `Sriharan123`

This unlocks `/admin`, a simple dashboard showing the product catalog, prices,
and what's currently in customers' carts. Credentials are hardcoded in
`src/context/AuthContext.tsx` — change them there if needed. This is a
front-end-only demo login (no backend/database), so it resets on page reload.

## Currency

All prices are shown in Indian Rupees (₹) using `src/utils/currency.ts`.
Update amounts in `src/data/products.ts` (`price` / `originalPrice`, plain
numbers in rupees) to change them.
