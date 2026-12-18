# A sunflower for someone special

Anyone can type the name of their special person and get a link to a magical 3D sunflower made for them. The petals are glowing words saying "I like you" in 109 languages, and the page opens with "Dear <name>," and soft music.

## How it works
- `index.html` with no name shows the maker: type a name, tap **Grow their sunflower**, then **Copy link** or **Share**, or tap **Open it** to see it yourself.
- The link looks like `.../?to=Sadiya`. Whoever opens it sees "Dear Sadiya," and taps to open the blooming flower.
- Names in any language work (for example `?to=সাদিয়া`).

## Put it on GitHub Pages
1. Make a new repository and upload everything in this folder. Keep `index.html`, `music.mp3` and the `vendor` folder together.
2. Go to Settings → Pages → Build and deployment, and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. After a minute or so the site is at `https://<your-username>.github.io/<repo-name>/`.

Browsers only play sound after a tap, so the page opens with "tap to open". The speaker button turns the music on and off. To change the song, replace `music.mp3` with another mp3 of the same name.

## Files
- `index.html`: the maker and the flower page (animation, bloom, music)
- `music.mp3`: the song, trimmed to loop smoothly
- `vendor/`: three.js r128 (MIT license, see `vendor/three-LICENSE.txt`)
