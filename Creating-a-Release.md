# Creating a release

Releases are created through the Github release interface. To make one go [here](https://github.com/DiamondLightSource/dodal/releases/new). Select `Choose a new tag` and type the version of the release. The release version should look like `{major}.{minor}.{patch}`. See [here](#Deciding-release-numbers) if you're unsure on what the release version should be.

Generate a set of release notes by pressing the "Generate Release Notes" button. Check through and confirm they do not omit anything important and make sense (to a user, not just a developer).

Click "Publish". This will create a release on `pypi` automatically and post to the `bluesky` slack channel. manually confirm that the `pypi` version has been updated (after all tests have run) and that slack is notified. 

### Deciding release numbers
Releases should obviously be versioned higher than the previous latest release. Otherwise you should follow this guide:
* **Major** - Changes that have the potential to break plans
* **Minor** - New features
* **Patch** - Bug fixes

