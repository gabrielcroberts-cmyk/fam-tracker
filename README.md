# FAM tracker: put it on her phone

The app is these six files. They hold no personal data: her chart lives only in the phone's browser storage.

## 1. Put the files online (free, once)

**Easiest: Netlify Drop (no account needed to try, free account to keep it)**
1. On a computer, unzip this folder.
2. Go to https://app.netlify.com/drop and drag the whole folder onto the page.
3. Make a free account when it asks, so the site stays up. You get an address like `https://something.netlify.app`.

**Or GitHub Pages**
1. Create a new repository on github.com and upload the six files (Add file > Upload files).
2. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
3. After a minute the address appears there, like `https://yourname.github.io/fam-tracker/`.

Either way, the code is public but her data is not: nothing she logs is ever sent to the site.

## 2. Install it on the Samsung phone

- **Chrome:** open the address, tap the menu (three dots) > **Add to home screen** > **Install**.
- **Samsung Internet:** open the address, tap the menu (three lines) > **Add page to** > **Home screen**.

It then opens full screen from its own icon and works with no signal (handy in the van).

## 3. Move the chart over

1. In the Claude version: Settings > **Save backup file** (or Copy backup text).
2. In the installed app: Settings > **Choose backup file** (or paste the text) > Restore.

## Keeping her data safe

- The data lives in the installed app's storage on that one phone. Uninstalling the app or clearing site data for that address erases it.
- The app asks the phone to protect its storage, and Settings shows whether that was granted.
- Back up every week or two: Settings > **Send backup to Drive or email**, or Save backup file. The app reminds you after 14 days.

## Updating the app later

Upload the new `index.html` to the same place (drag the folder onto Netlify again, or replace the file on GitHub). The phone picks it up the next time the app opens with a signal. Her data is untouched.
