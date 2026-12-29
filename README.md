# Scribe visit summary

Instructions that help an AI assistant turn a doctor-patient conversation into a concise medical summary. They are written to stop the assistant from inventing details, to leave out other people's health information, and to flag unclear audio.

The instructions are in [`scribe-visit-summary/SKILL.md`](scribe-visit-summary/SKILL.md), in the Agent Skills format.

## Use it as a skill

First, download this repository: select **Code**, then **Download ZIP**, and unzip it.

**Claude or ChatGPT:** zip the inner `scribe-visit-summary` folder (the one that contains `SKILL.md`) and upload that zip on the app's Skills page. Skill uploads depend on your plan and on your workspace's settings.

**Coding tools such as Codex, Cursor, Gemini CLI and GitHub Copilot:** copy the inner `scribe-visit-summary` folder into the tool's skills folder. See the tool's documentation for the location.

## Use it anywhere else

This works in any AI chat, including plans without skills:

1. Open `scribe-visit-summary/SKILL.md` and copy everything from the heading "Scribe visit summary" to the end.
2. Paste it into a new chat, or into the instructions of a project or custom assistant.
3. Paste the transcript.

## Before you use the output

- Check every summary against the recording or with the provider before it goes into a record.
- Copy only the summary. The "Scribe check" list below it is for the scribe.
- Use only AI tools your organization has approved for patient information.
- Never add transcripts, patient details or real summaries to this repository.
