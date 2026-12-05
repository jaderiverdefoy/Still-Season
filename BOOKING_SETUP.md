# Booking email setup — Still Season

The website saves every booking enquiry in Sanity first, then forwards it to a
Google Apps Script web app that emails the team and (optionally) logs the row to
a Google Sheet. The script is ready at `scripts/google-apps-script/booking.gs`.

## Already prepared

- `NOTIFY_EMAIL` is set to `stillseason@defoy.in` in the script.
- `SHEET_ID` is blank so the script uses the spreadsheet it is bound to.
- `BOOKING_WEBHOOK_SECRET` has been generated and added to:
  - `.env.local` (local only, git-ignored)
  - Vercel → Production (Secret)
- `GOOGLE_APPS_SCRIPT_BOOKING_URL` is still empty until the web app is deployed.

## One-time Google setup

1. Create a Google Sheet named **Still Season — Bookings**.
2. In that sheet open **Extensions → Apps Script**.
3. Delete the placeholder `Code.gs` and paste the whole contents of
   `scripts/google-apps-script/booking.gs`.
4. Set `BOOKING_SECRET` in the script to the value of
   `BOOKING_WEBHOOK_SECRET` from `.env.local`:

   ```bash
   grep '^BOOKING_WEBHOOK_SECRET=' ~/Office/Still-Season/.env.local
   ```

   Do not commit that value to git; keep the copy in the Apps Script editor.
5. Run `setupBookingSheet` once from the Apps Script editor and authorise it.
6. Click **Deploy → New deployment → Web app**:
   - Description: `Booking form`
   - Execute as: `Me`
   - Who has access: `Anyone`
7. Deploy, authorise, and copy the Web app URL (it ends in `/exec`).

## Connect the URL

Add the URL to the local environment:

```bash
cd ~/Office/Still-Season
# paste the /exec URL after the =
# GOOGLE_APPS_SCRIPT_BOOKING_URL=https://script.google.com/macros/s/.../exec
```

Add it to Vercel Production:

```bash
cd ~/Office/Still-Season
npx vercel env add GOOGLE_APPS_SCRIPT_BOOKING_URL --environment production --type secret
npx vercel --prod
```

Then submit a test booking from `/contact` and confirm:

- the team email arrives at `stillseason@defoy.in`
- the guest acknowledgement arrives
- the row appears in the **Bookings** tab

## If the Google Sheet is not used

Set `LOG_TO_SHEET = false` in the Apps Script. The team email and guest
acknowledgement still work.
