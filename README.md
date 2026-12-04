# ARnetspeed Pro

Enigma2 plugin by ahmed riad: an internet speed test measured with fast.com. It gets a token from fast.com, takes the test servers fast.com hands out, and measures ping, jitter, download and upload against them. Square-corner black glass screen with a live smooth-ring gauge that follows the test phase (ping and jitter, download, upload), four result cards (Download, Upload, Ping, Jitter), the quality tier, the network name and four narrow key buttons with a colour dot.

Current version: 1.3 (ipk: `enigma2-plugin-extensions-arnetspeed_1.3_all.ipk`)

Speed: the gauge frames are built once, on a worker thread, and kept in `gauge_cache/` inside the plugin folder, so opening the screen never waits for image work. The card and button pixmaps are built once into `assets_v2/` (or `/tmp` when the plugin folder is read-only). A test runs on daemon threads; every socket is closed on each retry.

Keys: OK starts the test, GREEN opens the history, YELLOW clears the history, RED (the "خروج" button) leaves and cleans the RAM, EXIT stops a running test (the next EXIT leaves).

What it does:
- Download and upload run for 8 seconds each on fast.com servers. The first 1.5 seconds are not counted. The number is bytes moved divided by time, nothing else.
- Ping is the TCP connect time to the first fast.com server (median of 8). Jitter is the average change between neighbouring samples. It is not an ICMP ping.
- Quality tier: 4K UHD & GAMING (50 Mbps or more and ping 60 ms or less), 4K STREAMING (25+), FULL HD IPTV (10+), SD / HD READY (3+), OFFLINE. The limits are set in this plugin.
- Network: fast.com reports the AS number and the place of the connection, not the provider name, so that is what is shown.
- A value that could not be measured shows `--` and the status line says why. If fast.com cannot be reached the status says so and nothing else is measured.
- History is saved to `/etc/enigma2/arnetspeed_history.json` (date, download, upload, ping, network), the last 50 tests. The History screen shows the last 8, one block per test: date and network on top, the download figure as the hero, upload and ping beside it.
- Free RAM comes from `/proc/meminfo`. On exit the plugin syncs and drops the page cache.
- Runs on Python 2.7 and 3 and scales to the real screen size (720p and 1080p). The rest of the screen uses the image font; the history figures use Space Grotesk, shipped inside the plugin as `fonts/ARnsNum.ttf` and registered at start-up with addFont, so nothing has to be installed on the receiver.
- Update check: when the plugin opens it reads `version` from this repo in the background; if it is newer, a Yes/No message lists what is new and Yes installs it.

Install (telnet):

    wget -qO- https://raw.githubusercontent.com/ahmedriad90/ARnetspeed/main/install.sh | sh

The `version` file: line 1 is the version, line 2 is `md5=` of the ipk, and the lines that start with `- ` are shown as "What's new".
