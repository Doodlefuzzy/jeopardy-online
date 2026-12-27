# Doodlefuzzy Jeopardy — GitHub Pages

A standalone, browser-based Jeopardy game. No PowerPoint, add-in, server, build step, external library, or package manager is required.

## What's included

- Two 5×5 boards with five editable categories.
- Board 1 values from top to bottom: 100, 200, 300, 500, 1000.
- Board 2 values from top to bottom: 200, 400, 600, 1000, 2000.
- Four editable player names and automatically calculated scores.
- Question screen with a separate answer reveal.
- Award or deduct the current question's full point value for each player.
- "Nobody gets points" marks the question used without changing scores.
- Used questions automatically turn grey and cannot be selected again.
- Undo the most recent scoring/used-question action.
- Reset scores and used questions while keeping names and question text.
- Edit all category names, questions, and answers in the game.
- Export/import a JSON backup.
- Automatic save in the current browser using localStorage.
- Responsive layout and full-screen button.

## Publish on GitHub Pages

1. Sign in to GitHub as **Doodlefuzzy**.
2. Create a new **public** repository named `jeopardy-online`.
3. Upload `index.html` to the top level of the repository (not inside another folder).
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then Save.
7. Wait for GitHub Pages to publish. The site should be at:

   https://doodlefuzzy.github.io/jeopardy-online/

GitHub notes that the first publication or updates can take several minutes. See:
https://docs.github.com/en/pages/quickstart

## How to use

1. Open the published site.
2. Click **Edit game** to set category names, questions, and answers.
3. Rename the four players by editing their names above the board or in **Edit game → Player names**.
4. Choose a question tile. Click **Reveal answer** when ready.
5. Award or deduct the full point value for one of the four players, or choose **Nobody gets points**.
6. The question is marked as used and greyed out automatically.
7. Use **Undo** to reverse the last scoring/used-question action.

## Saving and sharing — important

This is a static GitHub Pages website. Scores, names, question content, and used-question status are automatically saved in the browser's local storage on the device/browser running the game.

- Use the **same browser on the same device** during the game.
- Use **Export** to download a JSON backup.
- Use **Import** on another device/browser to restore that backup.
- GitHub Pages does not synchronize a live game between multiple devices. To have multiple devices share one live score state, a separate real-time database/backend would be needed.
- The repository/site is public when using GitHub Free with a public repository. Do not put private information in the site or backup.

## Editing the source

You can edit `index.html` directly on GitHub: open the file, click the pencil icon, make changes, and commit. GitHub Pages republishes the site after the change is committed.
