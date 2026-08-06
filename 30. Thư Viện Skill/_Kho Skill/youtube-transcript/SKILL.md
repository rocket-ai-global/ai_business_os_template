---
name: youtube-transcript
description: "Trích xuất phụ đề và bản ghi lời thoại từ video YouTube. Dùng khi cần nội dung chữ của một video để phân tích, tóm tắt hoặc tái chế thành bài viết."
ten-viet: "Lấy Phụ Đề YouTube"
nhom: "11. Vận Hành & Công Nghệ"
ten-goc: "YouTube Transcript"
---

# Lấy Phụ Đề YouTube

Extract transcripts from YouTube videos using DownSub API.

## Prerequisites

Add your DownSub API key to the `.env` file in the project root:

```
DOWNSUB_API_KEY=your_api_key_here
```

## Usage

Run the script with a YouTube URL or video ID:

```bash
uv run scripts/get_transcript.py "VIDEO_URL_OR_ID"
```

With timestamps:

```bash
uv run scripts/get_transcript.py "VIDEO_URL_OR_ID" --timestamps
```

## Defaults

- **Without timestamps** (default): Plain text, one line per caption segment
- **With timestamps**: `[MM:SS] text` format (or `[HH:MM:SS]` for longer videos)

## Supported URL Formats

- `https://www.youtube.com/watch?v=VIDEO_ID`
- `https://youtu.be/VIDEO_ID`
- `https://youtube.com/embed/VIDEO_ID`
- Raw video ID (11 characters)

## Output

- CRITICAL: YOU MUST NEVER MODIFY THE RETURNED TRANSCRIPT
- If the transcript is without timestamps, you SHOULD clean it up so that it is arranged by complete paragraphs and the lines don't cut in the middle of sentences.
- If you were asked to save the transcript to a specific file, save it to the requested file.
- If no output file was specified, use the YouTube video ID with a `-transcript.txt` suffix.

## Notes

- Uses DownSub API (api.downsub.com) for transcript extraction
- Requires `DOWNSUB_API_KEY` environment variable (loaded from `.env`)
- Supports SRT, JSON segments, and plain text response formats
