<div align="center">

  <img src="header/Headerv2.png" width="800" alt="RoBeyond — Roblox browser extension">

  <h1>RoBeyond</h1>
  <p><strong>A better way to experience Roblox.</strong></p>
  <p>A browser extension that adds practical quality-of-life tools to the Roblox website and Creator Dashboard.</p>

  <p>
    <img src="https://img.shields.io/badge/version-0.21.0-5865F2?style=flat-square" alt="Version 0.21.0">
    <img src="https://img.shields.io/badge/status-in%20development-orange?style=flat-square" alt="In development">
  </p>

  <p>
    <a href="#what-is-robeyond">About</a> ·
    <a href="#features">Features</a> ·
    <a href="#privacy">Privacy</a> ·
    <a href="#development-status">Status</a> ·
    <a href="#community">Community</a>
  </p>

</div>

---

## What is RoBeyond?

**RoBeyond** is an independent browser extension project built to make the Roblox web experience more useful, convenient, and enjoyable.

It brings together tools for everyday players and creators in one place. Whether you're browsing experiences, joining friends, or managing creations, RoBeyond aims to make common tasks feel simpler.

RoBeyond is actively being developed. Features, availability, and behavior may change as the project evolves.

## Features

### Player tools

- **Server browsing:** Filter server listings and join selected servers more easily.
- **Server location details:** See an estimated location for supported servers while connecting.
- **Friends in servers:** Make it easier to see where friends are playing.
- **Pinned games:** Keep frequently visited experiences close at hand.
- **Experience details:** Access additional information, including subplaces and visit information.
- **Private notes:** Keep personal notes associated with supported Roblox pages.
- **Robux helper:** Quickly calculate approximate Robux values.
- **Cleaner pages:** Toggle selected interface elements to reduce clutter.
- **Copy-ID tools:** Copy useful Roblox IDs without digging through page details.

### Creator tools

- **Bulk Create:** Create and edit multiple game passes and developer products from the Creator Dashboard.
- **RoBeyond Analytics:** Explore available UGC sales and revenue data, compare performance across time periods, and view item details and favorites information.

Analytics relies on information Roblox makes available to your account. Some historical information, such as favorites over time, is built from snapshots RoBeyond records locally as you use the feature. Metrics and historical coverage can vary.

## Privacy

RoBeyond is designed to use your existing Roblox browser session. It does not require a separate RoBeyond account.

**RoBeyond does not operate a backend service for its core extension features.** Data used by the extension is handled in your browser or requested from the relevant service:

- **Roblox services:** Player tools and Creator Dashboard features make requests to Roblox to retrieve the information or perform the actions they need, using your existing browser session where required.
- **Local browser storage:** Settings, personal notes, and Analytics data are stored using Chrome's local extension storage. Analytics records the sale information needed for reports; buyer names are not saved.
- **Optional server-location learning:** If you enable **Learn data centers** in settings, RoBeyond can send your IP address and a Roblox server address to [ipwho.is](https://ipwho.is/) to look up an unknown server location. This feature is off by default.

RoBeyond is not designed to collect personal information for a RoBeyond-operated service. As with any browser extension, review the permissions requested by the version you install and only obtain RoBeyond from an official project distribution.

## Development status

RoBeyond is currently in active development.

| Item | Status |
| --- | --- |
| Current development version | `0.21.0 beta` |
| Project stage | In development |
| Player features | Under active development |
| Creator tools | Under active development |
| Public release | Not yet announced |
| Browser compatibility | Still being tested |
| Detailed documentation | Being prepared |

The development version is not a promise of release readiness. Installation instructions and release information will be provided when a public version is ready.

## Roadmap

Current areas of focus include:

- Continue refining and testing existing features.
- Improve consistency and usability across Roblox pages.
- Expand feature documentation and privacy information.
- Test browser compatibility and address browser-specific differences.
- Prepare a clear, reliable public release process.

This roadmap describes general areas of work, not guaranteed features or a release schedule.

## Credits

RoBeyond builds on the work of other projects and resources. Thank you to the developers and maintainers whose work helps make projects like this possible.

- [RoValra](https://github.com/NotValra/RoValra) — public data-center reference data used by the server-location feature.
- [flag-icons](https://github.com/lipis/flag-icons) — flag assets; see the included license in `icons/flags/LICENSE.txt`.

## Feedback and community

Have an idea, found a problem, or want to follow development?

- **Report a problem:** [Open an issue](https://github.com/PricelessRBX/RoBeyond/issues/new).
- **Join the community:** Use the Discord link below to share feedback and follow project updates.

When reporting an issue, include steps to reproduce it and relevant browser details. Please do not post passwords, session cookies, authentication tokens, or other private account information.

## Disclaimer

RoBeyond is an independent project and is **not affiliated with, endorsed by, or sponsored by Roblox Corporation**. Roblox is a trademark of Roblox Corporation. References to Roblox are for identification purposes only.

## Community

<div align="center">
  <a href="https://discord.com/invite/YQzKBynU3x">
    <img src="header/icons/discord-round.svg" width="56" height="56" alt="Join the RoBeyond Discord community">
  </a>
  <p><a href="https://discord.com/invite/YQzKBynU3x"><strong>Join the RoBeyond Discord</strong></a></p>
  <sub>Follow development, share feedback, and connect with the community.</sub>
</div>

---

<div align="center">
  <sub>Made with care for the Roblox community · RoBeyond</sub>
</div>
