# Gangashree Jewellers — Premium static website

## Files
- `index.html` — storefront
- `admin.html` — local demo product/order manager

## GitHub Pages
Upload both files to the repository root, then enable Settings → Pages → Deploy from a branch → `main` → `/(root)`.

## Admin demo limitations
Open `/admin.html` on the same browser and origin as the storefront. Product changes are saved to that browser's localStorage and will appear on the storefront on that same browser. Orders are recorded only in that browser when a visitor clicks the WhatsApp enquiry button. This is NOT a secure or shared production admin panel. Customer orders from other devices do not sync. Do not put sensitive data here. For real multi-user administration, secure login, shared inventory and order management, connect a backend such as Firebase or Supabase and configure access rules.
