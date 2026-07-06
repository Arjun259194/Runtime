<%*
const title = await tp.system.prompt("Video Title")
const channel = await tp.system.prompt("Channel Name")
const url = await tp.system.prompt("YouTube URL")
const tags = await tp.system.prompt("Tags (comma separated)", "youtube")
await tp.file.rename(title)
_%>
---
type: video
channel: "<% channel %>"
url: "<% url %>"
tags: [<% tags.split(",").map(t => `"${t.trim()}"`).join(", ") %>]
status: #watchlist
date: <% tp.date.now("YYYY-MM-DD") %>
---

# [[Videos]]

# <% title %>

```vid
<% url %>
```

**Channel:** <% channel %>  
**URL:** <% url %>

---

## Summary

Write a short summary of the video.

---

## Key Takeaways

- 
- 
- 

---

## Description

```
Paste the video's description here.
```

---

## Notes

-