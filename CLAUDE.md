# Lists app

This folder is for working on the user's Lists app. When they say "the app", "Lists" or "the grocery list", they mean this one.

- Title: Grocery list
- Link: https://claude.ai/artifact/Xck8sNzanLQ6Ywvyw2rPfD
- Artifact slug: f7efc669-8e05-4492-988b-dd9441a54ab8

## Where it lives

The app is a Claude artifact: one HTML page hosted on claude.ai. `index.html` in this folder is a copy of that page, kept for version history; the live page is the real one. Its lists, recipes and approved products are in the artifact's own database, not in the page.

## Making changes

- Read the live page with the claude-artifacts tools before each change. Don't work from an old copy.
- After publishing a change, save the new live page over `index.html` and commit it. Never commit the app's saved data.
- Update the existing artifact. Don't publish a new one, because the data and sharing belong to this one.
- The app is shared with other people and holds their real data. Published changes reach them, so don't add, change or delete saved data unless the user asks.

The money app, in `../money-app`, is a separate project.
