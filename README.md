# Dhruvi's birthday surprise

## Set her date of birth
1. Open `index.html`.
2. Find `const CORRECT_DOB = "YYYY-MM-DD";`
3. Replace it with her actual date in `YYYY-MM-DD` format, for example `2002-04-19`.
4. Save and commit the file.

## Publish with GitHub Pages
1. Push `index.html` to the root of your GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select your main branch and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish and share the website URL with Dhruvi.

The page plays a browser-generated Happy Birthday melody and then speaks the thank-you message. It is an animated webpage, not a prerecorded video. Audio starts after she presses the unlock button because browsers require a user interaction before playing sound.


## Birthday letter
After the birthday surprise unlocks, Dhruvi can tap the pink envelope to reveal a personal birthday letter. Edit the letter directly in `index.html` inside the `<article id="birthdayLetter">` section if you want to change the wording or signature.
