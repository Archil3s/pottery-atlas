# Harvest Waitlist

Manage Marlborough berry and kamo kamo requests from the homepage. Select a crop and upload a photo, choose a unit and save its NZD price. Each request keeps its own unit and price.

Add customers individually or import a UTF-8 file with one name per line or columns name,quantity,price. Quote names containing commas. Imports append to the selected queue. Use Place order and Mark filled to record New Zealand dates. Edit to correct dates or quantities.

Data and photos stay in IndexedDB in the current browser profile. Anyone using that profile can view them. Use Backup and restore to download a private copy before clearing site data or switching devices. Restoring replaces all crops.

## Deployment

Run `npm install` and `npm run dev` locally. The existing Cloudflare Worker uses `npm run deploy` from the repository root and serves public/. The /waitlist path redirects to the homepage.
