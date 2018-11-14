## Server → Client

```js
[ "ERR", error_message ]
```

Informs the client that an error occurred whilst processing the client's last message.

```js
[ "AFK_SET", is_afk ]
```

Informs the client that their AFK state has changed to `is_afk`.

```js
[ "RUSTLERS_SET", stream_id, rustler_count, afk_count ]
```

Informs the client of the current rustler and AFK counts for the stream with a given ID.

```js
"STREAM_BANNED"
```

Informs the client that their current stream is banned.

## Client → Server