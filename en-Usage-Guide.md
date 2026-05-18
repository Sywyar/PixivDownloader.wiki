# Usage Guide

## Launch Parameters

```bash
# JAR launch
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar

# Windows EXE launch
PixivDownload.exe

# Optional parameters
--no-gui    # Disable desktop GUI, CLI-only mode (suitable for server/Docker/headless)
--intro     # Auto-open browser to product intro page on startup
```

> [!NOTE]
> The desktop GUI (Swing + FlatLaf) launches by default, with tabs: Home, Status, Configuration, Tools, About. Use `--no-gui` only for server scenarios.

---

## First-time Setup

> [!IMPORTANT]
> Other features are unavailable until setup is complete.

### GUI Mode

After GUI launch, stay on the "Home" tab and follow the wizard:
1. **Service Status** — Confirm backend startup (real-time breathing indicator)
2. **Initial Setup** — Set admin credentials directly in the GUI, choose Solo/Multi mode
3. **Start Downloading** — Guide to open the browser download page
4. **Browse Gallery** — Guide to gallery operations
5. **Complete** — Summary and optional advanced notes (userscripts, ffmpeg, etc.)

### Headless Mode (`--no-gui`)

After first launch, browser auto-opens `http://localhost:6999/setup.html`.

Enter username and password (minimum 6 characters), choose mode:

| Mode | Description |
|------|-------------|
| **Solo Mode** | Personal use, login required, server-side state, multi-device sharing |
| **Multi Mode** | Shared server, no guest login required, browser-stored config, quota & rate limiting |

> [!TIP]
> Configuration is saved to `state/setup_config.json`. To re-initialize, delete this file and restart.

---

## Configuring Proxy

The backend accesses Pixiv CDN via HTTP proxy. Proxy configuration is required.

### Via GUI

GUI → "Configuration" → "Proxy" section, edit:
- `proxy.enabled`: `true` / `false`
- `proxy.host`: Proxy address (default `127.0.0.1`)
- `proxy.port`: Proxy port (default `7890`)

Click save after editing. Some settings support **hot reload** (marked in UI). Proxy settings require **service restart**.

### Via Config File

Edit `config.yaml` directly:

```yaml
proxy.enabled: true
proxy.host: 127.0.0.1
proxy.port: 7890
```

---

## Getting Cookies (Optional but Recommended)

Search mode, R-18/R-18G artwork downloads, and auto-bookmark require Pixiv cookies.

### Steps

