# nginx-share

`nginx-share` is a minimal Docker-based file sharing service built with Nginx.

It serves the contents of a local `public/` directory, enables directory listing, and handles large files and videos efficiently.

## Features

- serves static files from `public/`
- shows folder contents with Nginx autoindex
- supports large files and media streaming
- enables byte-range requests for video seeking
- caches common video formats in the browser for 12 hours

## Project Structure

- `docker-compose.yml` - starts the Nginx container and mounts local files
- `nginx.conf` - Nginx configuration for file browsing and downloads

## How It Works

The container listens on port `80`, and the service is exposed on port `8080` on the host.

Your local `./public` folder is mounted into the container at `/usr/share/nginx/html`, so anything placed in `public/` becomes available in the browser.
The container name is `nginx-file-share`.

## Requirements

- Docker
- Docker Compose

## Getting Started

1. Create the shared folder if it does not exist:

```bash
mkdir -p public
```

2. Put the files or folders you want to share into `public/`.

3. Start the service:

```bash
docker compose up -d
```

4. Open the service in your browser:

```text
http://localhost:8080
```

## Nginx Configuration

The `nginx.conf` file is configured to:

- enable directory listing with `autoindex on`
- return `404` for missing files with `try_files $uri $uri/ =404`
- improve performance for large files with `aio threads`
- support video seeking with `Accept-Ranges: bytes`
- cache video files for 12 hours with `expires 12h`

## Customization

You can easily adjust the setup by editing:

- the host port in `docker-compose.yml`
- the time zone in the `TZ` environment variable
- the mounted directory if you want to share something other than `./public`

## Usage Examples

After starting the container, you can:

- browse files from the root directory
- open subfolders directly in the browser
- download files via direct links
- stream supported video files and scrub through them

## Stop the Service

```bash
docker compose down
```

## Notes

- If `public/` is empty, Nginx will show an empty directory listing.
- Make sure the files you want to share are placed inside `public/` before starting the container.

## License

This project is licensed under the MIT License. See [LICENSE](/home/viktor/dev/projects/nginx-share/LICENSE) for details.
