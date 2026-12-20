# Submitting an app to Bugstore

You submit a signed package; the Bugstore organisation reviews it and, if it accepts, publishes it. You never need the organisation's key, and nobody else can update your app once it is in.

## Before you start

- Node 24 or newer, and git.
- An app that runs in the simulator. The [BugOS tools](https://github.com/bugstore-hq/bugos) explain how to write one.

## Steps

1. Fork this repository on GitHub.

2. Get the tools, and put your fork where they look for the catalogue.

   ```bash
   git clone https://github.com/bugstore-hq/bugos && cd bugos && npm install
   ```

   ```bash
   git clone https://github.com/<you>/catalogue bug-store/registry
   ```

3. Beside your app's `manifest.json`, add a `store.json` with a category and a release note.

   ```json
   { "category": "Tools", "changes": "First release." }
   ```

4. Submit. This builds the package, signs it with your developer key and writes `submissions/<app id>-<version>/` into your fork.

   ```bash
   node packages/cli/src/bin.ts submit path/to/your-app
   ```

5. Commit that one folder on a new branch, push, and open a pull request to `bugstore-hq/catalogue`.

   ```bash
   cd bug-store/registry && git checkout -b submit-my-app && git add submissions && git commit -m "Submit My App 1.0.0" && git push -u origin submit-my-app
   ```

## Your developer key

The tools create it on first use in `.bugos/dev-key.json`, inside the tools folder. It is how Bugstore knows an update comes from you: the first key to have an app accepted owns that app, and only that key can update it. Keep a copy somewhere safe and never commit it. If you lose it, you cannot update your app.

## What is checked automatically

Every pull request is checked within a minute or two. It fails if:

- it changes or adds anything other than new `submissions/<app id>-<version>/` folders holding `package.bug` and `submission.json`;
- the package is unsigned, damaged, or does not match what `submission.json` says;
- the app already belongs to another developer key;
- the version is not newer than the published one.

A passing check means the submission is well formed. A person at the organisation then reads what the app does and which permissions it asks for, and accepts or rejects it. To change a submission after a rejection, raise the version and submit again.

## For the organisation

After merging a submission's pull request:

```bash
git -C bug-store/registry pull
```

```bash
node packages/cli/src/bin.ts store review
```

```bash
node packages/cli/src/bin.ts store accept <app id>
```

```bash
git -C bug-store/registry add -A && git -C bug-store/registry commit -m "Publish <app> <version>" && git -C bug-store/registry push
```

Accepting needs the organisation's key in `.bugos/repo-key.json`. Phones see the new version a few minutes after the push.
