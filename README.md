# FollowCheck

Compare your Instagram `following.json` and `followers_1.json` exports in the browser. One HTML file, no build step, no dependencies, no server, no login.

## Features

- Drag and drop (files or the unzipped folder) with content-based file detection
- Sample data to try it first
- KPI cards and a ratio breakdown bar
- Tabs for Don't follow back, Fans, Mutuals, Followers, Following and Whitelist
- Search, sort, pagination, hide `__deleted__` accounts
- Whitelist saved in `localStorage`
- Copy username, export the current list as CSV or TXT
- Dark and light mode, remembered

## Run

Open `index.html` in a current browser. To host it, push the repo to GitHub, then go to **Settings -> Pages -> Deploy from a branch**, and choose `main` and `/ (root)`.

## How to export your data

1. Go to More (3 lines) -> Settings -> Accounts Center -> Your information and permissions -> Export your information
2. Click Create export -> select IG Profile -> Export to device
3. Customize information: Followers and following
4. Date range: All time
5. Format: JSON
6. Click Start export and wait for the email/notification that your Meta information is ready to download (note the limited download window)

Menu names can differ slightly between app versions. Unzip the download and load the files from `connections/followers_and_following/`. If there are several `followers_N.json` files, load all of them, or some mutuals will show as not following back.

## Privacy

Files are read with the browser's File API and are never uploaded. A Content Security Policy in `index.html` blocks network requests from the page. `localStorage` holds only your whitelist and display preferences; the imported lists are gone when you close the tab.

Profile links open instagram.com only when you click them. Browser extensions can still read page content.

Never commit your own export to the repository. `.gitignore` excludes the usual file names as a safeguard.

## Limitations

- JSON exports only. HTML exports and ZIP files are not read.
- Comparison is by username, so a renamed account is treated as a new one.
- Meta can change the export format at any time.

Not affiliated with or endorsed by Instagram or Meta.

## License

MIT
