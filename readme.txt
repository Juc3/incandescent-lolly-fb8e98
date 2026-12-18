LOCAL PULSE — iPHONE PWA BUILD

WHAT THIS BUILD DOES
- iPhone-first dashboard with a Home Screen app manifest and icons.
- Choose a location manually or use iPhone location permission.
- Save your location and radius preference on the device.
- Load hourly forecast information and active weather alerts from the U.S. National Weather Service.
- Filter the dashboard by All, Alerts, News, Government, Traffic and Public info.
- Cache the app shell so the interface can reopen after it has been loaded once.

IMPORTANT LIMITATIONS
- This is a Progressive Web App (PWA), not a signed iOS .ipa.
- It must be served from an HTTPS website to install reliably from Safari.
- The selected radius is currently a saved preference; the NWS alert endpoint is point-based and is not yet filtering alert polygons by that radius.
- News, government, traffic and general public-information source integrations are clearly marked as planned and are not falsely presented as live.
- Weather data depends on the public National Weather Service API and an internet connection.

INSTALL ON IPHONE (AFTER HTTPS HOSTING)
1. Open the hosted HTTPS address in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Enable Open as Web App if that option appears.
5. Tap Add. Launch Local Pulse from the new Home Screen icon.

HOSTING
Upload the contents of this folder (not just the ZIP) to an HTTPS static hosting provider. The host must serve index.html at the site root and preserve the folder structure. Once hosted, send the HTTPS address back here and we can test and refine it.

FILES
index.html               App interface
styles.css               iPhone-first design
app.js                   Location, weather, alerts and feed logic
manifest.webmanifest     Home Screen app metadata
sw.js                    Offline app-shell caching
icons/                   App icons
