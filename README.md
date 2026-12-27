<p align="center">
  <img src="graphics/logo.png" alt="yt-dlp-web logo" width="600">
</p>

yt-dlp-web is a self-hosted web frontend for [yt-dlp](https://github.com/yt-dlp/yt-dlp). It is intended to be as simple as possible to configure and use: install the required tools, create one configuration file and user account, then start the embedded web server.

## Quick Start

Run the JAR from a writable directory:

```bash
java -jar yt-dlp-web.jar server
```

Open [http://localhost:8080/](http://localhost:8080/). The default port is `8080`, and `config.conf` is automatically created in the working directory with default values if it does not already exist.

See [Requirements](#requirements) for dependencies and [Initial Setup](#initial-setup) to create your first login account. Replace `yt-dlp-web.jar` with the actual JAR filename.

![yt-dlp-web demo: downloading a video](graphics/intro.gif)

## Features

- Authenticated browser interface for downloading video or audio.
- Best-quality video downloads or selection from resolutions reported by yt-dlp.
- Fast M4A audio downloads and optional MP3 conversion.
- Download progress, cancellation, custom filenames, and automatic title lookup.
- Czech and English Web UI localization.
- Per-user action logs containing the resolved client IP address.
- Browser settings remembered locally, including language and download preferences.
- No external database or application server required.

## Requirements

- Java 11 or newer.
- `yt-dlp` available on `PATH`.
- `ffmpeg` available on `PATH`.
- A JavaScript runtime supported by yt-dlp. The default configuration uses Node.js at `/usr/bin/node`.
- Write access to the configured download, log, session, and user-file locations.

## Building

The Gradle wrapper downloads the required Gradle version automatically.

```bash
./gradlew test
./gradlew buildFatJar
```

The runnable fat JAR is created as `build/libs/yt-dlp-web-v<version>.jar`. The commands below use `yt-dlp-web.jar` as a generic name for this built or downloaded JAR.

## Initial Setup

Run the application from a writable directory. It automatically creates `config.conf` there from the defaults bundled in the JAR if the file is missing. Logs are written to `./logs`, which is created when needed. Edit `config.conf` to customize the settings.

Create the first account from an interactive terminal:

```bash
java -jar yt-dlp-web.jar adduser
```

Start the server:

```bash
java -jar yt-dlp-web.jar server
```

Open `http://<server-address>:8080/`, or use the port configured below.

## Configuration

The main configuration file is:

```text
./config.conf
```

Values are read at startup. JVM system properties have the highest priority, followed by environment variables and then the configuration file. For example, `-Dserver.port=5000` overrides `SERVER_PORT`, which overrides `server.port` in the file.

The default configuration is:

```properties
server.port=8080

fs.download_directory=/tmp/yt-dlp-web
fs.log_directory=./logs
fs.session_directory=./sessions
fs.js_runtime_type=node
fs.js_runtime_path=/usr/bin/node
fs.youtube_cookies_path=

auth.users_file=./users.conf
auth.login_session_length=2592000
auth.minimum_password_entropy=45

process.timeout=1200
```

| Field | Environment variable | Default | Description |
| --- | --- | --- | --- |
| `server.port` | `SERVER_PORT` | `8080` | TCP port used by the embedded Netty HTTP server. |
| `fs.download_directory` | `FS_DOWNLOAD_DIRECTORY` | `/tmp/yt-dlp-web` | Parent directory for downloads. Each task receives its own UUID-named subdirectory. |
| `fs.log_directory` | `FS_LOG_DIRECTORY` | `./logs` | Directory for persistent per-user action logs. Created when needed; must be writable. |
| `fs.session_directory` | `FS_SESSION_DIRECTORY` | `./sessions` | Directory for server-side session files. Relative paths are resolved from the process working directory. |
| `fs.js_runtime_type` | `FS_JS_RUNTIME_TYPE` | `node` | Runtime name passed to yt-dlp through `--js-runtimes`. |
| `fs.js_runtime_path` | `FS_JS_RUNTIME_PATH` | `/usr/bin/node` | Executable path paired with `fs.js_runtime_type`. |
| `fs.youtube_cookies_path` | `FS_YOUTUBE_COOKIES_PATH` | Blank (disabled) | Path to a Netscape-format cookie file for YouTube downloads and resolution lookups. Relative paths resolve from the application's working directory. |
| `auth.users_file` | `AUTH_USERS_FILE` | `./users.conf` | Credential file used by the CLI and Web UI. Relative paths are resolved from the process working directory. |
| `auth.login_session_length` | `AUTH_LOGIN_SESSION_LENGTH` | `2592000` | Lifetime of an authenticated browser session in seconds. The default is 30 days. |
| `auth.minimum_password_entropy` | `AUTH_MINIMUM_PASSWORD_ENTROPY` | `45` | Minimum estimated entropy accepted for a new password. Must be positive. |
| `process.timeout` | `PROCESS_TIMEOUT` | `1200` | Maximum child-process runtime in seconds. It is also used for the ffmpeg network timeout. |

To use YouTube session cookies, set `fs.youtube_cookies_path` to the exported file and restart the server. Keep the file outside the repository and web root, with permissions `0600` and ownership by the server's OS user. YouTube requests that use this file share the exported account session.

Example override:

```bash
SERVER_PORT=5000 java -Dprocess.timeout=1800 -jar yt-dlp-web.jar server
```

## CLI

### Start the server

```bash
java -jar yt-dlp-web.jar server
```

The process runs in the foreground until stopped.

### Add a user

```bash
java -jar yt-dlp-web.jar adduser
java -jar yt-dlp-web.jar adduser <username>
```

Without an argument, the command interactively asks for a username, password, and confirmation. When a username is supplied, it displays that username and asks only for the password and confirmation. Existing usernames are rejected before a password is requested. Usernames may contain only ASCII letters and digits, and cannot be the reserved name `unknown`.

### Change a user's password

```bash
java -jar yt-dlp-web.jar passwd <username>
```

The user must already exist. The `adduser` and `passwd` commands require a real interactive console; piped input and environments without `System.console()` are not supported.

### List users

```bash
java -jar yt-dlp-web.jar listusers
```

### Delete a user

```bash
java -jar yt-dlp-web.jar deluser <username>
```

The user must already exist. The command displays the username and requires interactive confirmation before deleting it. All of the user's sessions are invalidated automatically, and the command asks whether that user's persistent log file should also be removed.

### List active sessions

```bash
java -jar yt-dlp-web.jar sessions
java -jar yt-dlp-web.jar sessions <username>
java -jar yt-dlp-web.jar sessions <username-1> <username-2> [...]
```

Without usernames, the command lists active sessions for every user. With one or more usernames, it prints sessions separately for each requested user. Output includes the login IP address, operating system, UTC creation and expiration times, and a masked session identifier.

### Show the configuration

```bash
java -jar yt-dlp-web.jar config
```

The command prints the active configuration file location followed by its contents.

### Show CLI help

```bash
java -jar yt-dlp-web.jar --help
```

Passwords are stored as salted scrypt hashes in a Werkzeug-compatible text format. Plaintext passwords are not written to disk.

## Web UI

Users sign in with an account created through the CLI. The HTTP-only `SESSION` cookie contains only an opaque random identifier. Server-side sessions are stored in `<fs.session_directory>/<username>.sessions`, with a tab-separated identifier, creation timestamp, login IP address, and operating system on each line. Expiration is calculated from the creation timestamp and the current `auth.login_session_length` value.

The operating system is inferred from browser headers at login and may be unavailable or inaccurate. Existing records without OS information use `unknown`.

Video mode downloads the best available format by default. Users can explicitly request available resolutions; yt-dlp is queried only when the selection button is pressed. Playlists and live streams are intentionally excluded.

Audio mode provides two choices:

- **Fastest** downloads the best available M4A stream. If that fails, the server retries using MP3 conversion.
- **MP3** always extracts and converts the audio to MP3.

The filename control looks up the media title and allows it to be edited. Characters that are unsafe in filenames are removed. Active downloads report progress and can be cancelled; cancellation also terminates the active yt-dlp/ffmpeg process tree.

Users can change their own password in the Web UI. A successful change ends the current session and requires signing in again.

The Web UI supports Czech and English. The browser stores the selected language, video/audio mode, audio conversion method, and preferred video resolution in local storage under `yt-dlp-web.preferences`. No preference cookie is used.

## Downloads and Logs

Each download is written to:

```text
<fs.download_directory>/<task-id>/
```

Downloaded files are not deleted automatically by the application. Task state is held in memory, so restarting the server loses access to existing task IDs even though their files remain on disk.

Diagnostic messages are printed to standard output. Persistent actions are appended to:

```text
<fs.log_directory>/<username>.log
```

Unauthenticated actions use `unknown.log`. Entries include severity, timestamp, client IP address, and action. The log directory is created when needed.

## Reverse Proxy

The application serves plain HTTP. For public deployments, place it behind an HTTPS reverse proxy. The server understands standard `X-Forwarded-*` headers and uses the last proxy-added address from `X-Forwarded-For` for logging.

Minimal Nginx location example:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Do not expose the backend port directly when using forwarded headers. Restrict it with a firewall or host-level network rules so clients cannot bypass Nginx and supply spoofed proxy headers.

## HTTP API

The Web UI uses a small JSON API. Routes marked **session** require a valid login cookie.

| Method | Path | Authentication | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/login` | Public | Accepts `username` and `password`; creates a session. |
| `POST` | `/api/logout` | Public | Clears the current session. |
| `GET` | `/api/user` | Session | Returns the signed-in username. |
| `POST` | `/api/download` | Session | Starts a download and returns `task_id`. |
| `POST` | `/api/cancel/{taskId}` | Session | Cancels an active task and its process tree. |
| `GET` | `/api/status/{taskId}` | Session | Returns task status, progress, errors, or the completed file URL. |
| `GET` | `/api/file/{taskId}` | Session | Serves a completed file as an attachment. |
| `GET` | `/api/version` | Public | Returns the application version embedded by Gradle. |
| `POST` | `/api/title` | Session | Accepts `url` and returns its media title. |
| `POST` | `/api/resolutions` | Session | Accepts `url` and returns unique video widths and heights. |
| `POST` | `/api/decode` | Session | Accepts `base64` and returns the decoded URL. |
| `POST` | `/api/change-password` | Session | Accepts `currentPassword`, `newPassword`, and `confirmNewPassword`. |
| `POST` | `/api/password-entropy` | Public | Accepts `password` and returns its estimated entropy and the configured minimum. |

The download request accepts this shape:

```json
{
  "url": "https://example.com/video",
  "format": "video",
  "audioConversion": "fastest",
  "resolution": { "width": 1920, "height": 1080 },
  "filename": "Optional custom name"
}
```

`format` is either `video` or `mp3`. `audioConversion` is either `fastest` or `mp3` and only affects audio downloads. `resolution` is optional and only affects video downloads.

The root page also preserves a `url` query parameter containing a Base64-encoded media URL. After login, the Web UI decodes it, fills the URL field, and opens the filename editor.

## Repository Scripts

The repository's shell scripts reflect one specific Linux deployment and contain hardcoded paths. Review and adapt them before use:

- `build.sh` builds a fat JAR, copies the newest artifact to `releases/`, and stages it in Git.
- `helper_scripts/deploy.sh` installs a JAR under `/var/www/yt-dlp-web`, updates the `yt.jar` symlink, and restarts a Supervisor service named `yt-dlp-web`.
- `helper_scripts/start_server.sh` starts `/var/www/yt-dlp-web/yt.jar` and forwards termination signals.
- `helper_scripts/maintenance.sh` removes download directories older than three days from `/tmp/yt-dlp-web` and runs `yt-dlp -U`.

The maintenance script uses a fixed directory rather than `fs.download_directory`.

## Development

```bash
./gradlew test
./gradlew compileKotlin
./gradlew buildFatJar
```

Main source locations:

- `src/main/kotlin/` contains the CLI, configuration, user management, and logging.
- `src/main/kotlin/network/` contains the web server, routes, download tasks, and yt-dlp integration.
- `src/main/resources/static/` contains the Web UI and JSON localization catalogs.
- `src/main/resources/defaults.conf` contains the default configuration template.
- `src/test/kotlin/` contains the Kotlin test suite.
