Change Log:

#1.0.2
- Recent plays are now pulled from the database which feeds http://redbot.tay.rocks/recent.php
- Recent plays have been stylized using embeds.
- Queue listing now uses stylized embeds.
- ~~Disconnects call stream.stopAudioFile(); to ensure the steam is closed. (will be updated to stream.stop() soon)~~
    - Due to bugs in the discord.io library calling stopAudioFile() after a disconnect causes crashes, updated to instead not automatically play music again after the first launch, bot seems to continue playing music upon reconnecting to discord.

#1.0.1
- Commands only work in #bots except for mods who can use them anywhere.
- Fuzzy Search was re-added to fix minor typos, it has also had the sensitivity reduced to avoid suspect corrections
- Users must be in Red to queue songs.
- !current displays the Song Title, Album, and Album Art.
- Recent play are now tracked on http://redbot.tay.rocks/recent.php

#1.0
- Bot updated to use latest version of discord.io