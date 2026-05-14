## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) installed on your system.

## 1. Create the project structure

Create a directory for Mafl and the required files:

```bash
mkdir -p mafl
```

Your folder structure should look like this:

```
.
├── docker-compose.yml
└── mafl/
    ├── config.yml
    └── background.jpg   # optional
```

## 2. Create `docker-compose.yml`

```yaml
services:
  mafl:
    image: ghcr.io/r0gger/mafl
    container_name: mafl
    restart: unless-stopped
    ports:
      - '3000:3000'
    volumes:
      - ./mafl/config.yml:/app/data/config.yml
```

> To use a background image or custom favicons, mount the entire folder instead:
>
> ```yaml
>     volumes:
>       - ./mafl/:/app/data/
> ```

## 3. Create a minimal `config.yml`

Place this file at `./mafl/config.yml`:

```yaml
title: My Homepage
lang: en
theme: dark

services:
  Favorites:
    display: grid
    items:
      - title: GitHub
        link: https://github.com
        icon:
          name: simple-icons:github
          wrap: true
      - title: Reddit
        link: https://reddit.com
        icon:
          name: simple-icons:reddit
          color: '#ff4500'
          wrap: true
```

This gives you a single group called **Favorites** with two services displayed as a grid.

## 4. Start Mafl

```bash
docker compose up -d
```

Mafl is now running at **[http://localhost:3000](http://localhost:3000)**.

## 5. Update the configuration

Edit `./mafl/config.yml` to add more services, tabs, a background image, or change the theme. Changes are picked up automatically — just refresh your browser.

To pull the latest version and restart:

```bash
docker compose pull && docker compose up -d
```

## Next steps

- [Configuration](https://github.com/R0GGER/mafl/wiki/2-%E2%80%90-Configuration) - Layout, styles, background, tabs, search and more.
- [Icons](https://github.com/R0GGER/mafl/wiki/3-%E2%80%90-Icons) - All supported icon types (Iconify, emoji, URL, local, favicon).
- [Tags](https://github.com/R0GGER/mafl/wiki/4-%E2%80%90-Tags) - Add tags to your services.
