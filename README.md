# Lucky Tails update log

The public update log site for Lucky Tails. Every update is one text file in the `_posts` folder. When you save a change on github.com, the site updates itself in about a minute.

## Write a new update

1. Open the `_posts` folder and click **Add file → Create new file**.
2. Name it `YEAR-MONTH-DAY-update-NUMBER.md`, for example `2027-01-15-update-3.md`. The last part becomes the link, so this one ends in `/updates/update-3/`. The date in the name is the date shown on the post.
3. Paste this at the top and fill it in:

   ```
   ---
   layout: post
   number: 3
   title: Winter Luck!
   subtitle: Lucky Tails Update 3, Winter Luck, is out now!
   ---

   A short intro to this update.

   ## New Pets

   ### 🥚 Winter Egg

   Say what it is and how to get it!
   One short line for each idea, with **key words** in bold.
   ```

4. Click **Commit changes**. Your update is live about a minute later, and it shows on the home page because it's the newest.

To keep a post hidden while you're still writing it, add `published: false` under `layout: post`. Change it to `published: true` (or delete the line) when you're ready.

## How to format the text

| You write | You get |
|---|---|
| `## New pets` | A big section heading. It's also added to the "In this update" list. |
| `### 🥚 Winter Egg` | A smaller heading for one item, with its description under it |
| `- Item` | A bullet point |
| `**Golden Pup**` | **Bold text** |
| `[our Discord](https://discord.gg/QCqFHqZEMq)` | A link |
| A new line | A new line on the page |
| An empty line | A bigger gap |

## Add pictures

1. Open `assets/images`, click **Add file → Upload files**, drag your picture in and commit.
2. In your post, write `![Caption text](/assets/images/your-picture.png)` on its own line. The caption shows under the picture.

To use a different banner at the top of one post, upload it the same way and add `banner: /assets/images/your-banner.png` under `subtitle:`. Without it, the post uses the default Lucky Tails banner.

## Change links or the site name

Edit `_config.yml`. Your game link, Discord, Roblox community, Twitter, name and tagline are all there.
