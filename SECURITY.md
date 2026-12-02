# Security policy

## Supported versions

Security fixes are made for the latest release only. They are published as a new release on npm and reach
users through the ioBroker repositories, so please update to the latest version before reporting.

## Reporting a vulnerability

Please do **not** open a public issue for a security problem.

Report it privately through GitHub instead:
[Report a vulnerability](https://github.com/ioBroker/ioBroker.screensaver/security/advisories/new)
(tab "Security" of this repository → "Report a vulnerability").

Please include:

- the version of the adapter and of js-controller,
- what an attacker can do and under which conditions (for example: only from the local network, only with an
  ioBroker login),
- the steps to reproduce it, or a proof of concept,
- if you have one, a suggestion how to fix it.

We confirm the report within 7 days, keep you informed in the advisory while we work on it, and publish the
advisory together with the release that fixes the problem. If you like, you are named as the reporter.

## Scope

Reports about everything in this repository are welcome, in particular:

- the backend of the adapter (albums, picture cache, the `sendTo` commands),
- the connection to Google Photos (sign-in, storage of the token, the cached copies of the photos),
- the Immich container set up by the adapter (`docker-compose.yaml`) and the API key it creates,
- the widgets for vis-2 and the web components.

Problems of the sign-in service of ioBroker (`oauth2.iobroker.in`) that the Google Photos connection uses may be
reported here as well; they are forwarded.

Not in scope here, please report them to their own projects: ioBroker itself (js-controller, admin, web),
[Immich](https://github.com/immich-app/immich/security) and Google.
