# Her film

Clips in this folder show up in the **Her film** section of the playbook.

- **Short clips (under 25 MB):** upload video files (`.mp4`, `.mov`, `.webm`) here with **Add file → Upload files**. The file name becomes the title: `week-1-td-run.mp4` shows as "Week 1 td run".
- **Longer videos or highlight reels:** upload to YouTube as **Unlisted** (or use a Hudl link), then add an entry to `film.json`:

```json
[
  {"title": "Week 1: 40-yard touchdown", "date": "2027-04-03", "url": "https://youtu.be/VIDEO_ID", "notes": "Outside zone, cut up inside the TE"}
]
```

`date` and `notes` are optional. Newest dates show first.

Everything in this repo is public to anyone with the link.
