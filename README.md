# hermes-skills

A collection of [Hermes Agent](https://hermes-agent.nousresearch.com/) skills.

Each skill lives in its own directory with a `SKILL.md` file (YAML frontmatter + markdown body).

## Skills

| Skill | Description |
|-------|-------------|
| [youtube-audio-converter](youtube-audio-converter/) | Extract audio from YouTube videos, playlists, or URL files using yt-dlp + ffmpeg |

## Usage

### Install a skill

Copy the skill directory to your Hermes skills folder:

```bash
# For a single skill
cp -r youtube-audio-converter/ ~/.hermes/skills/

# Or use the Hermes CLI
hermes skills install https://github.com/ksdok/hermes-skills/raw/main/youtube-audio-converter/SKILL.md
```

### Add this repo as a skill source

```bash
hermes skills tap add ksdok/hermes-skills
```

Then browse and install:

```bash
hermes skills browse
```

## License

MIT