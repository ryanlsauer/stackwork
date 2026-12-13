# Stackwork

A personal career toolkit that runs entirely in your browser:

- **Block library**: write each experience and bullet once, tag bullets with skills, and get feedback on weak bullets.
- **Resumes and academic CVs**: education with Latin honors and GPA, research and teaching experience, publications and presentations as formatted citations, and awards and grants. Make your own sections (like "Relevant experience" and "Additional experience"), drag entries between them, reorder sections and bullets, and fine-tune text size, line spacing and margins. Includes an Ivy League–style layout, six typefaces, Save as PDF, and a Word file download.
- **Tailor to a job**: paste a job description to see which keywords your resume covers and which blocks in your library would fill the gaps.
- **Applications**: track every job from Saved to Offer, with follow-up reminders, calendar files and email drafts. Jobs at the Offer stage flow straight into **Compare offers**, which handles salaried and hourly pay.
- **Interview prep**: STAR story bank, question bank and a timed practice mode.

Without any setup, your data is saved in your browser on the device you use. Optionally, you can turn on **accounts with Firebase** (free, about 20 minutes) so you sign in with Google, your data follows you to every device, and other people can have their own private accounts. See [Turn on accounts with Firebase](#turn-on-accounts-with-firebase).

---

## Put it online with GitHub Pages (about 10 minutes, no coding)

### 1. Create a GitHub account
Go to <https://github.com/signup> and sign up. A free account is all you need.

### 2. Create a repository
1. Click the **+** in the top-right corner, then **New repository**.
2. Name it something like `stackwork`. The name becomes part of your web address.
3. Set it to **Public**. Free accounts can only publish Pages from public repositories. Only the app's code is public. Your resume data never leaves your browser and is never stored in the repository.
4. Leave everything else as it is and click **Create repository**.

### 3. Upload the files
1. On the new repository page, click **uploading an existing file**. If you don't see it, use **Add file → Upload files**.
2. Unzip `stackwork-github.zip` on your computer. Drag in **everything inside the folder**: `index.html`, `config.js`, `firestore.rules`, `README.md`, `manifest.webmanifest`, `.nojekyll`, and the `icons` folder.
   - `.nojekyll` is a hidden file. On a Mac, press **Cmd + Shift + .** in Finder to show it. On Windows, turn on **View → Hidden items**. If you skip it, the site still works.
3. Scroll down and click **Commit changes**.

`index.html` must be at the top level of the repository, not inside a subfolder.

### 4. Turn on GitHub Pages
1. In the repository, go to **Settings → Pages** (in the left sidebar).
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
4. Wait a minute or two, then refresh the page. A box appears that says **Your site is live at** with your address. It looks like this:

   `https://YOUR-USERNAME.github.io/stackwork/`

Bookmark that address.

### 5. First launch
Enter your name, then choose **Start with a blank library**, or look around with sample content first. You can clear the sample content at any time from the banner on the home screen.

Suggested order: add your contact details under **Blocks → Profile & certifications**, add your experiences and bullets, then open the **Builder**.

---

## Turn on accounts with Firebase
This lets you sign in with Google, keeps your data in your account, and syncs it across devices. Other people can sign in too, and each person sees only their own data. It's free and takes about 20 minutes. Do the steps in order. Each one says what you should see when it worked.

**Before you start:** your site should already be live on GitHub Pages (the steps above). Write down its address, for example `https://ryancarter.github.io/stackwork/`. You'll need the middle part, `ryancarter.github.io`, in step 3.

### Step 1. Create a Firebase project
1. Go to <https://console.firebase.google.com> and sign in with your Google account.
2. Click **Create a project** (it may say **Add project** or **Get started by setting up a Firebase project**).
3. Name it `stackwork` and click **Continue**.
4. If it asks about Gemini or AI assistance, you can turn that off. It isn't needed.
5. When it asks about **Google Analytics**, switch it **off**. It isn't needed.
6. Click **Create project**. Wait for "Your new project is ready," then click **Continue**.

✅ You're on your project's home page, called **Project Overview**.

Stay on the free **Spark** plan. If Firebase ever suggests upgrading to Blaze, you don't need to. On Spark it can never charge you.

### Step 2. Register the website
1. On the Project Overview page, find the round icons under "Get started by adding Firebase to your app." Click the one that looks like **`</>`** (Web). If you don't see it, click **+ Add app** and choose **Web**.
2. For **App nickname**, type `Stackwork website`.
3. Leave **Also set up Firebase Hosting** unchecked.
4. Click **Register app**.
5. You'll see a box of code containing `const firebaseConfig = {` followed by lines like `apiKey: "AIza..."`. **Keep this page open.** You'll copy from it in step 6. (If you lose it, step 6 shows how to find it again.)
6. Click **Continue to console**.

### Step 3. Turn on sign-in
1. In the left menu, click **Authentication**. It may be inside a group called **Build** or **Security**. Click the group to expand it if needed.
2. Click **Get started**.
3. You're on the **Sign-in method** tab. Click **Google**.
4. Switch **Enable** on. Under **Support email for project**, choose your email. Click **Save**.
5. Click **Add new provider**, then **Email/Password**. Switch on the first toggle, **Email/Password**. Leave **Email link (passwordless sign-in)** off. Click **Save**.
6. Click the **Settings** tab at the top of the Authentication page, then **Authorized domains** on the left.
7. Click **Add domain**, type your GitHub Pages domain **without** `https://` and **without** anything after the `/`, for example `ryancarter.github.io`, and click **Add**.

✅ The Sign-in method tab shows Google and Email/Password as **Enabled**, and your `github.io` domain appears in the Authorized domains list.

### Step 4. Create the database
1. In the left menu, click **Firestore** (it may be called **Firestore Database** and sit inside **Databases & Storage** or **Build**).
2. Click **Create database**.
3. If it asks for an edition, choose **Standard edition**, then **Next**.
4. If it asks for a **Database ID**, leave it as `(default)`.
5. For **Location**, choose the one closest to you (for the US, `nam5 (United States)` is fine). This can't be changed later, but any choice works. Click **Next**.
6. Choose **Start in production mode** (not test mode). Click **Create**.

✅ After a moment you see an empty database page with tabs along the top: **Data**, **Rules**, **Indexes** and others.

### Step 5. Lock the database to each person's own data
1. On the Firestore page, click the **Rules** tab.
2. Click in the editor, select everything (Ctrl+A on Windows, Cmd+A on Mac), and delete it.
3. Open `firestore.rules` from this repository (click it on GitHub), copy all of it, and paste it into the editor.
4. Click **Publish**.

✅ The editor shows your new rules, and the page shows a "last published" time of just now.

Skipping this step is the most common reason saving fails. If Stackwork later says "Firebase refused to save," come back here.

### Step 6. Connect your site (config.js)
1. Go to your repository on GitHub and click **`config.js`**, then the **pencil icon** (Edit this file).
2. Go back to the Firebase code from step 2. If you closed it, click the **gear icon** next to **Project Overview**, choose **Project settings**, scroll down to **Your apps**, and select **Config** (instead of npm or CDN) to see it again.
3. In `config.js`, replace each `PASTE_..._HERE` with the matching value from Firebase. Copy **only the part between the quote marks**, and keep the quote marks and commas. When you're done it looks like this (with your own values):
   ```js
   window.STACKWORK_FIREBASE = {
     apiKey: "AIzaSyB1x2y3z4...",
     authDomain: "stackwork-1a2b3.firebaseapp.com",
     projectId: "stackwork-1a2b3",
     storageBucket: "stackwork-1a2b3.firebasestorage.app",
     messagingSenderId: "123456789012",
     appId: "1:123456789012:web:abc123def456"
   };
   ```
   Don't paste lines that start with `import` or `<script>` into this file.
4. Click **Commit changes…**, then **Commit changes** again.

The apiKey is meant to be public. It identifies your project; it doesn't unlock it. The rules from step 5 are what protect the data.

### Step 7. Sign in
1. Wait 1–2 minutes for GitHub to publish, then open your site and refresh the page.
2. Go to **Settings**. The **Account** box should say **Sign in**. If it says config.js has a typo or is missing something, it tells you which part, so fix that in step 6.
3. Click **Continue with Google** and choose your account in the window that opens.

✅ The bottom of the sidebar says **Synced to your account**. In Firebase, open **Firestore → Data** and you'll see a `users` collection with one document. That's you.

### How syncing works
- Every change still saves instantly in the browser, then uploads to your account a couple of seconds after you stop typing.
- When you come back to the tab, or open the site on another device and sign in, it loads your latest version.
- If two devices changed things at the same time, Stackwork asks which version to keep. The other version is saved under **Settings → Earlier versions**, so nothing is thrown away silently.
- Signing out removes your data from that browser (useful on shared computers). It stays in your account and comes back when you sign in.

### Letting other people use it
Anyone with your site's address can sign in, and each person sees only their own data. As the owner of the Firebase project, you could technically see everyone's data in the Firebase console, so tell people that. To stop new people from signing in, go to **Authentication → Settings → User actions** and turn off **Enable create (sign-up)**. Google sign-in may need extra steps beyond that, so check Firebase's documentation if you need to fully lock it down.

### Setup troubleshooting
| Stackwork says | Fix |
| --- | --- |
| Accounts aren't switched on for this site yet | `config.js` still has `PASTE_..._HERE` values, or you haven't uploaded it. See step 6. |
| config.js has a typo | Usually a missing quote mark or comma. Compare yours with the example in step 6. |
| Firebase doesn't recognize this site yet | Add your `github.io` domain under Authorized domains (step 3, items 6–7). |
| That sign-in method isn't switched on | Enable Google and Email/Password (step 3). |
| Firebase refused to save | Publish the rules (step 5). |
| The Firestore database hasn't been created yet | Do step 4. |
| Your browser blocked the Google sign-in window | Allow pop-ups for your site in the browser's address bar, then click Continue with Google again. |

## Sharing a resume for feedback
In the builder, click **Share** to get a private link to one version. Anyone with the link can read it and comment on any line, without an account. Their comments show up under **Share** in the builder, where you can jump to each line and mark comments resolved.

Sharing needs accounts (the Firebase section above), plus updated security rules. **If you set up Firebase before sharing existed, update your rules once:**
1. In Firebase, open **Firestore**, then the **Rules** tab.
2. Select everything in the editor and delete it.
3. Open `firestore.rules` from this repository, copy all of it, paste it in, and click **Publish**.

If Stackwork says "Firebase refused" when you share, the rules haven't been updated yet.

## Keyboard shortcuts
Press **?** anywhere to see them all. The most useful: **Ctrl K** (or **⌘K** on a Mac) searches everything, **/** searches the current page, **N** adds something new on the current page, and **[** collapses the sidebar.

## Health check
**Settings → Help and health check → Run health check** tests formatting, citations, tax estimates and more. It also runs by itself the first time a new version loads. If something fails, a banner says so. Your data is never touched by it.

## Saving your resume as a PDF
In the Builder, click **Save as PDF**. In the print dialog:
- Set **Destination** to **Save as PDF**.
- Turn **Headers and footers** off.
- Leave **Margins** on **Default**. Stackwork sets the page margins itself.
- Turn on **Background graphics** if you use the Sidebar layout.

Chrome and Edge give the most accurate results, and they're the only browsers that print the name and page number on CV pages 2 and up. The resume typefaces were chosen because they embed cleanly in PDFs, so files stay small (typically under 100 KB) and their text stays selectable, which applicant tracking systems need. If an employer asks for Word, use **Word file** in the Builder. It opens in Microsoft Word and Google Docs.

## Your data: read this once
If you've turned on accounts, your data is also in your account, and the backups below are an extra safety net. Without accounts, Stackwork saves every change in your browser as you type. Browser storage is reliable day to day, but it is **not** a guarantee: it disappears if you clear your browsing data, and Safari deletes it for sites you haven't opened in 7 days (unless you add the site to your Home Screen or Dock). Data is also per browser, per device, so your laptop and phone each keep their own copy.

Stackwork gives you three layers of protection. Open **Settings → Keep your data safe** to see their status.

1. **Automatic file backup (best).** In Chrome or Edge on a computer, click **Choose a file** and save `stackwork-data.json` into a folder that syncs to iCloud Drive, OneDrive, Dropbox or Google Drive. Every change is then written to that file, which your cloud service keeps safe. After restarting the browser, click **Reconnect** once when asked.
2. **Download backup.** Works in every browser. The home screen reminds you if it has been a week. Keep the files somewhere synced.
3. **Earlier versions.** A copy is kept every 10 minutes while you work, up to 15, so you can undo a big mistake from **Settings**.

To move to another device, or recover after browser data is cleared, open **Settings → Restore** and choose your latest backup or your `stackwork-data.json` file.

## Add it to your phone's home screen
Open your site's address on your phone:
- **iPhone (Safari):** tap Share, then **Add to Home Screen**.
- **Android (Chrome):** tap the menu, then **Add to Home screen** or **Install app**.

## Updating the app later
When you get a new version of `index.html`, replace only that file. Don't replace `config.js` once you've filled it in, because it holds your Firebase settings. Go to the repository, click `index.html`, then the pencil icon. Alternatively, use **Add file → Upload files** and upload the new file, which replaces the old one. Commit, wait a minute, and refresh your site. Your saved data is not affected, because it lives in your browser, not in the file.

## Optional
- **Custom domain:** in **Settings → Pages → Custom domain**, enter a domain you own and follow GitHub's DNS instructions.
- **Using git instead of the website:**
  ```bash
  git clone https://github.com/YOUR-USERNAME/stackwork.git
  cd stackwork
  # copy the files in, then:
  git add -A
  git commit -m "Add Stackwork"
  git push
  ```
- **Fonts** load from Google Fonts. Without an internet connection the app still works, but it falls back to system fonts.

## Troubleshooting
| Problem | Fix |
| --- | --- |
| The site shows a 404 page | Wait 2–3 minutes after turning on Pages. Check that `index.html` is at the top level of the repository, not in a folder. |
| The site shows this README instead of the app | `index.html` is missing or misnamed. It must be exactly `index.html`, in lowercase. |
| My data disappeared | You're on a different browser or device, in a private window, or browser data was cleared. Restore from your latest backup. |
| The PDF has a URL or date printed on it | Turn off **Headers and footers** in the print dialog. |
| The resume runs to two pages | The builder flags this. Turn off a few blocks, or set Spacing to Tight. |
| Account problems | See [Setup troubleshooting](#setup-troubleshooting) in the Firebase section. |
