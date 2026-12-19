# SaltTrack – first working build

## Included
- New customer order with 11 fixed salt products
- Save & Next to delivery screen
- Delivery quantities selected with +/- controls and confirmed
- Partial deliveries remain pending
- Resume pending orders from Home or Pending
- Completed order history (last 30 days view)
- Delivery log per order
- Local browser storage and JSON backup/restore
- PWA manifest and service worker for offline app shell

## Important
This first build does not maintain stock balances. It records only ordered and delivered quantities.
Records are stored locally in the browser on the device. Export backups regularly.
For installable PWA and reliable offline caching, upload these files to an HTTPS static host (for example GitHub Pages). Then open the hosted URL in Chrome on Android and choose Install app / Add to Home screen.
A `file://` opened copy can be used for basic testing, but service-worker offline installation requires HTTPS (or localhost).
