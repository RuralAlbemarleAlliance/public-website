# Rural Albemarle Alliance website

This project contains the static site published at https://ruralalbemarlealliance.github.io/public-website/ and a custom Publii theme scaffold. A separate local Publii site and five pages have been created; the homepage has been previewed, but the Publii site is not the published site.

## What is here

- `index.html` and the other HTML files: the original browser-viewable prototype and draft copy.
- `starter-content.txt`: draft text and links to copy into Publii's visual editors.
- `publii-theme/rural-albemarle/`: the editable source of the Publii theme.
- `rural-albemarle-theme.zip`: the installable theme package, generated from the theme source.

The theme uses an illustrative landscape, not a photograph of Albemarle County. It loads Google Fonts when online, with local font fallbacks.

## Set up Publii

1. Install [Publii](https://getpublii.com/download/) and create a site named Rural Albemarle Alliance.
2. In Publii's three-dot menu, open **Themes**, choose **Install theme**, and select `rural-albemarle-theme.zip`. Under **Site settings → Basic settings**, select the Rural Albemarle theme and save.
3. Create pages for Home, The issue, Resources, Get involved, and About using Publii's visual editor. The original prototype is a starting point for copy; review it and its links before publication. Select **Alliance homepage** under the Home page's **Other options → Page template** and publish the page in Publii.
4. In **Site settings → Advanced options → SEO**, enable **Set page as homepage** and select Home. Under **URLs**, enable pretty URLs and set the post prefix to `updates`. This gives the updates listing its own address.
5. In **Theme → Custom settings → Homepage**, edit the homepage headings, descriptions and values. Select the corresponding pages for **Get involved page**, **The issue page**, and **About page** to enable the homepage links. Edit the introduction itself in the Home page editor.
6. Under **Menus**, create and assign a main menu. Add links to the pages and an **Updates** item of type **Post Index Link**. Limit the menu depth to one level; assign a footer menu if desired. Menus are not created automatically.
7. Use **Preview site** to verify the homepage, navigation, pages and updates. Create and publish a test post to check the updates listing, then remove it or make it a draft before launch.

Use Publii's **Pages** editor for resources and informational pages, and **Posts** for updates. Preview changes, then use **Sync your website** to publish them. Changes saved in Publii do not go live until synced.

The Home page renders in Publii's local preview. The issue, Resources, Get involved, and About are saved but still need to be previewed. A Main menu has been created with The issue as its first item; add the remaining links and assign the menu to the theme. Homepage links and the updates listing also need configuration and testing. The installed site's theme and the theme source include a stylesheet fix; the separate theme library still contains the original version, so use the rebuilt package when installing the theme elsewhere. Some decorative labels and button text are part of the theme; page text, homepage headings and descriptions, and menus are editable in Publii.

## Email signup

The static Get involved page includes a MailerLite embedded form. Configure its fields, subscriber group, consent text, and double opt-in in MailerLite. Test the complete signup and confirmation flow on the deployment domain before inviting signups; CAPTCHA may not work in a local preview. The form requires JavaScript. Changes to this static page do not automatically update the separate Publii site; add and test the embed there too before publishing from Publii.

## Publishing and version control

The GitHub repository has a `published` branch and a `main` branch. Keep the theme source in the source branch. If publishing from Publii, use a **separate GitHub Pages branch** and configure Publii to sync to that branch; GitHub Pages must use the same branch. Publii can delete files outside its generated site when syncing to a branch root, so never select the source branch as its root destination. See [Publii's GitHub Pages guide](https://getpublii.com/docs/host-static-website-github-pages.html).

Before connecting `ruralalbemarlealliance.com`, check existing DNS records and follow GitHub's custom-domain instructions. Preserve unrelated records, especially any used for email. Publii's generated `CNAME` needs to be included in the published site; follow its GitHub Pages guide. Do not store access tokens or account credentials in Git.

Git history of the published files is **not** a backup of Publii's editable site data. Use Publii's backup feature regularly and store backups separately and securely; verify that a backup can be restored.

## Repackage the theme after changes

From PowerShell in this folder, with Python installed:

```powershell
Push-Location .\publii-theme
python -m zipfile -c ..\rural-albemarle-theme.zip rural-albemarle
Pop-Location
```

Reinstalling a theme can overwrite the site's existing theme copy. Back up the Publii site before updating the installed theme.
