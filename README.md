# fc-social-assets-2

Public host for First Concepts social media, served over GitHub Pages.

This exists because `fc-social-assets` grew past the ~1 GB GitHub Pages
publishing limit. Its Pages builds now fail instantly, so the site is frozen
on an older build and will not pick up new files. Files already on that site
still serve, so nothing there needs moving.

## Why Pages and not the raw endpoint

`raw.githubusercontent.com` serves `.mp4` as `application/octet-stream`.
Postpone cannot identify that, stores the file as an image, and the upload
then fails. Always use the Pages URL:

    https://alexp-ops.github.io/fc-social-assets-2/<path>

and check before scheduling:

    curl -sI "<url>" | grep -i content-type

## Keep it under 1 GB

That is what broke the last one. Keep this repo to what is currently in
rotation, and check the published size before adding anything large.
