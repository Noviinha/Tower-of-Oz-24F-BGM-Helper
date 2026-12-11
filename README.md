# Tower of Oz 24F BGM Helper

Live: https://toz24f.yooa.workers.dev/

Helps you pick the right background music on the Tower of Oz 24th floor. Auto Detect listens to the track that's playing and names the town for you. Or use Manual Playback to play the songs yourself until you find the one that sounds the same.

For Auto Detect, desktop users on Chrome or Edge can pick up the game audio directly. On an iPad or iPhone, use the microphone instead, which works on iPad Safari.

The first time you open it, it downloads the tracks and saves them to your device, so it loads straight away after that.

Made by YooA.

## How it works

It is a single HTML file with no server. The tracks are downloaded in your browser from the DreamMS API and saved in your browser's storage. The sound you share (or the microphone) is analysed on your device and is never recorded or uploaded.

## Run it

Open `public/index.html` in Chrome or Edge. Computer-audio capture and the microphone both need a secure page, so the hosted link is the easiest way to use it on an iPad.

## Deploy to Cloudflare

The site is just the `public` folder, served as static files by a Cloudflare Worker (see `wrangler.jsonc`).

```
npx wrangler deploy
```

Or connect this repo in Cloudflare (Workers & Pages, then Import a repository) so every push updates the site.

## Licence

MIT. See `LICENSE`.
