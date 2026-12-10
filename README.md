# LifeDrop

LifeDrop is a front-end prototype exploring how a community blood-donor directory could work. It is a single-page site with sample listings, search filters, donor-interest and blood-request forms, and a browser-only demo dashboard.

## Status: prototype only

LifeDrop is **not a real donor-matching, medical, or emergency service**. It has no backend, verified donor network, medical review, or emergency response. It does not contact donors or hospitals, and sample listings do not represent actual people or availability. For urgent needs, contact a hospital or licensed blood bank.

The prototype stores form data and demo account details in browser `localStorage`. The demo account flow is not secure authentication; passwords are stored in the browser. Use fictional test data only. Never enter real passwords, names, contact details, or medical information.

## Run locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Explore using fictional data only.

There is no build step or dependency installation. The page imports fonts from Google Fonts and falls back to system fonts if they are unavailable.

## What the prototype demonstrates

- Responsive pages for donor search, donor registration, and blood requests.
- Fictional sample listings and filters by blood group and location.
- Browser-only form storage and demo account screens.
- A demo admin review screen.

These are interface demonstrations. The app does not validate donor eligibility, confirm availability, establish medical compatibility, or send requests to anyone.

## Safety and privacy

Read [SECURITY.md](SECURITY.md) before reporting a security concern. Do not use this prototype with real personal, account, or health information. Do not post such information in issues, pull requests, or screenshots.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions that improve the prototype warning, privacy, accessibility, documentation, and usability are welcome.

## License

This project is licensed under the [MIT License](LICENSE). It allows reuse, modification, and distribution, provided the copyright and license notices are kept.
