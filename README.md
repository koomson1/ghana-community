# Ghanaian Community posts

The app downloads these files each time it opens.

| File | What it holds |
|---|---|
| `notices.json` | Announcements, parties and funerals |
| `listings.json` | Businesses, churches, health care and associations you add |
| `content.json` | The main directory that came with the app, and radio |
| `images` | Photos for announcements |
| `post.html` | The page you use to write posts and add listings |

## Set up once

1. Sign in at github.com as koomson1 and create a **public** repository named `ghana-community`.
2. Choose **Add file > Upload files**, add everything in this folder, and press **Commit changes**.
3. Open **Settings > Pages**. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
4. After a minute or two, open `https://koomson1.github.io/ghana-community/post.html` and bookmark it.
5. The app is already set to `https://koomson1.github.io/ghana-community/`. If you name the repository something else, change `githubPagesURL` in `AppConfig.swift`.

## Post an announcement

1. Open your bookmarked `post.html`, fill in the form, and press **Add to list**.
2. Press **Copy all posts**, then **Open GitHub**.
3. Select everything in the GitHub editor, paste, and press **Commit changes**.

To add photos, press **Choose photo** in the form. It saves a smaller copy to your Downloads and fills in the name. Upload that file to the `images` folder on GitHub before you paste the posts.

## Add a listing

1. Open `post.html` and choose **Listings**.
2. Choose Business, Church, Health care or Association, fill in the form, and press **Add to list**.
3. Press **Copy all listings**, then **Open GitHub**, paste over everything, and press **Commit changes**.

Once you have added listings, never upload `listings.json` from an older copy of this folder, because it would replace them. The same goes for `notices.json` and your posts.

## Good to know

People see changes the next time they open the app. GitHub Pages can take about ten minutes to show a change.

This repository is public, so anyone can read these files. Only you can change them. Never put a password, a GitHub token or private contact details here.
