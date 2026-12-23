# MasterMobile (retired site)

`mastermobilecleaning.com` forwards to [mastermobile.com](https://www.mastermobile.com). The product lives in `GoBoldlyForward/mastermobile-app`.

- `start.html` goes to `/start`. With `?paid=1` it shows a payment confirmation, because the old Stripe Payment Links return there.
- Every other page goes to `/for-detailers`.
- Keep `CNAME`: GitHub Pages needs it to serve the domain. Staging sites use `*.staging.mastermobilecleaning.com`, so keep the domain registered.
