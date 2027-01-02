# Awesome AI Toolkit

Repos, tools and commands for developers who want to build with AI. Compiled December 2026. The ranking is my reading order by usefulness for a working web developer, not a benchmark.

## Ranked repos

| Rank | Repo | Use it for | First step |
|---|---|---|---|
| 1 | [obra/superpowers](https://github.com/obra/superpowers) | Skills and a method for coding agents | Read one skill and try it on a small bug |
| 2 | [mattpocock/skills](https://github.com/mattpocock/skills) | Small, composable agent skills | Copy the idea, write your own skill |
| 3 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | Workflow automation | Automate one form-to-email flow |
| 4 | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Image and video pipelines | Run a sample workflow |
| 5 | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | Videos written in React (check its licence) | Render a 10 s title card |
| 6 | [ACE-Music/ACE-Step-1.5](https://github.com/ACE-Music/ACE-Step-1.5) | Local music generation | Generate a 30 s track |
| 7 | [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2) | Open video model (needs a strong GPU) | Try image-to-video |
| 8 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Agent framework | Read the architecture |
| 9 | [openclaw/openclaw](https://github.com/openclaw/openclaw) | Personal agent | Run it isolated, never with real credentials |

Read the code and licence before you run anything.

## Tools by job

| Job | Start with | Then |
|---|---|---|
| Video | Google Flow | Kling, Runway |
| Music | Suno | ElevenLabs Music |
| Editing | CapCut | Descript, DaVinci Resolve |
| Design | Canva | Figma, Midjourney |
| Marketing | Semrush | Surfer |

## Quick wins

```bash
# Compress a video for the web
ffmpeg -i input.mp4 -vcodec libx264 -crf 28 -preset slow -acodec aac output.mp4

# Cut the first 30 seconds without re-encoding
ffmpeg -i input.mp4 -t 30 -c copy clip.mp4

# Vertical 9:16 crop for reels (landscape input)
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih" -c:a copy reel.mp4

# WordPress: flush cache and clear expired transients
wp cache flush && wp transient delete --expired

# WordPress: preview a domain change before running it
wp search-replace 'old.example.com' 'new.example.com' --dry-run

# Check time to first byte
curl -o /dev/null -s -w 'TTFB: %{time_starttransfer}s\n' https://example.com
```

## Prompt pattern that works

> Goal, context, constraints, one example, and how you'll check the result.

Suggestions welcome: open an issue.


## AI Chat

- [Seb AI](https://sebaioffical.lovable.app) — free AI chat assistant, no sign-up needed, free models S1 Mini/S1/S1 Pro/S2/Coder/S3, premium S4/S4.1, Seb AI Studio at /webstudio.
