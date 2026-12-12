# Stackwork

A personal career toolkit that runs entirely in your browser:

- **Block library**: write each experience and bullet once, tag bullets with skills, and get feedback on weak bullets.
- **Resume builder**: switch blocks on and off to make a tailored version for each kind of role. Includes an Ivy League–style layout, five typefaces, and Save as PDF.
- **Tailor to a job**: paste a job description to see which keywords your resume covers and which blocks in your library would fill the gaps.
- **Applications board**: track every job from Saved to Offer, with follow-up reminders.
- **Offer comparison**: weigh pay, time off, flexibility, growth and more.
- **Interview prep**: STAR story bank, question bank and a timed practice mode.

There is no server, database or login. Your data is saved in your browser's local storage on the device you use.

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
2. Unzip `stackwork-github.zip` on your computer. Drag in **everything inside the folder**: `index.html`, `README.md`, `manifest.webmanifest`, `.nojekyll`, and the `icons` folder.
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

## Saving your resume as a PDF
In the Builder, click **Save as PDF**. In the print dialog:
- Set **Destination** to **Save as PDF**.
- Turn **Headers and footers** off.
- Set **Margins** to **None** or **Default**. The resume has its own margins built in.
- Turn on **Background graphics** if you use the Sidebar layout.

Chrome and Edge give the most accurate results.

## Your data: read this once
- Data is saved **per browser, per device**. Your laptop's Chrome and your phone's Safari each keep their own copy, and they don't sync.
- Use **Settings → Download backup** regularly, especially before clearing browser data.
- To move to another device, download a backup there and use **Settings → Restore**.
- Clearing your browser's site data, or using private or incognito windows, erases what's saved.

## Add it to your phone's home screen
Open your site's address on your phone:
- **iPhone (Safari):** tap Share, then **Add to Home Screen**.
- **Android (Chrome):** tap the menu, then **Add to Home screen** or **Install app**.

## Updating the app later
When you get a new version of `index.html`, go to the repository, click `index.html`, then the pencil icon. Alternatively, use **Add file → Upload files** and upload the new file, which replaces the old one. Commit, wait a minute, and refresh your site. Your saved data is not affected, because it lives in your browser, not in the file.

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
