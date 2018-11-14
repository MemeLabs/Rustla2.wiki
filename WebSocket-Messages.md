Note that `stream_id` here refers to the primary key of the stream in [the `streams` database table](https://github.com/MemeLabs/Rustla2/wiki/Database#streams).

## Server → Client

```js
[ "AFK_SET", is_afk ]
```

Informs the client that their AFK state has changed to `is_afk`.

```js
[ "ERR", error_message ]
```

Indicates that an error occurred whilst processing the client's last message.

```js
[ "RUSTLERS_SET", stream_id, rustler_count, afk_count ]
```

Informs the client of the current rustler and AFK counts for the stream with a given ID.

```js
"STREAM_BANNED"
```

Informs the client that their current stream is banned.

```js
[ "STREAM_GET", /* TODO */ ]
```

```js
[ "STREAM_SET", /* TODO */ ]
```

```js
[ "STREAMS_SET", /* TODO */ ]
```

## Client → Server

```js
[ "getStream", stream_id ]
```

Requests information from the server about the stream with ID `stream_id`.

```js
[ "setAfk", is_afk ]
```

Requests that the server update the client's AFK status to `is_afk`.

```js
[ "setStream", /* TODO */ ]
```

Requests that the server update the client's current stream to `/* TODO */`.