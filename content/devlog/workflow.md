# Workflow

## 1. Record narration

Record narration in two voices:

- HI — Human
- AI — Artificial

Record both in two languages:

- EN — English
- PL — Polish

## 2. Record desktop video and audio

| Command         | Shortcut  | Video | Desktop audio | Microphone | Goal                   |
| --------------- | --------- | ----- | ------------- | ---------- | ---------------------- |
| `desktop audio` | Ctrl + F5 | No    | Yes           | No         | Record AI audio        |
| `narration`     | Ctrl + F6 | No    | No            | Yes        | Record human narration |
| `video`         | Ctrl + F7 | Yes   | No            | No         | Record video only      |
| `desktop`       | Ctrl + F8 | Yes   | Yes           | No         | Record game            |

## 3. Merge video and narration

```bash
#!/usr/bin/env bash

set -euo pipefail

for i in {1..3}; do
    for lang in en pl; do
        for voice in hi ai; do

            if [ "$voice" = "hi" ]; then
                volume=3
            else
                volume=1.5
            fi

            ffmpeg -y \
                -i "clip${i}.mp4" \
                -i "clip${i}-${voice}-${lang}.mkv" \
                -filter_complex \
                "[1:a]volume=${volume},alimiter=limit=0.95[a]" \
                -map 0:v:0 \
                -map "[a]" \
                -c:v copy \
                -c:a aac \
                -b:a 192k \
                -shortest \
                "devlog${i}-${voice}-${lang}.mp4"

        done
    done
done
```

## 4. Merge clips into final language and voice versions

```bash
for voice in hi ai; do
    for lang in en pl; do

        list=$(mktemp)

        for i in {1..3}; do
            echo "file '$(pwd)/devlog${i}-${voice}-${lang}.mp4'" >> "$list"
        done

        ffmpeg -f concat -safe 0 -i "$list" \
            -c copy \
            "devlog-${voice}-${lang}.mp4"

        rm "$list"

    done
done
```

This produces four videos:

- `devlog-hi-en.mp4`
- `devlog-hi-pl.mp4`
- `devlog-ai-en.mp4`
- `devlog-ai-pl.mp4`

## 5. Add background music

```bash
for voice in hi ai; do
    for lang in en pl; do

        ffmpeg -i "devlog-${voice}-${lang}.mp4" -stream_loop -1 -i music.mp3 \
            -filter_complex \
            "[0:a]volume=1[a];[1:a]volume=0.12[m];[a][m]amix=inputs=2:duration=first:normalize=0,alimiter=limit=0.95[out]" \
            -map 0:v:0 -map "[out]" \
            -c:v copy -c:a aac -b:a 192k \
            "devlog-final-${voice}-${lang}.mp4"

    done
done
```

This produces four final videos with background music.
