# Shift Mileage Logger

An n8n workflow that logs delivery-driver work miles automatically, using trip data from a [Bouncie](https://www.bouncie.com/) car tracker. No forms, no typing, no remembering.

I built this because I drive deliveries and kept forgetting to log my mileage for taxes. Now it runs by itself every morning.

## What it does

- **Runs every morning at 9 AM** and checks the day before.
- **Keeps only work driving.** A shift starts with the first trip that *leaves* the store and ends with the last trip that *returns* to it. The drive in, the drive home and personal errands are dropped automatically.
- **Logs each worked day** to an n8n Data Table: date, total miles, starting and ending odometer, number of runs, first departure and last return.
- **Skips days off.** No trips from the store means no row.
- **Catches up on missed days.** If the computer was off, the next run fills in every day since the last one logged (up to 7 days back, Bouncie's limit).
- **Never doubles up.** Each day is saved as an upsert keyed on the date, so running it twice updates the row instead of adding another.
- **Test mode.** Put a date in the "Test Date (optional)" node and run it by hand to log just that day.

## Example result

A real test shift: 9 trips that day, 6 of them work runs between 5:15 PM and 9:24 PM, **56.3 work miles**. The drive in, the drive home and a short morning trip were ignored.

## How it works

```
Every Morning 9 AM / Run Manually
  -> Test Date (optional)
  -> Get Last Saved Day        (Data Table)
  -> Build Day List            (which days need checking)
  -> Loop Over Days
       -> Shift Settings       (store location + radius)
       -> Get Vehicle          (Bouncie API)
       -> Get Day's Trips      (Bouncie API, 5 AM to 4 AM local)
       -> Keep Work Trips & Total Miles   (code)
       -> Worked This Day?
            yes -> Save Day to Log (upsert by date)
```

## Setup

You need a self-hosted or cloud n8n instance and a Bouncie device.

1. **Create a Bouncie developer app** at the Bouncie developer portal. Set the redirect URL to your n8n OAuth callback (for local n8n: `http://localhost:5678/rest/oauth2-credential/callback`).
2. **In n8n, add an OAuth2 API credential** with grant type *Authorization Code*, the authorization and access token URLs from your Bouncie app page, your client ID and secret, and authentication set to *Body*. Click *Connect* and approve your vehicle.
3. **Import** `shift-mileage-logger.json` into n8n.
4. **Pick your credential** on the *Get Vehicle* and *Get Day's Trips* nodes.
5. **Create a Data Table** named `Shift Mileage Log` with columns `date`, `miles`, `start_odometer`, `end_odometer`, `runs`, `first_out`, `last_back`, and select it in *Get Last Saved Day* and *Save Day to Log*.
6. **Set your store location** in *Shift Settings*: `storeLat`, `storeLon` (right-click the spot in Google Maps to copy them), and `storeRadiusMeters` (150 works well).
7. **Test** with a date you worked in *Test Date (optional)*, then clear it and activate the workflow.

The workflow's timezone is set to America/Chicago. Change it in workflow settings if you're elsewhere.

## Notes

- Mileage rules vary. Commuting miles usually aren't deductible, which is why the drive in and home are left out. Check with a tax pro for your situation.
- No keys, tokens or personal locations are included in this file.

## Roadmap

- Weekly and monthly mileage summary with an estimated deduction
- Logging cash tips alongside miles
