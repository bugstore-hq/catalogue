# Bugstore

The app catalogue for Bug, published by the Bugstore organisation.

- `repo/` is the catalogue phones read: `index.json`, its signature `index.sig.json`, and the app packages.
- `submissions/` holds every package a developer has submitted, with the organisation's decision.
- `developers.json` records which developer key owns which app.
- `org.json` is the organisation's public key. Bug is built with this key and refuses a catalogue signed by any other.

Developers do not publish here directly. They submit a signed package; the organisation reviews it and, if it accepts, publishes it into `repo/` under its own key.

To submit an app, see [SUBMITTING.md](SUBMITTING.md).
