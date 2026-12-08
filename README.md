\# Campus Laundry Service site



\## 1. Host on GitHub Pages

Create a repo, upload `index.html`, then Settings > Pages > Deploy from branch `main` / root.



\## 2. Backend (free, handles 100+ users at once)

1\. Create a Google Sheet.

2\. Extensions > Apps Script. Paste `Code.gs`. Save.

3\. Deploy > New deployment > Web app. Execute as: Me. Who has access: Anyone. Copy the URL.

4\. In `index.html` set `const SCRIPT\_URL = "that URL";`

5\. The sheet creates "Orders" and "Support" tabs. Change the `status` column to Collected, At vendor, Quality checked, Out for delivery, Delivered. Students see it on the Track page.



Without SCRIPT\_URL the site runs in demo mode (saved on the device only).

