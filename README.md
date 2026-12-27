# YouTube Audio & Video Downloader

A collection of Python command-line scripts for downloading audio and video from YouTube using `pytubefix` and `yt-dlp`.

## Features

- **Audio Downloader** (`youtube_audio_downlode.py`): Fetches a single audio-only stream via `pytubefix`, renames the downloaded file extension to `.mp3`, and prints the full path of the saved file.
- **Best-Quality Video Downloader** (`video_downloder2.py`): Downloads a single YouTube video in the best available quality merged into MP4 via `yt-dlp`, and lists available formats if a download error occurs.
- **Quality-Selection Video Downloader** (`user_input_video_downloder.py`): Lets you choose between `360p`, `480p`, `1080p`, or `Best Quality` before downloading.
- **Slow-Connection Video Downloader** (`ratelimit_youtube_video_downloder.py`): Adds the same quality selection menu along with extended timeout, retry, and resume settings for unstable or slow connections.

## Requirements

- Python `>=3.13` (see `.python-version` and `pyproject.toml`)
- Dependencies:
  - `pytubefix>=11.2.0`
  - `yt-dlp>=2026.8.19`
- [ffmpeg](https://ffmpeg.org/) installed and available on your `PATH` (needed by `yt-dlp` to merge separate video and audio streams into MP4)

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/Suvadwip2004/youtube-audio-video-downloader.git
   cd youtube-audio-video-downloader
   ```

2. Install dependencies with [`uv`](https://docs.astral.sh/uv/) (recommended, uses `pyproject.toml` and `uv.lock`):
   ```bash
   uv sync
   ```

   Or install the dependencies directly with `pip`:
   ```bash
   pip install "pytubefix>=11.2.0" "yt-dlp>=2026.8.19"
   ```

## Project Structure

```text
youtube-audio-video-downloader/
├── youtube_audio_downlode.py            # Audio downloader using pytubefix
├── video_downloder2.py                  # Best-quality single video downloader using yt-dlp
├── user_input_video_downloder.py        # Video downloader with quality selection
├── ratelimit_youtube_video_downloder.py # Video downloader with quality selection, retries & resume
├── src/
│   └── youtube_audio_video_downloader/
│       └── __init__.py                  # Package entry point stub
├── pyproject.toml                       # Project metadata and dependencies
├── uv.lock                              # Locked dependency versions for uv
├── .python-version                      # Target Python version (3.13)
└── README.md                            # This file
```

## Usage

If you installed dependencies with `uv`, prefix commands with `uv run` (for example, `uv run python youtube_audio_downlode.py`).

### 1. Download Audio (`youtube_audio_downlode.py`)

```bash
python youtube_audio_downlode.py
```

When prompted, paste the YouTube URL:
```text
link : https://www.youtube.com/watch?v=VIDEO_ID
```

The script:
- Creates the default output directory automatically if it does not exist
- Prints the video title and channel name
- Downloads the first available audio-only stream via `pytubefix`
- Renames the downloaded file extension to `.mp3`
- Prints the absolute path of the saved file

> **Note:** This script renames the file extension to `.mp3` rather than re-encoding the audio stream.

### 2. Download Best-Quality Video (`video_downloder2.py`)

```bash
python video_downloder2.py
```

When prompted, paste the YouTube URL:
```text
Enter the YouTube video URL: https://www.youtube.com/watch?v=VIDEO_ID
```

The script:
- Downloads only the single video (`noplaylist: True`) in the best available quality (`bestvideo+bestaudio/best`)
- Merges streams into MP4 (`merge_output_format: "mp4"`)
- Automatically creates the default output directory if missing
- On a `yt_dlp.utils.DownloadError`, automatically attempts to list available formats for the URL

### 3. Download Video with Quality Selection (`user_input_video_downloder.py`)

```bash
python user_input_video_downloder.py
```

When prompted, enter the URL and choose a quality option:
```text
Enter YouTube URL: https://www.youtube.com/watch?v=VIDEO_ID

Select Video Quality:
1. 360p
2. 480p
3. 1080p
4. Best Quality
Enter your choice (1-4): 3
```

Any input other than `1`, `2`, or `3` defaults to **Best Quality**.

### 4. Download Video on Slow or Unstable Connections (`ratelimit_youtube_video_downloder.py`)

```bash
python ratelimit_youtube_video_downloder.py
```

Uses the same URL and quality selection prompts as `user_input_video_downloder.py`, with additional `yt-dlp` reliability options:

| Option | Value | Purpose |
| --- | --- | --- |
| `socket_timeout` | `1800` | Wait up to 30 minutes before dropping a stalled connection |
| `retries` | `50` | Retry failed download chunks up to 50 times |
| `fragment_retries` | `50` | Retry failed DASH/HLS fragments up to 50 times |
| `extractor_retries` | `10` | Retry metadata extraction failures up to 10 times |
| `file_access_retries` | `10` | Retry disk write errors up to 10 times |
| `continuedl` | `True` | Resume partially downloaded files instead of restarting |

> **Note:** Despite its filename, this script configures timeouts, retries, and resume behavior rather than a bandwidth rate limit.

## Script Comparison

| Script | Library | Media | Quality Selection | Extra Behavior |
| --- | --- | --- | --- | --- |
| `youtube_audio_downlode.py` | `pytubefix` | Audio (`.mp3` extension) | First audio-only stream | Prints title, channel, and full saved path |
| `video_downloder2.py` | `yt-dlp` | Video (`.mp4`) | Best available | Lists available formats on download error |
| `user_input_video_downloder.py` | `yt-dlp` | Video (`.mp4`) | 360p / 480p / 1080p / Best | Defaults to Best Quality for invalid choice |
| `ratelimit_youtube_video_downloder.py` | `yt-dlp` | Video (`.mp4`) | 360p / 480p / 1080p / Best | Extended socket timeout, retries, and resume |

## Notes

- All three `yt-dlp` scripts set `noplaylist: True`, `merge_output_format: "mp4"`, and `nocheckcertificate: True`.
- All scripts create their default output directory automatically if it does not already exist.
- Download speeds and availability depend on your internet connection, video length, and any regional or platform restrictions.
- `src/youtube_audio_video_downloader/__init__.py` is currently a placeholder package entry point.

## Disclaimer

This project is for educational and personal use only. Please respect YouTube's Terms of Service and applicable copyright laws, and only download content you have permission to download.

## License

This project is open source and available for personal use.

## Contributing

Feel free to fork this repository and submit pull requests for improvements.
