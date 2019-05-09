Change Log:
## 1.1.0rw
- Most non-music features have been rewritten using discord.js and are show in the rewrite branch
(new features since d.io bot depreciated)
- Oof debt counter
- LastFM features: !lfm user / clear / search user / set user
- !lhelp now points to the homepage with command list
- !livestream points to our web player for Taylor streams
- !countdown calculates time remaining to important Taylor related things
- !wtyn - welcomes new users to the Taylor discord
- !ss - now depreciated used to display the last x number of secret songs from rep Tour
- !repss - DM's full list of reputation Stadium Tour secret songs
- !repsetlist - full reputation setlist
- !repguests - full reputation guest list
- !debut/taylorswift/beautifuleyes/fearless/speaknow/red/1989/reputation moved from Taylorbot to LWHB.
- return of table flipping
- new disconnect logging

-- No major updates are being made to the Discord.io code.

## 1.0.3.1 (local server changes no code changes)
- Migrated the server from LA to Buffalo in order to match our local discord region
- changed links to lhwb instead of redbot
- updated server
- enabled LetsEncrypt and the domain now uses https!
- Minor bug fixes

## 1.0.3
- Added restart command to coincide with switching to using PM2 for auto-restart after crashes
- Added version command to keep track of what version the bot is running
- Minor bug fixes

## 1.0.2
- Recent plays are now pulled from the database which feeds http://lhwb.tay.rocks/recent.php
- Recent plays have been stylized using embeds.
- Queue listing now uses stylized embeds.
- ~~Disconnects call stream.stopAudioFile(); to ensure the steam is closed. (will be updated to stream.stop() soon)~~
    - Due to bugs in the discord.io library calling stopAudioFile() after a disconnect causes crashes, updated to instead not automatically play music again after the first launch, bot seems to continue playing music upon reconnecting to discord.

## 1.0.1
- Commands only work in #bots except for mods who can use them anywhere.
- Fuzzy Search was re-added to fix minor typos, it has also had the sensitivity reduced to avoid suspect corrections
- Users must be in Red to queue songs.
- !current displays the Song Title, Album, and Album Art.
- Recent play are now tracked on http://lhwb.tay.rocks/recent.php

## 1.0
- Bot updated to use latest version of discord.io