1. Install [Cookie-Editor](https://chromewebstore.google.com/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm) browser extension
2. Log in to [Pixiv](https://www.pixiv.net/)
3. Click Cookie-Editor icon → bottom right **Export** → select **Netscape** format
4. Copy all content
5. On `pixiv-batch.html`, switch format to **Netscape**, paste and save

### One-Click Cookie Import (Solo Mode)

If the "Enhancement Toolbox" userscript is installed:
1. On `pixiv-batch.html`, click "One-Click Import Cookie"
2. Auto-opens Pixiv page to read cookies
3. Auto-sends back to server, no manual copy-paste needed

> ⚠️ **This feature needs Tampermonkey to grant HttpOnly cookie access.** Pixiv's login token `PHPSESSID` is an HttpOnly cookie that userscripts cannot read by default, so "One-Click Import" will fail with a "PHPSESSID not detected" message.
>
> To enable it, go to **Tampermonkey → Settings → set Config mode to `Advanced` → Security → set "Allow scripts to access cookies" to `All`**.
>
> **Keeping this on permanently is NOT recommended**: once on, **any other userscript you have installed can also read your login credentials**, risking account theft. Unless you trust every userscript you have installed, **only set it to `All` temporarily while using "One-Click Import", then change it back to `All except HttpOnly` right after a successful fetch**. **Prefer the first method in the Steps above** (manual export/paste via Cookie-Editor) — it is safe and a one-time setup that lasts.

---

## Web Batch Download

Visit `http://localhost:6999/pixiv-batch.html`.

### 🎨 Batch Import Single Artworks

Paste artwork links, one per line, format: `url | title`:

```
https://www.pixiv.net/artworks/12345678 | Example Title
https://www.pixiv.net/novel/show.php?id=12345679 | Novel Title
https://www.pixiv.net/artworks/87654321
```

- `title` can be left blank; real title fetched before download
- Supports `artworks/<id>` and `novel/show.php?id=<id>`
- Compatible with OneTab, N-Tab, and similar tab manager exports
- Novels support format selection: TXT / HTML / EPUB

### 👤 User Mode

Enter a Pixiv user ID to batch download all their artwork.

Switch download scope:
- Illustrations + Manga + Ugoira
- Novels

### 🔍 Search Mode

Search by keyword, preview thumbnails, then add to download queue.

> [!IMPORTANT]
> Search mode requires cookies.

### 📚 Series Mode

Paste manga series or novel series links to batch download the entire series:
- Paginated preview support
- Add current page / auto-fill all pages to queue
- Novel series support compiled export (EPUB recommended)

---

## Download Monitor

Visit `http://localhost:6999/monitor.html` for real-time monitoring:

- **Active Downloads**: Progress of currently downloading tasks
- **History**: List of completed downloads
- **Statistics**: Download trend visualization

History author column supports:
- Fuzzy search by author name / author ID
- Fuzzy search by tag
- Filter by AI-generated
- Checkbox-based author filtering
- Click author name for quick filter switch
- Sort by author ID

---

## Artwork Gallery

Visit `http://localhost:6999/pixiv-gallery.html`.

### Search & Filter

| Search Scope | Description |
|--------------|-------------|
| General | Title + Author name |
| Title | Search by artwork title |
| Author Name | Search by author name |
| Artwork ID | Exact search by artwork ID |
| Author ID | Exact search by author ID |
| Description | Search by artwork description |
| Tags (Fuzzy) | Fuzzy tag matching |
| Tags (Exact) | Exact tag matching |

### Sorting

Sort by time, artwork ID, image count, status, author ID, tag count. Supports ascending/descending.

### Combined Filtering

- R-18 / R-18G / AI-generated / Image format / Collections
- **Tag/Author Tri-state Filter**: Must have / Must not have / May have
- Positive conditions use union, then intersect with exclusion conditions

### Artwork Details

Click a card to enter `pixiv-artwork.html?id=<artworkId>`:
- View title, description, tags, author info
- Related artwork and other works by the same author
- Multi-image artwork supports "Expand All" and lightbox preview
- Jump to original Pixiv page

### Collections

- Create / Rename / Delete collections
- Custom icons (PNG/JPG/WEBP, max 1MB)
- Custom download directories
- Quick collection creation

### Artwork Showcase

Enter `pixiv-showcase.html` from detail page for immersive browsing.

---

## Novel Gallery

Visit `http://localhost:6999/pixiv-novel-gallery.html`.

Supports search, filter, and sort with a similar interaction pattern to the artwork gallery.

### Novel Reading

- `pixiv-novel.html?id=<novelId>` — View text, tags, author
- Previous/Next chapter navigation
- Series navigation

### Series Compilation

Generate EPUB compilations from novel series pages or during download:
- Auto-sort and merge by chapter
- EPUB3 spec: multi-level TOC (Series → Chapters)
- Embedded cover image
- Book metadata (description, tags, source link)

---

## GUI Desktop Tool

### Status Page

- Real-time service status monitoring
- Manage backend start/stop
- Quick page shortcuts (batch download, monitor, gallery)
- Auto-start on boot toggle
- FFmpeg status & download
- Online update check & install

### Configuration Page

- Visual `config.yaml` management
- Grouped display: Proxy, Multi-user, Login Security, Maintenance, SSL, Language, Updates
- Hot-reload / restart-required labels
- Preserves comments and formatting

### Tools Page

| Tool | Description |
|------|-------------|
| **Image Classifier** | Standalone image classification window for organizing downloaded images |
| **Database Directory Validator** | Check if file directories recorded in the database are still accessible |
| **Database Backfill Tool** | Fill in missing data fields from version upgrades |

> [!IMPORTANT]
> The database directory validator and backfill tool require exclusive SQLite access. The GUI automatically handles backend stop/restore — no manual service stoppage needed.

---

## Userscript Usage

### Page Scrape Downloader

On Pixiv search, following feed, ranking, etc. pages, auto-mark downloadable artwork:
- Checkboxes appear on thumbnails
- Click to add to download queue
- Queued artwork shows border markers
- Covers both illustration and novel cards

### User Batch Downloader

On a Pixiv user profile, one-click batch download all their artwork.

### URL Batch Importer

Open the panel on any Pixiv page, paste artwork link list for batch download.

### Single Artwork Downloader (Java Backend)

On a single artwork page, one-click download via backend.

### Single Artwork Downloader (Local Download)

On a single artwork page, browser local download, no Java backend needed.

### Enhancement Toolbox

Toggleable feature modules:
- **Downloaded Artwork Borders**: Add custom borders to thumbnails of server-downloaded artwork
- **One-Click Cookie Import**: Read current Pixiv cookies and save to server in one click

---

## Guest Invite System (Multi Mode)

Admins can create invite codes to share galleries with guests.

### Creating Invites

`pixiv-gallery.html` → "Invite Guests" button → configure:
- Expiration time
- Rating control: SFW / R18 / R18G
- Tag/Author allowlist

### Guest Access

Guests access via invite link `http://host:port/invite?code=xxx`, can only browse artwork within the allowlist scope.

### Invite Management

`pixiv-invite-manage.html` — Manage all invite codes:
- Create / Edit / Pause / Resume / Delete
- 24h / 7d / 30d access statistics

---

## Common Operations

### Ugoira Download

Ugoira animations are automatically converted to WebP format. Requires ffmpeg.

### Custom Filenames

Custom filename templates available in batch download settings, supporting 11 variables:

| Variable | Description |
|----------|-------------|
| `{artwork_id}` | Artwork ID |
| `{artwork_title}` | Sanitized artwork title |
| `{author_id}` | Author ID |
| `{author_name}` | Sanitized author name |
| `{timestamp}` | Unix timestamp (milliseconds) |
| `{page}` | Current page index (0-based) |
| `{count}` | Total page count |
| `{ai}` | `AI` if AI-generated, otherwise empty |
| `{ai+}` | `AI` or `Human` |
| `{R18}` | `R18` / `R18G` / empty |
| `{R18+}` | `SFW` / `R18` / `R18G` |

### Auto-Bookmark

Check "Auto-bookmark" during download to automatically add bookmarks via Pixiv API using cookies.

### Collection Auto-Archive

Select a collection during download to automatically add the artwork to it upon completion.
