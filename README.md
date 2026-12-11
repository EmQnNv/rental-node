# Rental driver check, Node liveness version

Matches the driver at handover to the booking photo. I put this together in JavaScript for Node liveness.

Quick selfie at the desk, one match call, and the keys get released or held.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

Not production code. Review the thresholds before you ship anything.
