# Interactive Jeopardy for PowerPoint Online

This is a PowerPoint **content add-in**. It is embedded directly on a slide (not in a side panel) and is intended for PowerPoint on the web.

## Included features

- Two 5×5 boards, five editable category labels, and 25 editable question/answer pairs per board.
- Board 1 points: **100, 200, 300, 500, 1000** from top to bottom.
- Board 2 points: **200, 400, 600, 1000, 2000** from top to bottom (double points).
- Four editable player names and automatic running scores.
- Award or deduct the question value for any one player, or choose **Nobody gets points**.
- Every scored/skipped question is automatically marked USED and greyed out.
- Undo last scoring/skip action and reset scores/used tiles without deleting question text.
- Game data is stored as a presentation-level PowerPoint tag, so it travels with the saved presentation. If opened outside PowerPoint, the page uses browser local storage as a preview fallback.

## Important hosting requirement

Office add-ins must load their HTML from a public HTTPS address to work in PowerPoint on the web. The manifest in this package is preconfigured for the GitHub Pages address `https://doodlefuzzy.github.io/jeopardy-online/`. You must first create and publish the public repository `Doodlefuzzy/jeopardy-online`; the address will only work after GitHub Pages has been enabled and published.

## Easiest hosting method: GitHub Pages

1. Sign in to GitHub as **Doodlefuzzy** and create a **public** repository named `jeopardy-online` (the repository URL should be `https://github.com/Doodlefuzzy/jeopardy-online`).
2. Upload `jeopardy.html` and the whole `assets` folder to the top level of that repository. (You do not need to upload this README or `manifest.xml` to make the game page work.)
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
4. Wait until GitHub Pages shows the published HTTPS address `https://doodlefuzzy.github.io/jeopardy-online/`. The manifest supplied in this package is already configured for that address, so you do not need to edit it.

## Add it to PowerPoint Online

1. Upload or open a presentation in OneDrive or SharePoint and open it in **PowerPoint for the web**.
2. On the ribbon, choose **Home → Add-ins** (or **Insert → Add-ins**, depending on the current ribbon layout).
3. Open **More Add-ins / Manage My Add-ins** and choose **Upload My Add-in**.
4. Select the edited `manifest.xml` file and upload it. If your organisation disables custom add-ins, an administrator may need to allow them.
5. Insert **Interactive Jeopardy Game** on the slide where you want the game to appear. Resize the embedded content add-in to cover the slide. It starts at a 16:9 size of 1000×562 and can be resized in PowerPoint.
6. Save the presentation. Start Slide Show from that slide. Click a value to open the question, reveal the answer, then choose a player's +/− button or Nobody gets points.

## Editing the game

- Click **Edit content** to edit category titles and question/answer text. Open a tile to edit its question and answer.
- Player names can be edited directly in the score cards.
- The first time the add-in runs in PowerPoint, it creates its game-state tag in the presentation. Subsequent changes save back to that presentation.
- Use **Undo** to reverse the latest score/skip action. Use **Reset game** to set all scores to zero and reopen every question while keeping your written content.

## Notes

- The game stores one shared state inside the presentation file. Keep the deck saved in OneDrive or SharePoint so PowerPoint can save the latest state. This is designed for one presenter/operator controlling the scoring; simultaneous scoring from multiple devices is not a synchronised multiplayer session.
- The normal browser preview of `jeopardy.html` uses that browser's local storage only. The in-PowerPoint version uses presentation tags.
- Microsoft documents PowerPoint content add-ins for PowerPoint on the web, and the PowerPoint JavaScript API supports presentation-level tags.
