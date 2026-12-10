# unshuffled — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | Azure AI Speech REST text-to-speech (`https://<region>.tts.speech.microsoft.com/cognitiveservices/v1`, direct HTTP, not the SDK) | narrated MP3s from text files, chunked on paragraphs | Azure Speech Services resource (region from config); plan unclear | billing unclear; the Azure HD voices (`*:DragonHDLatestNeural`) fail on oversized paragraphs (`CLAUDE.md`, Gotchas); rights to the synthesized audio of the user's texts unclear | live | Azure Speech key (env `AZURE_SPEECH_KEY`, or `-k`, or `tts_defaults.json`; kind only, vault item unclear) | unclear |

`--list-voices` prints a fixed local list (`tts_convert.py:69`, `tts_convert.py:268`) and makes no network call, so it is not a row.

## Where this came from

- Azure TTS REST endpoint: `tts_convert.py:293`; request headers and output format: `tts_convert.py:209`, `tts_convert.py:211`, `tts_convert.py:220`.
- Key, region and voice: `tts_convert.py:254`, `tts_convert.py:249`, `tts_convert.py:244`; env names: `.env.example:1`, `.env.example:2`, `.env.example:3`; precedence: `CLAUDE.md:47`.
- Azure as the service: `CLAUDE.md:4`, `CLAUDE.md:13`; README: `README.md:3`, `README.md:12`, `README.md:27` to `README.md:29`.
- HD voice gotcha: `CLAUDE.md` Gotchas section, first bullet.
- Not a row: Google Fonts in `index.html:20` to `index.html:22` is a browser font request; the local `tts_defaults.json` is a file, not a service.

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
