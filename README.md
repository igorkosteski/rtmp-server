# Simple RTMP Server

This project runs a basic RTMP server in Docker using nginx with the RTMP module.

## Start

```bash
docker compose up -d
```

The server exposes:

- `rtmp://localhost:1935/live`
- `http://localhost:8080/`

## Publish a stream

With FFmpeg:

```bash
ffmpeg -re -stream_loop -1 -i sample.mp4 -c copy -f flv rtmp://localhost:1935/live/test
```

With OBS, set:

- Server: `rtmp://localhost:1935/live`
- Stream key: `test`

## Stop

```bash
docker compose down
```