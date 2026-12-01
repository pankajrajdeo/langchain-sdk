---
title: "langsmith/smith-api/custom-apps"
description: "Index of 5 pages and 0 subdirectories under langsmith/smith-api/custom-apps."
category: "index"
tags: [index, langsmith, smith-api, custom-apps]
---

# langsmith/smith-api/custom-apps

5 pages here.

## Files

- [Create a custom app](create-a-custom-app.md) - Creates a custom app from an uploaded file bundle. The entrypoint must be one of the uploaded files. A name already used by another app in the workspace is refused with 409. On a plan limited to one...
- [Delete a custom app](delete-a-custom-app.md) - Deletes a custom app and its files, and removes it from any annotation queue that uses it. Deleting is idempotent: an app that is already deleted, or doesn't exist in this workspace, also returns 204.
- [Get a custom app](get-a-custom-app.md) - Returns a custom app without its files. Pass include_files=true to also return them; a bundle can be up to 5 MiB.
- [List custom apps](list-custom-apps.md) - Lists the workspace's own custom apps and the apps shared with its whole organization, newest first. Items never include files; get an app with include_files=true to read them.
- [Update a custom app](update-a-custom-app.md) - Renames an app, changes its entrypoint, or publishes a new bundle. Sending files replaces the whole bundle: the new version goes live for every viewer at once, and the previous version is not kept. A...
