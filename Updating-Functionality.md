A list of things to remember when updating some functionalities.

### Emotes

- in [chat-gui](https://github.com/MemeLabs/chat-gui/)
  1. make sure height is (max.) 32 pixel, and preferably width, too.
  2. add emote in fitting place [here](https://github.com/MemeLabs/chat-gui/tree/master/assets/emotes/)
  3. animated emotes only: should be in sprite-format (not gif), and fitting css animations have to be added e.g. [here](https://github.com/MemeLabs/chat-gui/blob/master/assets/chat/css/bbdgg.scss).
  4. Finally, add the emote-name (name of the file minus extension) [here](https://github.com/MemeLabs/chat-gui/blob/master/assets/emotes.json), and rebuild.

- in [Rustla2](https://github.com/MemeLabs/Rustla2/api)
  1. add emote name to `.env(.example)` variable `EMOTES` (used for username-emote similarity check)

### Streaming/Video Services

  - find out how to embed the stream with autoplay enabled.
  - follow by example: https://github.com/MemeLabs/Rustla2/pull/82/files
  - if the service has a custom chat, probably add it [here](https://github.com/MemeLabs/Rustla2/tree/master/src/util/supported-chats.js).
  - come up with a regex to extract relevant ids/names for this service:
    1. add it to modbot [here](https://github.com/MemeLabs/modbot/blob/1a1e72a5ed462513a41fd9c44ed0ec44d14491e7/commands.go#L356)
    2. (add it to the frontend [TODO](https://github.com/MemeLabs/Rustla2/issues/67))
  - for custom players: check if [CSP](https://github.com/MemeLabs/Rustla2/blob/master/config/nginx.txt) has to be adjusted  
  - Update the List below.

---

## Streaming Services

| Service | Auto-play | Chat | Embed | Online? | Viewers |
| --- | --- | --- | --- | --- | --- |
| AngelThump | ✅ | -- | ``bot`` | ✅ | ✅ |
| Facebook | ❌ | ❌ | ``bot`` | ❌ | ❌ |
| m3u8 (custom) | ❌ | -- | -- | ✅<sup>3</sup> | -- |
| Chaturbate | ✅ | ~<sup>1</sup> | ❌ | ~<sup>2</sup> | ❌ |
| Smashcast | ✅ | ❌ | ❌ | ❌ | ❌ |
| Twitch | ✅ | ✅ | ``bot`` | ✅ | ✅ |
| Twitch (VOD) | ✅ | [fixme](https://github.com/MemeLabs/Rustla2/issues/93) | ``bot`` | ✅<sup>4</sup> | ✅ |
| Ustream | ✅ | -- | ❌ | ❌ | ❌ |
| Vaughn | ✅ | ✅ | ❌ | ❌ | ❌ |
| YouTube | ✅ | [fixme](https://github.com/MemeLabs/Rustla2/issues/90) | ``bot`` | ~<sup>6</sup> | ~<sup>6</sup> |
| YouTube (playlist) | ✅ | -- | ❌ | ✅<sup>5</sup> | ❌ |

---

- 1: video embed contains both.
- 2: always hidden.
- 3: offline streams hidden?
- 4: always online.
- 5: always offline.
- 6: live-streams and normal videos are mixed... always online? Views of normal videos displayed.
- `--`: not applicable.
